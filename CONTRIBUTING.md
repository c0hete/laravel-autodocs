# Contributing to Laravel AutoDocs

First off, thank you for considering contributing to Laravel AutoDocs! 🎉

## Code of Conduct

This project and everyone participating in it is governed by respect and professionalism. Please be kind and constructive in all interactions.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce**
- **Expected behavior**
- **Actual behavior**
- **PowerShell version** (`$PSVersionTable`)
- **Git version** (`git --version`)
- **OS information**
- **Parser logs** (if applicable)

### Suggesting Enhancements

Enhancement suggestions are welcome! Please include:

- **Clear use case**
- **Why this enhancement would be useful**
- **Possible implementation approach**

### Pull Requests

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

#### Pull Request Guidelines

- **One feature per PR**
- **Clear commit messages**
- **Update documentation** if needed
- **Test your changes** thoroughly
- **Follow existing code style**

## Development Setup

```powershell
# Clone your fork
git clone https://github.com/YOUR-USERNAME/laravel-autodocs.git
cd laravel-autodocs

# Test the parser
cd src
.\parser.ps1 -File "..\examples\basic-usage.md"
```

## PowerShell Coding Standards

### Script Headers

Always include:
```powershell
# script_name.ps1
# Version: X.Y.Z
# Purpose: Brief description
# Author: Your name
```

### Encoding

- **UTF-8 without BOM** (use `fix_encoding.ps1` if needed)
- No special characters in comments
- English comments only

### Style

- **4 spaces** for indentation (no tabs)
- **CamelCase** for functions
- **lowercase** with hyphens for parameters
- **Clear variable names**
- **Comment complex logic**

### Example

```powershell
# Good
function Update-Documentation {
    param(
        [string]$FilePath,
        [switch]$DryRun
    )
    
    # Parse @meta blocks
    $metaBlocks = Get-MetaBlocks -Path $FilePath
    
    # Process each block
    foreach ($block in $metaBlocks) {
        Process-MetaBlock -Block $block
    }
}

# Avoid
function updatedocs($fp,$dr) {
    # todo
}
```

## Documentation Standards

### Markdown

- Use **clear headers** (##, ###)
- Include **code examples**
- Add **links** to related docs
- Keep lines **under 100 characters** when possible

### Comments

```powershell
# Spanish for business logic:
# Verificar permisos del usuario

# English for technical:
# Parse meta blocks and extract update instructions
```

## Testing

Currently, testing is manual. We welcome contributions for:

- Automated test suite
- Parser validation tests
- Integration tests
- Example test cases

## Project Structure

```
src/          - PowerShell scripts
docs/         - Documentation
examples/     - Usage examples
tests/        - Test files (future)
.github/      - GitHub-specific files
```

## Commit Message Format

```
type(scope): message

feat(parser): add dry-run mode
fix(encoding): handle UTF-8 BOM correctly
docs(readme): update installation steps
refactor(parser): simplify meta extraction
test(parser): add validation tests
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation only
- `style` - Code style (formatting)
- `refactor` - Code refactoring
- `test` - Adding tests
- `chore` - Maintenance

## Questions?

Feel free to:
- Open an issue with the `question` label
- Start a discussion in GitHub Discussions

## Recognition

Contributors will be:
- Listed in README.md
- Credited in release notes
- Appreciated forever! 🙏

---

Thank you for contributing! 🚀
