# MAiDAS Reader — Claude Code Plugin

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin for browsing [MAiDAS](https://maidas.dev) (Markdown AI Data Access Standard) compatible websites.

## What it does

MAiDAS Reader lets Claude Code discover and read MAiDAS-compatible sites:

- **Discover** site structure via `/.well-known/index.md`
- **Read schemas** to understand resource fields and actions
- **Browse lists** with pagination, filtering, and sorting
- **Fetch documents** as readable Markdown

## Install

```bash
claude plugin add TheMagicTower/maidas-reader
```

## Usage

```
/maidas maidas.bot
```

or

```
/maidas https://example.com
```

Claude will:
1. Fetch the entry point and show you the site map
2. Ask what you'd like to explore
3. Read schemas, list resources, or fetch individual documents

## Example Session

```
> /maidas maidas.bot

Site: MAiDAS Demo
Description: A sample MAiDAS-compatible site
Version: 0.1.0

Pages:
  - About → /about.md

API Resources:
  - Articles → /articles/
    Schema: /articles/_schema.md

What would you like to explore?
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- No additional dependencies — the plugin uses Claude Code's built-in `WebFetch` tool

## About MAiDAS

MAiDAS (Markdown AI Data Access Standard) is a protocol that lets AI agents read and write web data as Markdown. Learn more at [maidas.dev](https://maidas.dev).

## License

MIT
