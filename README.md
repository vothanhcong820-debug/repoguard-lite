# RepoGuard Lite

A small, dependency-free Python CLI that helps developers review local repositories before publishing or opening a pull request.

## Why?

New contributors and small projects can benefit from a quick, understandable repository hygiene check without setting up a hosted service or sharing source code. RepoGuard Lite is an early-stage project, not a replacement for a mature secret scanner.

## Features

- Heuristic checks for common hardcoded credentials and private-key headers.
- Warnings for potentially sensitive filenames and missing project files.
- Text and JSON reports containing file locations, not matched secret values.
- Local-only scanning, with no API keys or external runtime dependencies.
- Example GitHub Actions workflow and automated unit tests.

## Quick start

Requires Python 3.10 or newer. Clone or download this repository, open its directory, then run:

```sh
python -m repoguard .
python -m repoguard /path/to/your/repository --format json
python -m unittest discover -s tests -v
```

On Windows, use `py` instead of `python` if necessary. Optional installation: `python -m pip install .` then run `repoguard .`.

## Exit codes

- `0`: no findings at the selected failure level.
- `1`: findings at the selected failure level.
- `2`: invalid arguments or repository path.

Use `--fail-on warning` to include missing documentation warnings, or `--fail-on never` for report-only mode. The default is `high`.

## Scope and limitations

Only the current working tree is scanned, including untracked files. Common dependency/build directories, symlinks, binary files, non-UTF-8 files, and files larger than 1 MiB are not scanned. Git history and `.gitignore` rules are not evaluated. Findings are heuristic: false positives and false negatives are possible. A clean report does not guarantee security. Reports contain paths and may be sensitive; share only after review. Scan only repositories you own or have permission to inspect. Rotate any real exposed credential rather than simply deleting it from the current file.

## Roadmap

- Configurable ignore rules and maximum file sizes.
- More test fixtures and cross-platform CI.
- Support for pre-commit and standard machine-readable reporting formats.
- Evaluate established secret scanners to avoid duplicating existing capabilities.

## Contributing

Feedback, reproducible bug reports and small pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). This project is at an initial development stage; adoption and community contributions have not yet been established.

## License

MIT. See [LICENSE](LICENSE).
