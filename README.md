# go-union

![CI](https://img.shields.io/github/actions/workflow/status/honorwhittome33139/go-union/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/honorwhittome33139/go-union?color=blue) ![Version](https://img.shields.io/badge/version-2.6.7-green)

A fast, type-annotated CLI utility built with Click and Rich. go-union automates repetitive text-processing workflows -- read a file, apply transformations (trim, uppercase, enumerate lines), and write results. Configurable via YAML config files with a plugin-ready architecture.

## Features

- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Click-based CLI with --input, --output, --config, and --verbose options
- Rich terminal output with colored, structured formatting and progress indicators
- Cross-platform: tested on Linux, macOS, and Windows
- Full type annotations with mypy/pyright compatibility

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install go-union
# or
pipx install go-union
# or from source
git clone https://github.com/honorwhittome33139/go-union.git
cd go-union && pip install -e .
```

## Usage

```bash
# Process a file with default settings
go-union --input data.txt --output result.txt

# Use a YAML config file and verbose logging
go-union --config config.yaml --verbose

# Pipe from stdin
cat data.txt | go-union --output -

# Show help and version
go-union --help
go-union --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
go-union/
├── src/go_union/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## FAQ

**Is this production-ready?**
Yes, go-union includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, go-union is licensed under the GPL-3.0. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/honorwhittome33139/go-union/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/honorwhittome33139/go-union/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 alex tanaka.
