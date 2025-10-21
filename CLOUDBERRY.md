# TimescaleDB for Apache Cloudberry 3.0.0

This branch contains TimescaleDB 2.19.3 configured for Apache Cloudberry 3.0.0, which is based on PostgreSQL 14.4.

## Cloudberry Version

This build targets:
- **Apache Cloudberry**: 3.0.0-devel+dev.2138.g37fce691d3d build dev
- **PostgreSQL Base**: 14.4
- **Architecture**: x86_64-pc-linux-gnu

## Verified Compatibility

PostgreSQL 14.4 (version number 140004) is supported by TimescaleDB 2.19.3:
- ✅ Passes version check: `(version >= 140000) && (version < 150000) && (version != 140014)`
- ✅ All PG14 compatibility shims are in place in `src/compat/compat.h`

## Building for Cloudberry

### Prerequisites

- Apache Cloudberry 3.0.0 installed
- Cloudberry development headers
- CMake 3.15 or greater
- C compiler (gcc or clang)

### Build Instructions

```bash
# 1. Find Cloudberry's pg_config
export CLOUDBERRY_HOME=/path/to/cloudberry
export PG_CONFIG=$CLOUDBERRY_HOME/bin/pg_config

# Verify it's the correct version
$PG_CONFIG --version
# Should show: PostgreSQL 14.4 (Apache Cloudberry 3.0.0...)

# 2. Bootstrap with Cloudberry's pg_config
./bootstrap -DPG_CONFIG=$PG_CONFIG

# 3. Build
cd build && make

# 4. Install to Cloudberry
make install
```

### Testing Installation

Connect to your Cloudberry database and enable TimescaleDB:

```sql
-- Connect to Cloudberry
-- Enable TimescaleDB extension
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- Verify installation
SELECT extname, extversion FROM pg_extension WHERE extname = 'timescaledb';

-- Check compatibility
SELECT timescaledb.get_git_commit();
```

## Known Limitations

⚠️ **Important Considerations**:

1. **MPP Architecture**: Cloudberry uses a master-segment architecture inherited from Greenplum. TimescaleDB's hypertable partitioning is designed for single-node PostgreSQL and may not properly distribute data across Cloudberry segments.

2. **Data Distribution**: Cloudberry's DISTRIBUTED BY clause may conflict with TimescaleDB's time-based partitioning strategy.

3. **System Catalogs**: Cloudberry has modified system catalogs that differ from vanilla PostgreSQL. Some TimescaleDB catalog operations may behave differently.

4. **Background Workers**: TimescaleDB uses PostgreSQL background workers for features like continuous aggregates and compression. These may not work correctly in Cloudberry's distributed environment.

5. **Parallel Query**: Query planning and execution differences between Cloudberry's MPP and PostgreSQL's parallel query may affect performance.

## Recommended Usage

**Best for**: Single-segment Cloudberry deployments or when using TimescaleDB features on the coordinator node only.

**Not recommended for**: Production deployments requiring data distribution across multiple Cloudberry segments.

## Testing Checklist

Before deploying to production, test the following:

- [ ] Extension loads without errors
- [ ] Can create hypertables
- [ ] Insert and query data correctly
- [ ] Time-based queries perform as expected
- [ ] Compression works (if using)
- [ ] Continuous aggregates work (if using)
- [ ] Backup and restore procedures
- [ ] Upgrade path from older TimescaleDB versions

## Support

This is an experimental build for Apache Cloudberry. For issues:

1. Verify the issue occurs on vanilla PostgreSQL 14.4 with TimescaleDB 2.19.3
2. If Cloudberry-specific, file with appropriate details on Cloudberry compatibility

## Build Status and Progress

### Completed Fixes

The following Cloudberry API compatibility issues have been resolved:

1. **Storage Manager API** (`src/compat/compat.h`)
   - Fixed `smgropen()` signature to include `SMgrImpl` and `Relation` parameters
   - Cloudberry uses custom storage manager implementation

2. **Enum Collision** (`src/scanner.h`, 27 files)
   - Renamed `SCAN_DONE`/`SCAN_CONTINUE` to `SCAN_TUPLE_DONE`/`SCAN_TUPLE_CONTINUE`
   - Cloudberry defines conflicting `SCAN_DONE` enum in its executor

