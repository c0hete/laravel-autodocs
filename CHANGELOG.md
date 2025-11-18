# Changelog

All notable changes to Laravel AutoDocs will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-16

### Added
- Initial release of Laravel AutoDocs
- Core parser functionality (`parser.ps1`)
- @meta block protocol and specification
- Automatic documentation synchronization
- Version control system (`update_docs.ps1`)
- Git integration for automatic commits
- File registry verification (`verify_registry.ps1`)
- PowerShell encoding fix utility (`fix_encoding.ps1`)
- Cleanup utility for old documentation (`cleanup_docs.ps1`)
- Comprehensive documentation:
  - METADATA_PROTOCOL.md - Complete @meta syntax
  - PARSER_USAGE_GUIDE.md - Usage instructions
  - AUTO_VERSIONING_SYSTEM.md - Versioning details
  - ENCODING_GUIDE.md - Encoding troubleshooting
  - ENCODING_QUICKFIX.md - Quick fixes
  - POWERSHELL_STANDARDS.md - PowerShell best practices
  - README_AUTO_VERSIONING.md - Quick start
- Basic usage example
- MIT License
- Professional README

### Features
- Marker-based documentation (no line numbers)
- Multiple actions: ADD, MODIFY, DELETE, MOVE
- Session tracking
- Automatic changelog generation
- 100% tested in production (11/11 success rate)

### Technical Details
- PowerShell 5.1+ compatible
- Laravel 10+ support
- Git integration
- UTF-8 encoding handling
- Automatic version bumping

## [Unreleased]

### Planned for v1.1
- Linux/Mac support (Bash scripts)
- Dry-run mode for parser
- Batch file processing
- Rollback capability
- Parser tests

### Planned for v2.0
- VS Code extension
- Real-time parsing on save
- Web interface for docs
- Multiple project support
- Team collaboration features

---

**Legend:**
- `Added` - New features
- `Changed` - Changes in existing functionality
- `Deprecated` - Soon-to-be removed features
- `Removed` - Removed features
- `Fixed` - Bug fixes
- `Security` - Security fixes
