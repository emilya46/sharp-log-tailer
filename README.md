# sharp-log-tailer

> Lightweight Python CLI utility (a7382f) for log tailer with clean stdout formatting.

## Installation

```bash
git clone https://github.com/emilya46/sharp-log-tailer.git
cd sharp-log-tailer
pip install .
```

## Usage

```bash
log-tailer --input "cache, cobalt, foxtrot"
log-tailer --verbose
```

## Highlights

- Build `0.4.2` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 emilya46.
