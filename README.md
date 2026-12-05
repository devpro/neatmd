# neatmd

[![CI](https://github.com/devpro/neatmd/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/devpro/neatmd/actions/workflows/ci.yml)
[![PKG](https://github.com/devpro/neatmd/actions/workflows/pkg.yml/badge.svg?branch=main)](https://github.com/devpro/neatmd/actions/workflows/pkg.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=devpro_neatmd&metric=alert_status)](https://sonarcloud.io/dashboard?id=devpro_neatmd)
[![npm version](https://img.shields.io/npm/v/neatmd.svg)](https://www.npmjs.com/package/neatmd)
[![license](https://img.shields.io/npm/l/neatmd.svg)](LICENSE)

> A fast Markdown formatter for clean and consistent documentation.

`neatmd` keeps Markdown files neat, standardizing headings, list indentation, code blocks, and table alignments effortlessly.

## 📦 Installation

Install globally via `npm`:

```bash
npm install -g neatmd
```

Or run it directly without installing using `npx`:

```bash
npx neatmd [files...]
```

## 🚀 Quick Start

### Format a single file

```bash
neatmd README.md
```

### Format all Markdown files in a project

```bash
neatmd "**/*.md"
```

### Check formatting without modifying files (Ideal for CI/CD)

```bash
neatmd --check .
```

## 🛠️ Options & Flags

Flag         | Short | Description                                                                         | Default
-------------|-------|-------------------------------------------------------------------------------------|--------
`--check`    | `-c`  | Show what would change, exit with code 1 if any, see [docs/check.md](docs/check.md) | `false`
`--comments` |       | Also break long comments in source files, see [docs/comments.md](docs/comments.md)  | `false`
`--output`   | `-o`  | Write the result to a file instead of in place, single file mode only               | none
`--version`  | `-V`  | Print current version                                                               | none
`--help`     | `-h`  | Display help menu                                                                   | none

## 🤖 CI Workflow Example

Add `neatmd` to a GitHub Actions workflow to ensure PRs maintain clean docs:

```yaml
name: Lint Docs
on: [push, pull_request]

jobs:
  format-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1  # v7.1.0
        with:
          node-version: 24
      - run: npx neatmd --check .
```

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

[MIT](LICENSE) licensed.
