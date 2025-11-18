# Laravel AutoDocs

**Automatic documentation synchronization for Laravel projects using @meta blocks**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1+-blue.svg)](https://docs.microsoft.com/en-us/powershell/)
[![Laravel](https://img.shields.io/badge/Laravel-10%2B-red.svg)](https://laravel.com)

---

## 🎯 What is Laravel AutoDocs?

Laravel AutoDocs is an innovative documentation system that keeps your technical documentation automatically synchronized with your code changes. Instead of manually updating documentation files, you embed `@meta` blocks in your code comments, and our parser automatically updates your master documentation.

**Key Innovation:** Your code becomes the single source of truth for documentation updates.

---

## ✨ Features

- ✅ **Automatic Sync**: Code changes → Documentation updates (zero manual work)
- ✅ **@meta Blocks**: Embed documentation instructions in code comments
- ✅ **Version Control**: Automatic version bumping and changelog generation
- ✅ **Git Integration**: Automatic commits after documentation updates
- ✅ **Marker-Based**: No line numbers (immune to file changes)
- ✅ **Multi-Action**: ADD, MODIFY, DELETE, MOVE content
- ✅ **100% Reliable**: Battle-tested with 11/11 successful runs
- ✅ **PowerShell Scripts**: Easy to use, Windows-friendly
- ✅ **Laravel-Focused**: Designed for Laravel project structure

---

## 🚀 Quick Start

### Installation

```powershell
# Clone the repository
git clone https://github.com/c0hete/laravel-autodocs.git

# Navigate to your Laravel project docs folder
cd your-laravel-project/docs

# Copy scripts
Copy-Item laravel-autodocs/src/*.ps1 .

# Copy protocol documentation
Copy-Item laravel-autodocs/docs/06_METADATA_PROTOCOL.md .
```

### Basic Usage

**1. Add @meta block to your code:**

```php
// File: app/Models/User.php

/**
 * @meta-start
 * @session: 2025-11-16-001
 * @file: app/Models/User.php
 * @refs: [DB:SCHEMA_USERS]
 * @changes: Added avatar and timezone fields
 * @doc-update: [DB:SCHEMA_USERS] ADD avatar VARCHAR(255) NULL
 * @doc-update: [DB:SCHEMA_USERS] ADD timezone VARCHAR(50) DEFAULT 'UTC'
 * @meta-end
 */

class User extends Authenticatable
{
    protected $fillable = [
        'name',
        'email',
        'password',
        'avatar',      // NEW
        'timezone',    // NEW
    ];
}
```

**2. Run the parser:**

```powershell
cd docs
.\parser.ps1 -File "..\app\Models\User.php"
```

**3. Results:**

- ✅ MASTER.md automatically updated
- ✅ Version incremented (2.1.0 → 2.1.1)
- ✅ Changelog entry added
- ✅ Git commit created

**That's it!** Your documentation is now in sync.

---

## 📖 Documentation

### Core Guides

- **[METADATA_PROTOCOL.md](docs/06_METADATA_PROTOCOL.md)** - Complete @meta syntax and rules
- **[PARSER_USAGE_GUIDE.md](docs/PARSER_USAGE_GUIDE.md)** - When and how to use the parser
- **[AUTO_VERSIONING_SYSTEM.md](docs/11_AUTO_VERSIONING_SYSTEM.md)** - How versioning works
- **[ENCODING_GUIDE.md](docs/ENCODING_GUIDE.md)** - PowerShell encoding issues (important!)

### Quick References

- **[README_AUTO_VERSIONING.md](docs/README_AUTO_VERSIONING.md)** - Quick start guide
- **[ENCODING_QUICKFIX.md](docs/ENCODING_QUICKFIX.md)** - Fix encoding in 10 seconds
- **[POWERSHELL_STANDARDS.md](docs/POWERSHELL_STANDARDS.md)** - PowerShell best practices

### Examples

- **[basic-usage.md](examples/basic-usage.md)** - Complete example with real code

---

## 🎓 How It Works

### The Problem

Traditional documentation workflow:
```
1. Write code
2. Update documentation manually
3. Commit both
4. Documentation drifts out of sync over time
```

### The Solution

Laravel AutoDocs workflow:
```
1. Write code with @meta blocks
2. Run parser (5 seconds)
3. Documentation auto-updates
4. Git auto-commits
5. Always in sync!
```

### Architecture

```
Code with @meta → Parser extracts → Updates MASTER.md → Versions → Git commit → Done ✅
```

**Key Principle:** Code is the single source of truth, documentation follows automatically.

---

## 🔧 Available Scripts

### Core Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| `parser.ps1` | Parse @meta blocks and update docs | `.\parser.ps1 -File "path/to/file.php"` |
| `update_docs.ps1` | Manual version bump | `.\update_docs.ps1 -Version Minor` |
| `verify_registry.ps1` | Check file registry | `.\verify_registry.ps1` |

### Utility Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| `fix_encoding.ps1` | Fix PowerShell UTF-8 encoding | `.\fix_encoding.ps1 -File "script.ps1"` |
| `cleanup_docs.ps1` | Clean old documentation versions | `.\cleanup_docs.ps1` |

---

## 📋 @meta Block Syntax

### Required Fields

```php
/**
 * @meta-start
 * @session: YYYY-MM-DD-NNN           // Session identifier
 * @file: path/to/file                // File path
 * @refs: [MARKER, MARKER, ...]       // Documentation sections
 * @changes: Description               // Human-readable description
 * @doc-update: [MARKER] ACTION details  // Update instruction
 * @meta-end
 */
```

### Available Actions

| Action | Purpose | Example |
|--------|---------|---------|
| `ADD` | Insert new content | `[DB:SCHEMA] ADD field VARCHAR(255)` |
| `MODIFY` | Change existing content | `[DB:SCHEMA] MODIFY old -> new` |
| `DELETE` | Remove content | `[DB:SCHEMA] DELETE field_name` |
| `MOVE` | Relocate between sections | `[SOURCE] MOVE content TO [TARGET]` |

---

## 🎯 Use Cases

### When to Use

✅ **Always use @meta blocks when:**
- Adding/modifying database fields
- Changing architecture decisions
- Adding new features/modules
- Updating dependencies
- Changing API endpoints
- Modifying authentication/authorization

### When NOT to Use

❌ **Don't use @meta blocks for:**
- Bug fixes (no architectural impact)
- Simple refactoring (same functionality)
- Tests only (unless new test strategy)
- Comments/formatting changes
- Minor UI tweaks

---

## 🏆 Success Story

**Real-world results from production use:**

```
Duration:        6 hours of development
Parser runs:     11
Success rate:    100% (11/11)
Manual edits:    0
Time saved:      ~2 hours vs manual documentation
Version bumps:   11 automatic (2.1.4 → 2.1.15)
Git commits:     11 automatic
Issues:          0
```

**Developer feedback:** "I forgot documentation even existed. The parser just handles it."

---

## 🔍 Example Workflow

### Scenario: Adding a field to database

**1. Create migration with @meta:**

```php
// database/migrations/2025_11_16_add_avatar_to_users.php

/**
 * @meta-start
 * @session: 2025-11-16-001
 * @file: database/migrations/2025_11_16_add_avatar_to_users.php
 * @refs: [DB:SCHEMA_USERS]
 * @changes: Added avatar field for user profiles
 * @doc-update: [DB:SCHEMA_USERS] ADD avatar VARCHAR(255) NULL
 * @meta-end
 */

public function up() {
    Schema::table('users', function (Blueprint $table) {
        $table->string('avatar', 255)->nullable();
    });
}
```

**2. Update model with @meta:**

```php
// app/Models/User.php

/**
 * @meta-start
 * @session: 2025-11-16-001
 * @file: app/Models/User.php
 * @refs: [DB:SCHEMA_USERS]
 * @changes: Added avatar to fillable
 * @doc-update: [DB:SCHEMA_USERS] ADD fillable: avatar
 * @meta-end
 */

protected $fillable = [
    'name',
    'email',
    'password',
    'avatar',  // NEW
];
```

**3. Run parser:**

```powershell
.\parser.ps1 -File "..\database\migrations\2025_11_16_add_avatar_to_users.php"
.\parser.ps1 -File "..\app\Models\User.php"
```

**4. Results:**
- MASTER.md updated with avatar field
- Version: 2.1.0 → 2.1.2 (one increment per file)
- 2 git commits created
- Changelog updated
- Documentation in perfect sync

**Total time:** 30 seconds ⚡

---

## 🛠️ Requirements

- **PowerShell:** 5.1 or higher
- **Git:** For automatic commits
- **Laravel:** 10+ (tested with 11)
- **PHP:** 8.1+ (for Laravel compatibility)
- **Windows:** Primary platform (can be adapted for Linux/Mac)

---

## 📦 Project Structure

```
laravel-autodocs/
├── src/
│   ├── parser.ps1              # Main parser
│   ├── update_docs.ps1         # Version control
│   ├── verify_registry.ps1     # File verification
│   ├── fix_encoding.ps1        # Encoding fixer
│   └── cleanup_docs.ps1        # Cleanup utility
├── docs/
│   ├── 06_METADATA_PROTOCOL.md
│   ├── 11_AUTO_VERSIONING_SYSTEM.md
│   ├── PARSER_USAGE_GUIDE.md
│   ├── ENCODING_GUIDE.md
│   └── ...
├── examples/
│   └── basic-usage.md
└── tests/
    └── (test files)
```

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

### Development Setup

```powershell
# Clone repo
git clone https://github.com/c0hete/laravel-autodocs.git
cd laravel-autodocs

# Run tests (if available)
# .\tests\run-tests.ps1
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Inspired by real-world pain points in Laravel documentation
- Built during the development of HubPersonal app
- Tested in production with 100% success rate

---

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/c0hete/laravel-autodocs/issues)
- **Discussions:** [GitHub Discussions](https://github.com/c0hete/laravel-autodocs/discussions)
- **Author:** [@c0hete](https://github.com/c0hete)

---

## 🗺️ Roadmap

### v1.0 (Current)
- ✅ Core parser functionality
- ✅ @meta block protocol
- ✅ Automatic versioning
- ✅ Git integration
- ✅ PowerShell scripts

### v1.1 (Planned)
- [ ] Linux/Mac support (Bash scripts)
- [ ] Dry-run mode
- [ ] Batch processing
- [ ] Rollback capability
- [ ] Web interface for viewing docs

### v2.0 (Future)
- [ ] VS Code extension
- [ ] Real-time parsing on save
- [ ] Multiple project support
- [ ] Cloud sync
- [ ] Team collaboration features

---

## ⭐ Star History

If you find this project useful, please consider giving it a star! ⭐

---

**Made with ❤️ for Laravel developers who hate manual documentation**

**Version:** 1.0.0  
**Last Updated:** 2025-11-16  
**Status:** Production Ready
