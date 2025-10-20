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

## Version Information

- **TimescaleDB Version**: 2.19.3
- **Branch**: cloudberry3-3.0.0
- **Base Commit**: 95861e123 (2.19.3 Release)
- **Target Database**: Apache Cloudberry 3.0.0 (PostgreSQL 14.4)
