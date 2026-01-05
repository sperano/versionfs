# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Test Commands

```bash
# Run all tests
go test

# Run tests with coverage
go test -cover

# Run tests verbosely
go test -v

# Run a single test
go test -run TestVersionFS_Write

# Run benchmarks
go test -bench=.

# Run examples
go run ./examples/basic
go run ./examples/detect-find
go run ./examples/multi-extension
```

## Architecture

versionfs is a Go library for managing versioned files with automatic timestamping. Each file write creates a new version with a timestamp suffix.

### Core Concepts

**File Interface**: All file types implement the `File` interface with three methods:
- `Dir()` - directory path relative to root
- `Name()` - base filename without extension
- `Ext()` - extension (supports multi-part like "csv.gz")

**File Naming**: Files follow the pattern `name.ext.timestamp` where timestamp is `YYYYMMDDHHmmss` (e.g., `league.json.20231019140523`).

**Type Registration**: File types are registered with constructors that accept variadic arguments:
```go
vfs.RegisterFileType(LeagueFileType, func(args ...any) versionfs.File {
    return LeagueFile{season: args[0].(int)}
})
```

### Key Types

- `VersionFS` - Main struct managing files under a root path, holds registered constructors
- `FileType` - Integer type for identifying file types (use `iota`)
- `Timestamp` - Wrapper around `time.Time` with multiple format methods
- `Constructor` - Function type `func(args ...any) File`

### File Operations

- `Write(file, data)` - Creates new version, returns timestamp
- `Read(file, timestamp)` - Reads specific version
- `Remove(file, timestamp)` - Deletes specific version
- `Versions(file)` - Lists all versions (newest first)
- `LastVersion(file)` - Gets most recent version
- `HasSome(file)` - Checks if any versions exist
- `Detect(filename, file)` - Validates filename matches pattern, extracts timestamp
- `Find(dir, file)` - Searches directory for matching files

### Error Handling

- Missing directories return empty results (not errors)
- `ErrNoVersions` returned when no versions exist
- Unregistered file types cause panic in `New()`

### Test Data

Tests use `./test-data/` for fixtures and `os.MkdirTemp` for temp directories. Tests run in parallel.
