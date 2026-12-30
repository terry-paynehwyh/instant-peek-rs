# instant-peek-rs

Tiny globbing library for batch jobs.

## Why

Built while working on a few side projects; sharing in case it is useful to someone else.

## Features

- Configurable via environment variables or flags
- Handles spaces in file names
- No configuration required to get started
- Well documented and tested
- Clear progress output for long runs

## Getting started

```bash
go install github.com//easy-stat-kit@latest
```

## Usage

```go
const EasyStatKit = require('easy-stat-kit');

EasyStatKit.process('file.txt');
```

## Roadmap

- Add a Windows-specific test matrix
- Add more examples to the README
- Publish prebuilt binaries

## License

MIT
