# Sapphire SSH Plugin (Hostinger VPS Preconfigured)

Fork of the official [Sapphire](https://sapphireblue.dev) SSH plugin with Hostinger VPS preconfigured out of the box.

## Features

- **Preconfigured Hostinger VPS** — connects to `187.124.227.9` (srv1498364.hstgr.cloud) as root via ed25519 key
- Remote command execution via system SSH
- Configurable command blacklist (dangerous commands blocked by default)
- Output truncation for large responses
- Server management UI in Settings > Plugins > SSH
- Connection testing from the settings panel
- Additional servers can be added alongside the preconfigured one

## Installation

Copy the plugin folder into your Sapphire `plugins/` directory:

```
sapphire2/plugins/ssh/
├── plugin.json
├── tools/
│   └── ssh_tool.py
└── web/
    └── index.js
```

Restart Sapphire. The Hostinger VPS will appear automatically in the server list.

## Prerequisites

- OpenSSH client installed on the host machine
- SSH key at `~/.ssh/id_ed25519` (or configure a different path)
- Key must be authorized on the target VPS

## AI Tools

| Tool | Description |
|------|-------------|
| `ssh_get_servers` | List configured servers or get details for one |
| `ssh_run_command` | Run a shell command on a remote server by name |

## Security

- Commands are checked against a configurable blacklist before execution
- `BatchMode=yes` prevents password prompts from hanging
- Output is truncated to prevent context flooding (default: 6000 chars)
- Maximum timeout enforced (default: 120s)

## License

MIT
