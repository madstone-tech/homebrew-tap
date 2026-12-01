# Madstone Tech Homebrew Tap

Official Homebrew tap for [Madstone Tech](https://github.com/madstone-tech) tools. Documentation: [docs.mdstn.dev](https://docs.mdstn.dev).

## Installation

```bash
brew tap madstone-tech/tap

# Casks
brew install --cask ayida

# Formulae
brew install ason
```

Or install without tapping first: `brew install --cask madstone-tech/tap/ayida`.

## Casks

| Cask | Description | Docs |
|---|---|---|
| [`ayida`](https://github.com/madstone-tech/ayida) | Compile C4 software architecture from HCL into diagrams, docs and queries | [docs](https://docs.mdstn.dev/ayida/) |
| [`mdstn-cipher`](https://github.com/madstone-tech/cipher-core) | Zero-knowledge file encryption and key management CLI | [docs](https://docs.mdstn.dev/cipher/) |
| [`flint`](https://github.com/madstone-tech/flint) | Issue temporary Amazon Bedrock bearer tokens from an AWS profile | [docs](https://docs.mdstn.dev/tools/flint/) |
| [`git-msg`](https://github.com/madstone-tech/git-msg) | AI-assisted git commit message generator with multi-provider LLM support | [docs](https://docs.mdstn.dev/tools/git-msg/) |
| [`loko`](https://github.com/madstone-tech/loko) | **Deprecated** — renamed to `ayida`. See [upgrading from loko](https://docs.mdstn.dev/ayida/upgrading-from-loko/) | |

## Formulae

| Formula | Command | Description | Docs |
|---|---|---|---|
| [`ason`](https://github.com/madstone-tech/ason) | `ason` | Project scaffolding from Jinja2-style templates | [docs](https://docs.mdstn.dev/tools/ason/) |
| [`veve-cli`](https://github.com/madstone-tech/veve-cli) | `veve` | Fast, themeable markdown-to-PDF converter | [docs](https://docs.mdstn.dev/tools/veve-cli/) |
| [`kbvault`](https://github.com/madstone-tech/mdstn-kb-mcp) | `kbvault` | Knowledge base CLI for humans and LLM agents (CLI, TUI, HTTP API, MCP) | |

## Upgrading

```bash
brew update && brew upgrade
```

## Maintenance

This tap is maintained automatically by [GoReleaser](https://goreleaser.com/). When a tool publishes a release, GoReleaser:

- Updates the formula or cask with the new version
- Calculates and updates SHA256 checksums
- Commits and pushes the change to this tap

Manual edits to formulae and casks are overwritten on the next release.
