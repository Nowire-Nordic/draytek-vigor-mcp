# DrayTek Vigor Router — Claude Code plugin

Operate a **DrayTek Vigor** router (DrayOS) from Claude Code. The plugin bundles:

- **A skill** (`draytek-vigor`) that teaches Claude how to drive the DrayOS
  `draysh` CLI correctly — section paths, `show format`, `set-entry` syntax,
  quoting rules, and safety around configuration writes.
- **A monitoring skill** (`vigor-monitor`) that sets up a live dashboard for your
  router — see [Monitoring dashboard](#monitoring-dashboard) below.
- **An MCP server registration** pointing at the router's built-in MCP endpoint.

> The MCP server runs **on the router itself** (DrayOS exposes a remote HTTP MCP
> endpoint). This plugin does not host anything — it just connects to it.

## What you can do

Read system info, WAN/LAN/DHCP/wireless/routing/firewall settings, list
connected and wireless clients, read syslog, ping from the router, back up the
config, and make configuration changes — all in plain language.

## Monitoring dashboard

The `vigor-monitor` skill provisions a **live dashboard** for your own router and
a recurring poll that feeds it. Ask Claude to *"set up Vigor monitoring"* (or run
the `vigor-monitor` skill). It will:

1. Read your router's identity (`get_system_info`, `get_network_interfaces`).
2. Publish the bundled `dashboard.html` as **your own** private Claude Artifact
   (it uses the `db` + `user` runtime capabilities and renders live from the
   artifact's database).
3. Create a **scheduled task** that polls the router **every 5 minutes** and
   writes each reading into that artifact's database.

The dashboard shows throughput & session line charts, a schematic Vigor
front-panel **port overview**, connected devices, and an **anomaly-warnings**
panel (new devices, spikes in sessions/upload/ICMP/CPU, and syslog keyword hits),
plus an "update now" button.

Notes and limits:

- Each user gets **their own** dashboard + task pointed at **their own** router —
  nothing is shared between installs, and no router credentials leave your machine.
- The poll runs **only while the Claude app is open** (scheduled tasks don't run
  in the cloud); missed runs catch up on next launch.
- For syslog-based warnings, enable the router's **Web Syslog** buffer.
- DrayOS reports link status only for **SFP+** ports; **RJ45 port link isn't
  exposed**, so those ports show as "unknown" and can be set manually on the page.
- The dashboard UI text is **Swedish** — translate the page if you prefer another
  language.

## Requirements

- A DrayTek Vigor router whose firmware exposes the MCP endpoint, with:
  - the **MCP URL** (e.g. `http://192.168.1.1:3456/mcp`), and
  - a **Bearer token** issued by the router for that endpoint.
- Claude Code on the same network (or with a route) to the router.

## Install (shareable way)

In a Claude Code session:

```bash
/plugin marketplace add <your-org>/draytek-vigor-mcp
```

```bash
/plugin install draytek-vigor@draytek-vigor-marketplace
```

When you enable the plugin, Claude Code prompts for **Router MCP URL** and
**Router MCP Bearer token**. The token is `sensitive` and is stored in your
operating system's secure credential store — **never written into this repo**.
You can change these later from the `/plugin` → Configure screen.

Shell equivalents:

```bash
claude plugin marketplace add <your-org>/draytek-vigor-mcp
```

```bash
claude plugin install draytek-vigor@draytek-vigor-marketplace --scope user
```

### Scopes

- **user** (default) — available in all your projects.
- **project** — writes `.claude/settings.json` (committed). Note: committing the
  enable entry does not download the plugin for collaborators; each person runs
  `claude plugin install draytek-vigor@draytek-vigor-marketplace --scope project`
  once per clone and enters their own router URL + token.

### Try it locally before publishing

```bash
claude --plugin-dir ./draytek-vigor-mcp
```

## Secrets

- The router URL and token are configured via the plugin's config dialog, not in
  the repo. Do not paste real values into any committed file.
- `config_backup` returns a short-lived download link to an **unencrypted** `.cfg`
  containing device credentials — treat that link as a secret.
- `local/` and `*.local.json` are gitignored for your own filled-in copy (see below).

## Your own router (local, not shared)

For direct/offline use without the config prompt, a filled-in copy lives at
`local/vigor.local.json` (gitignored). It mirrors the `mcpServers` shape with
your real URL + token and can be pasted into a project `.mcp.json` or your
`~/.claude.json`. Keep it out of git.

If you already added the router manually (e.g. a server named `vigor2928` in
`~/.claude.json`), you can remove that entry once the plugin is enabled to avoid
a duplicate connection to the same router.

## Safety

The skill instructs Claude to read before writing, confirm every configuration
change (which can drop your connection), back up before risky changes, and never
run `delete all`, `reset`, or `reboot` without an explicit request. Review
proposed `set-entry` commands before approving them.

## Layout

```
draytek-vigor-mcp/
├── .claude-plugin/
│   ├── plugin.json        # manifest + userConfig (router_url, api_token:sensitive)
│   └── marketplace.json   # makes it installable via /plugin marketplace add
├── .mcp.json              # registers the "vigor" HTTP MCP server (uses user_config)
├── skills/
│   ├── draytek-vigor/
│   │   └── SKILL.md         # how to drive DrayOS / draysh
│   └── vigor-monitor/
│       ├── SKILL.md         # sets up the dashboard + 5-min scheduled poll
│       ├── dashboard.html   # the live dashboard (db + user capabilities)
│       └── monitor-task.md  # the scheduled poll's prompt template
├── local/                  # gitignored — your real URL + token
│   └── vigor.local.json
├── .gitignore
└── README.md
```

## License

MIT
