# snappy-csv-filter

> Lightweight Python CLI utility (87693f) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/finnallen24/snappy-csv-filter.git
cd snappy-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "quartz, orbit, cache"
csv-filter --verbose
```

## Highlights

- Build `0.3.8` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 finnallen24.
