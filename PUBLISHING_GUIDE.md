# Publishing Guide for How-to-CLI

This guide will help you publish the howto-cli package to PyPI so that users can install it using `pip install howto-cli`.

## 🎯 Quick Start

```bash
# 1. Build the package
python -m build

# 2. Check the package
twine check dist/*

# 3. Upload to Test PyPI (first)
twine upload --repository testpypi dist/*

# 4. Upload to PyPI (production)
twine upload dist/*
```

## 📋 Prerequisites

1. **Create PyPI Account**: If you don't have one, register at https://pypi.org/account/register/
2. **Install Build Tools**: `pip install build twine`
3. **Configure API Token**: Create an API token in your PyPI account settings
4. **Setup API Token**: `pip install twine && twine configure`

## 🔧 Setup PyPI Access

### Option 1: API Token (Recommended)
```bash
# Configure twine with API token
twine configure
# Enter your username (usually your PyPI username)
# Enter your password (the API token you generated)
```

### Option 2: Setup Credentials
```bash
# Create .pypirc file in your home directory
cat >> ~/.pypirc << EOF
[distutils]
index-servers =
    pypi
    testpypi

[pypi]
username = __token__
password = your-pypi-api-token

[testpypi]
repository = https://test.pypi.org/legacy/
username = __token__
password = your-test-pypi-api-token
EOF
```

## 🚀 Publishing Process

### Step 1: Check Package Name Availability

First, check if `howto-cli-ai` is available on PyPI:

```bash
# Check if package name is available
pip search howto-cli-ai

# Also check the package name directly on pypi.org
# https://pypi.org/project/howto-cli-ai/
```

### Step 2: Prepare the Package

```bash
# Ensure your working directory is clean
git status

# Build the package
python -m build
```

### Step 2: Test the Package Locally

```bash
# Install the built package locally
pip install dist/howto_cli-0.1.0-py3-none-any.whl

# Test the CLI
how setup
how to "list files in current directory"

# Uninstall after testing
pip uninstall howto-cli
```

### Step 3: Check the Package

```bash
# Validate the package metadata
twine check dist/*
```

Fix any errors before proceeding. Common issues:
- Missing license file
- Invalid metadata
- Missing required files

### Step 4: Upload to Test PyPI

```bash
# Upload to test PyPI first (always do this before production)
twine upload --repository testpypi dist/*
```

### Step 5: Test Install from Test PyPI

```bash
# Install from Test PyPI
pip install --index-url https://test.pypi.org/simple/ howto-cli-ai

# Test installation
how setup
how to "test command"

# Uninstall test version
pip uninstall howto-cli
```

### Step 6: Upload to Production PyPI

```bash
# Upload to the real PyPI
twine upload dist/*
```

### Step 7: Verify Production Install

```bash
# Install from production PyPI
pip install howto-cli-ai

# Test the installation
how setup
how to "list all files"

# Verify the command works
echo "✅ Package successfully published and working!"
```

## 🛠️ Package Maintenance

### Updating Version

1. Update version in `pyproject.toml`:
   ```toml
   version = "0.2.0"  # Increment version
   ```

2. Update version in code if needed
3. Commit the changes:
   ```bash
   git add pyproject.toml
   git commit -m "Bump version to 0.2.0"
   git push
   ```

4. Build and publish:
   ```bash
   python -m build
   twine upload dist/*
   ```

### Version Numbering
- **0.1.0** (Major.Minor.Patch):
  - **Major**: Breaking changes
  - **Minor**: New features (backward compatible)
  - **Patch**: Bug fixes

### Post-Publishing Checklist

- [ ] Test installation on a clean system
- [ ] Verify documentation links work
- [ ] Update GitHub releases page
- [ ] Announce in relevant communities
- [ ] Monitor download statistics

## 🔍 Troubleshooting

### Common Issues

#### "User not authorized" Error
- Check your PyPI token is correct
- Verify you have package upload permissions
- Try refreshing your API token

#### "Package name already exists" Error
- Choose a different package name
- Or check if this is a different package (contact PyPI support)

#### Build Failures
- Check `python -m build` output for errors
- Ensure all dependencies are specified correctly
- Verify your pyproject.toml is valid

#### Twine Upload Failures
- Check your internet connection
- Verify PyPI is operational (https://status.pypi.org/)
- Try uploading smaller packages first

### Getting Help

- **PyPI Documentation**: https://packaging.python.org/
- **Twine Documentation**: https://twine.readthedocs.io/
- **GitHub Issues**: Report issues in the project repository

## 📊 After Publishing

### Monitoring
- **PyPI Dashboard**: https://pypi.org/project/howto-cli/
- **Download Stats**: Check download numbers over time
- **Error Reports**: Monitor GitHub issues and user feedback

### Promoting Your Package

1. **GitHub README**: Ensure installation instructions are clear
2. **Social Media**: Share on relevant platforms
3. **Tech Communities**: Post on Reddit, Hacker News, Dev.to
4. **Documentation**: Keep README and online docs updated

### User Support

- Monitor GitHub issues for bug reports
- Respond to user questions and feedback
- Consider creating a Discord or Slack community
- Write troubleshooting guides for common issues

## 🔄 Automated Publishing (Optional)

For frequent releases, consider setting up GitHub Actions:

```yaml
# .github/workflows/publish.yml
name: Publish to PyPI

on:
  release:
    types: [published]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install build twine
    - name: Build package
      run: python -m build
    - name: Publish to PyPI
      env:
        TWINE_USERNAME: __token__
        TWINE_PASSWORD: ${{ secrets.PYPI_API_TOKEN }}
      run: twine upload dist/*
```

Set `PYPI_API_TOKEN` in your GitHub repository secrets.

## 📝 Notes

- **Test PyPI**: Always test on test.pypi.org first
- **Version Management**: Follow semantic versioning
- **Documentation**: Keep README.md and docs up to date
- **Security**: Never commit tokens or passwords to version control
- **Backups**: Keep local copies of your package releases

---

🎉 **Congratulations!** Once you complete this guide, users worldwide can install your package with `pip install howto-cli-ai`!
