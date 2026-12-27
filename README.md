# asheux/homebrew-tap

Homebrew tap for [`asheux/nit`](https://github.com/asheux/nit) and related projects.

This repository is **auto-maintained** by the `release.yml` workflow in
`asheux/nit`. Each tagged release pushes an updated `Formula/nit.rb` here.
Do not hand-edit the formula, changes will be overwritten on the next release.

## Install

```bash
brew install asheux/tap/nit
```

Or, more explicitly:

```bash
brew tap asheux/tap
brew install nit
```

## Update

```bash
brew update
brew upgrade nit
```

## Supported platforms

- macOS arm64 (Apple Silicon)
- macOS x86_64 (Intel)
- Linux x86_64 and ARM64 (glibc 2.36 or newer)

For platforms not covered by Homebrew (e.g. Windows), see the
[install scripts](https://github.com/asheux/nit#install) on the main repo.