3. **DDL Operations** (`src/chunk.c`)
   - Updated `DefineRelation()` to include `dispatch`, `useChangedOpts`, `intoPolicy` parameters
   - Required for Cloudberry's distributed DDL

4. **Result Relation Validation** (`src/compat/compat.h`)
   - Updated `CheckValidResultRel()` to include `mtstate` parameter
   - Added `CheckValidResultRelCompat` macro

5. **COPY Operations** (`src/copy.c`)
   - Updated `BeginCopyFrom()` to include `data_source_cb_extra` parameter
   - Supports Cloudberry's external data sources

6. **VACUUM Operations** (`src/process_utility.c`)
   - Updated `ExecVacuum()` to include `auto_stats` parameter
   - Integrates with Cloudberry's automatic statistics collection

7. **Snapshot Handling** (`src/scanner.c`)
   - Updated `GetSnapshotData()` to include `DTX_CONTEXT_LOCAL_ONLY` parameter
   - Required for Cloudberry's distributed transaction management

8. **Relation Access** (`src/utils.c`, multiple files)
   - Updated `try_relation_open()` calls to include `noWait` parameter

9. **Path Creation** (`src/compat/compat.h`, `src/import/allpaths.c`)
   - Created `add_path_compat()` macro to handle extra `root` parameter
   - Cloudberry's planner requires PlannerInfo context for path operations

10. **Parallel Worker Computation** (`src/import/allpaths.c`)
    - Updated `compute_parallel_worker()` to include `root` parameter

11. **Plan Node Creation** (`src/import/planner.c`)
    - Wrapped `make_result()` with `#ifndef GP_VERSION_NUM`
    - Cloudberry provides its own implementation

12. **Trigger Operations** (`src/nodes/hypertable_modify.c`)
    - Made `fireASTriggers()`/`fireBSTriggers()` non-static for Cloudberry
    - Wrapped with conditional compilation

13. **Sort Operations** (`src/nodes/chunk_append/planner.c`)
    - Wrapped `make_sort()` with `#ifndef GP_VERSION_NUM`
    - Cloudberry made this function public

14. **Subplan Execution** (`src/nodes/chunk_append/exec.c`)
    - Updated `ExecSetParamPlan()` to include `gbl_queryDesc` parameter (NULL)

15. **Planner Hook** (`src/planner/planner.c`)
    - Updated `timescaledb_planner()` signature to include `OptimizerOptions` parameter
    - Updated all planner hook invocations

16. **Dummy Relation Marking** (`src/planner/planner.c`)
    - Updated `mark_dummy_rel()` to include `PlannerInfo *root` parameter

### Current Build State

✅ Compiles successfully through entire `src/` directory (100%)
✅ Compiles through 68% of `tsl/` directory (enterprise features)
⚠️ Stops at `tsl/src/hypercore/hypercore_handler.c` with 3 remaining errors

### Commits Made

1. `a92d89ab7` - cloudberry3 3.0.0: Initial compatibility fixes for Cloudberry APIs
2. `38b99cdc3` - cloudberry3 3.0.0: Fix add_path and compute_parallel_worker signatures
3. `ba7a3003b` - cloudberry3 3.0.0: Fix planner hook and mark_dummy_rel signatures
4. `7ee528d9d` - cloudberry3 3.0.0: Fix TSL/planner API compatibility
5. `899f310d1` - cloudberry3 3.0.0: Fix remaining TSL API compatibility issues

### Remaining Issues

**File**: `tsl/src/hypercore/hypercore_handler.c` (3 errors)

1. `make_new_heap()` - needs createAoBlockDirectory and makeCdbPolicy parameters
2. `finish_heap_swap()` - needs swap_stats parameter
3. `HeapTupleSatisfiesVacuum()` - signature mismatch

### Next Steps

1. Fix remaining 3 errors in `hypercore_handler.c`
2. Complete TSL directory compilation
3. Run test suite with Cloudberry
4. Test basic hypertable creation and queries
5. Document known limitations with Cloudberry's MPP architecture

## Version Information

- **TimescaleDB Version**: 2.19.3
- **Branch**: cloudberry3-3.0.0
- **Base Commit**: 95861e123 (2.19.3 Release)
- **Target Database**: Apache Cloudberry 3.0.0 (PostgreSQL 14.4)
