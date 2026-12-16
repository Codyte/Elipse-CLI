# Elipse-CLI (`e3`)

Command-line automation for **Elipse E3** with structured JSON output and dry-run safety by default. Your AI agent reads projects, checks alarms and unused tags, compares versions and previews screens.

- **Product page:** [startautomation.com.br/en/elipse-cli/](https://startautomation.com.br/en/elipse-cli/) · [Português](README.pt-BR.md)
- **Quick install (PowerShell 7, no administrator rights):**

```powershell
irm https://startautomation.com.br/elipse-cli/install.ps1 | iex
```

## What it covers (46 commands)

- Offline project reading (`.dom`, `.prj`, `.lib`, `.e3pkg`), without opening Elipse E3.
- Analysis: where-used, trace, unused tags, diff, audit and rule checks.
- Screens: inspection, PNG preview and generation from a spec.
- Live E3 session: domain status, tag read and write, queries and batch operations.

See [docs/VERBS.md](docs/VERBS.md) for the complete command reference.

## Requirements

- Windows 10/11 x64 and PowerShell 7.
- Your own licensed Elipse E3 for live commands.
- Nothing is written without `--apply`.

## Ecosystem

Part of [awesome-plc-skills](https://github.com/Codyte/awesome-plc-skills) — a curated list of AI agent skills, deterministic CLIs, MCP bridges, and protocol gateways for PLC, HMI, and industrial automation engineering.

## License

Proprietary commercial software by **START Automação Industrial Ltda**. 14-day free trial. See [LICENSE](LICENSE) and the [EULA](https://startautomation.com.br/elipse-cli/eula).
