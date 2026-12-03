# pi-extensions

Personal executable extensions for [Pi](https://pi.dev). Static Pi configuration and prompt templates live in [dotfiles](https://github.com/NhanChau2409/dotfiles).

## Included

- `web_search` uses OpenAI native web search through the selected OpenAI Codex Responses model and Pi's existing OAuth credential.
- `web_fetch` reads public HTTP(S) pages, blocks credentials and private addresses, validates redirects, limits downloads, and marks fetched content as untrusted.

## Install

```bash
pi install git:github.com/NhanChau2409/pi-extensions@v1.0.1
```

Use `/reload` in an existing Pi session after updating.

## Development

```bash
npm install
npm test
npm run typecheck
npm pack --dry-run
```

## License

MIT. See [`NOTICE.md`](NOTICE.md) for web-tool provenance.
