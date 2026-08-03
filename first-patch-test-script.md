# B-Tree Leaf Page Merge Test Script

## Build and Setup

```bash
# 1. Clean everything and remove old data folder
make distclean
rm -rf $HOME/pg-data

# 2. Configure PostgreSQL with injection points and debug options
./configure --prefix=$HOME/pg-dev \
            --enable-debug \
            --enable-depend \
            --enable-injection-points \
            --enable-tap-tests \
            --enable-cassert \
            --with-lz4 \
            --with-zstd \
            CFLAGS="-ggdb -O0 -fno-omit-frame-pointer -DWAL_DEBUG"

# 3. Build and install PostgreSQL + all extensions (pageinspect, amcheck, injection_points)
make -j12 install
make -j12 -C contrib/pageinspect install
make -j12 -C contrib/amcheck install
make -j12 -C src/test/modules/injection_points install

# 4. Initialize the data cluster with the freshly built binary
$HOME/pg-dev/bin/initdb -D $HOME/pg-data
```

### Extensions

```sql
CREATE EXTENSION amcheck;
CREATE EXTENSION pageinspect;
CREATE EXTENSION injection_points;
```

### Disable sequential scans

Forces the planner to use index scans.

```sql
SET enable_seqscan = false;
```

## New pageinspect Functions

```sql
-- bt_find_merge_candidates(relname, merge_candidate_max_pct, merge_destination_max_pct, num_pages)
-- Find up to 10 leaf pages where each page is ≤ 10% full and the merged
-- result would be ≤ 90% full; returns each candidate pair.
SELECT * FROM bt_find_merge_candidates('merge_test_idx', 10.0, 90.0, 10);

-- bt_merge_detail(relname, left_blkno, show_tids)
-- Inspect the structural details of the merge group whose left page is block 4.
SELECT * FROM bt_merge_detail('merge_test_idx', 4, true);

-- bt_merge(relname, merge_candidate_max_pct, merge_destination_max_pct, num_pages)
-- Scan up to 10 leaf pages (5 pairs), and merge pairs that qualify.
SELECT * FROM bt_merge('merge_test_idx', 10.0, 90.0, 10);
```

## Section 1: Basic Leaf Page Merge, VACUUM Cleanup & amcheck Validation

```sql
DROP TABLE IF EXISTS merge_test CASCADE;

CREATE TABLE merge_test (id int);
ALTER TABLE merge_test SET (autovacuum_enabled = false);
INSERT INTO merge_test SELECT i FROM generate_series(1, 10000) i;
CREATE INDEX merge_test_idx ON merge_test(id);

DELETE FROM merge_test WHERE id % 20 != 0;
VACUUM merge_test;

-- Visualize the bloated tree
SELECT * FROM bt_find_merge_candidates('merge_test_idx', 10.0, 90.0, 10);
SELECT * FROM bt_merge_detail('merge_test_idx', 4, true);

SELECT * FROM bt_merge('merge_test_idx', 10.0, 90.0, 10);

SELECT * FROM bt_index_parent_check('merge_test_idx');
SELECT * FROM bt_index_check('merge_test_idx');

SELECT count(1) FROM merge_test WHERE id BETWEEN 1000 AND 3000;

-- Trigger VACUUM to reclaim tombstone (BTP_MERGED_AWAY) pages
INSERT INTO merge_test (id) VALUES (-1);
DELETE FROM merge_test WHERE id = -1;
VACUUM merge_test;

-- Verify that the vacuum worked
SELECT * FROM bt_find_merge_candidates('merge_test_idx', 10.0, 90.0, 10);

SELECT * FROM bt_index_parent_check('merge_test_idx');
SELECT * FROM bt_index_check('merge_test_idx');
```

## Section 2: Page Split on a Merged Page

```sql
DROP TABLE IF EXISTS merge_test CASCADE;

CREATE TABLE merge_test (id int);
ALTER TABLE merge_test SET (autovacuum_enabled = false);
INSERT INTO merge_test SELECT generate_series(1, 5000);
CREATE INDEX merge_test_idx ON merge_test(id);

DELETE FROM merge_test WHERE id BETWEEN 375 AND 732;
DELETE FROM merge_test WHERE id BETWEEN 755 AND 1088;
VACUUM merge_test;

SELECT * FROM bt_merge('merge_test_idx', 10.0, 90.0, 10);

-- Insert into the merged key range to trigger a page split
INSERT INTO merge_test SELECT generate_series(367, 367 + 500);

SELECT * FROM bt_index_parent_check('merge_test_idx');
SELECT * FROM bt_index_check('merge_test_idx');
```

## Section 3: Scan Recovery Across Merge Group Boundaries

The injection points in `nbtsearch.c` pause the scan at a specific block before
the merge completes.  Session 2 performs the merge (and optionally a split) then
wakes up Session 1.

