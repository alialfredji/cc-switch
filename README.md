# cc-switch

A CLI that switches Claude Code between AI providers, such as GitHub Copilot or OpenRouter.

- For Claude Code users who want to run it on another provider's models.
- One command to switch, one command to go back to the default.

## Quick start

Needs Node.js 18+.

```bash
npm install -g @alialf/cc-switch
cc-switch providers
```

Switch to Copilot, then back:

```bash
cc-switch auth copilot
cc-switch use copilot
cc-switch default
```

## Usage

```bash
cc-switch --help
cc-switch providers
cc-switch status

cc-switch auth copilot
cc-switch use copilot
cc-switch copilot

cc-switch auth openrouter
cc-switch use openrouter anthropic/claude-sonnet-4

cc-switch default
```

### Commands

- `cc-switch use <provider> [model]`
- `cc-switch auth <provider>`
- `cc-switch default`
- `cc-switch status`
- `cc-switch models [provider]`
- `cc-switch providers`
- `cc-switch proxy <start|stop|status>`

`cc-switch copilot [model]` still works as an older alias.

### Providers

- **Copilot**: runs `copilot-api` as a subprocess with a local proxy.
- **OpenRouter**: direct API.
- **OpenAI**: coming soon.
- **Ollama**: coming soon.

## How it works

`cc-switch use` writes the provider's settings (such as `ANTHROPIC_BASE_URL`) into the `env` block of `~/.claude/settings.json`.
`cc-switch default` removes them again.
Its own config is stored at `~/.config/cc-switch/config.json`.
Output respects `NO_COLOR` and TTY detection.

## License

MIT. See [LICENSE](LICENSE).