### Case 1: Forward Scan Wait → Simple Merge

**Session 1:**
```sql
DROP TABLE IF EXISTS merge_test CASCADE;
CREATE TABLE merge_test (id int);
ALTER TABLE merge_test SET (autovacuum_enabled = false);
INSERT INTO merge_test SELECT i FROM generate_series(1, 10000) i;
CREATE INDEX merge_test_idx ON merge_test(id);
DELETE FROM merge_test WHERE id % 20 != 0;
VACUUM merge_test;

SELECT injection_points_attach('before_read_next_page', 'wait');

-- Pauses at block 4
SELECT count(1) FROM merge_test WHERE id >= 1 AND id <= 3000;
```

**Session 2:**
```sql
SELECT * FROM bt_merge('merge_test_idx', 10.0, 90.0, 10);

SELECT injection_points_wakeup('before_read_next_page');
SELECT injection_points_detach('before_read_next_page');
```

**Session 1 (After Resume):**
```sql
SELECT * FROM bt_index_parent_check('merge_test_idx');
SELECT * FROM bt_index_check('merge_test_idx');
```

---

### Case 2: Backward Scan Wait → Simple Merge

**Session 1:**
```sql
DROP TABLE IF EXISTS merge_test CASCADE;
CREATE TABLE merge_test (id int);
ALTER TABLE merge_test SET (autovacuum_enabled = false);
INSERT INTO merge_test SELECT i FROM generate_series(1, 10000) i;
CREATE INDEX merge_test_idx ON merge_test(id);
DELETE FROM merge_test WHERE id % 20 != 0;
VACUUM merge_test;

SELECT injection_points_attach('before_read_prev_page', 'wait');

-- Pauses at block 2
SELECT * FROM merge_test WHERE id <= 3000 ORDER BY id DESC;
```

**Session 2:**
```sql
SELECT * FROM bt_merge('merge_test_idx', 10.0, 90.0, 10);

SELECT injection_points_wakeup('before_read_prev_page');
SELECT injection_points_detach('before_read_prev_page');
```

**Session 1 (After Resume):**
```sql
SELECT * FROM bt_index_parent_check('merge_test_idx');
SELECT * FROM bt_index_check('merge_test_idx');
```

---

### Case 3: Forward Scan Wait → Merge → Split

**Session 1:**
```sql
DROP TABLE IF EXISTS merge_test CASCADE;
CREATE TABLE merge_test (id int);
ALTER TABLE merge_test SET (autovacuum_enabled = false);
INSERT INTO merge_test SELECT generate_series(1, 5000);
CREATE INDEX merge_test_idx ON merge_test(id);
DELETE FROM merge_test WHERE id BETWEEN 375 AND 732;
DELETE FROM merge_test WHERE id BETWEEN 755 AND 1088;
VACUUM merge_test;

SELECT injection_points_attach('before_read_next_page', 'wait');

-- Pauses at block 4
SELECT count(1) FROM merge_test WHERE id >= 1 AND id <= 3000;
```

**Session 2:**
```sql
SELECT * FROM bt_merge('merge_test_idx', 10.0, 90.0, 10);

-- Trigger a page split on the merged page
INSERT INTO merge_test SELECT generate_series(367, 367 + 500);

SELECT injection_points_wakeup('before_read_next_page');
SELECT injection_points_detach('before_read_next_page');
```

**Session 1 (After Resume):**
```sql
SELECT * FROM bt_index_parent_check('merge_test_idx');
SELECT * FROM bt_index_check('merge_test_idx');
```

---

### Case 4: Backward Scan Wait → Merge → Split

**Session 1:**
```sql
DROP TABLE IF EXISTS merge_test CASCADE;
CREATE TABLE merge_test (id int);
ALTER TABLE merge_test SET (autovacuum_enabled = false);
INSERT INTO merge_test SELECT generate_series(1, 5000);
CREATE INDEX merge_test_idx ON merge_test(id);
DELETE FROM merge_test WHERE id BETWEEN 375 AND 732;
DELETE FROM merge_test WHERE id BETWEEN 755 AND 1088;
VACUUM merge_test;

SELECT injection_points_attach('before_read_prev_page', 'wait');

-- Pauses at block 2
SELECT * FROM merge_test WHERE id <= 3000 ORDER BY id DESC;
```

**Session 2:**
```sql
SELECT * FROM bt_merge('merge_test_idx', 10.0, 90.0, 10);

-- Trigger a page split on the merged page
INSERT INTO merge_test SELECT generate_series(367, 367 + 500);

SELECT injection_points_wakeup('before_read_prev_page');
SELECT injection_points_detach('before_read_prev_page');
```

**Session 1 (After Resume):**
```sql
SELECT * FROM bt_index_parent_check('merge_test_idx');
SELECT * FROM bt_index_check('merge_test_idx');
```
