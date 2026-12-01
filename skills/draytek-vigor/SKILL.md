---
name: draytek-vigor
description: >-
  Operate a DrayTek Vigor router (DrayOS) through its built-in MCP server:
  read system, WAN, LAN, DHCP, wireless, routing and firewall state, and make
  configuration changes via the draysh CLI. Use whenever the user asks to read,
  check, or change router settings, inspect connected clients, back up the
  config, or troubleshoot connectivity on a DrayTek Vigor device.
---

# DrayTek Vigor (DrayOS) router operation

This skill drives a **DrayTek Vigor** router through the MCP server that runs
**on the router itself** (DrayOS exposes a remote HTTP MCP endpoint). You do not
start or host the server — it is reached over the network. This plugin registers
it as an MCP server named **`vigor`**, so tool names are `mcp__vigor__<tool>`
(a manually added server may use another name, e.g. `mcp__vigor2928__<tool>`).

## Tool inventory

Read / diagnostic (safe, no side effects):

- `get_system_info` — device name, LAN MAC, uptime, DrayOS firmware/build/web/core version.
- `get_network_interfaces` — all interfaces with IP + up/down status.
- `get_connected_clients` — DHCP leases + ARP (wired/connected LAN devices).
- `get_wireless_clients` — associated Wi‑Fi clients (MAC, IP, SSID, band, channel, RSSI, rate, traffic).
- `get_cpu_memory` — CPU and memory usage.
- `get_routing_table` — IPv4 routing table.
- `get_syslog` — recent syslog (`lines`, default 50, max 200).
- `ping_host` — connectivity test from the router (`host`; 3 packets, 2s timeout).

Config (read + **write**):

- `draysh_exec` — run `draysh` CLI commands. Reads AND writes config. **This is
  the only write path — treat it with care (see Safety).**

Backup:

- `config_backup` — produces a one-time `.cfg` download link (valid ~5 min).
  **The file is NOT password-protected and contains device credentials. Treat the
  link as a secret:** give it only to the user, never paste it to any external
  service, and note it expires quickly.

Prefer the dedicated read tools over `draysh_exec` for status — they return
clean, structured output. Use `draysh_exec` for anything not covered by a
dedicated tool, and for all configuration reads/writes.

## draysh CLI model

`draysh` is menu/section oriented, **not** a Unix shell. `ip addr`, `ifconfig`,
`cat`, etc. are invalid. A call to `draysh_exec` may contain multiple
newline-separated lines; each line is fed as one interactive step (useful for
menu-driven quick-config forms).

### Find sections

```
search <keyword>          # find a config section by name/title
search -v <value>         # find sections by a current field value
search -v -w <value>      # exact whole-word value match
```

Results print as `[config <path>]` with matching fields under them. The `<path>`
(e.g. `Configuration WAN WAN_Connections_R`) is what every `config` command needs.

### View settings

```
config <path> show format         # entries + field names, types, options, current values
config <path> show format deep     # also expand nested sub-tables
config <path> show list            # entry names only
config <path> show all             # raw JSON
config <path> show changed         # ONLY fields changed from factory default
config <path> show active          # only active/enabled entries
config <path> show nested <entry> <field>
```

Always run `show format` first before writing: it reveals the exact entry name
(shown as `[Entry: ...]`) and the field **keys** in parentheses — those keys, not
the human labels, are what `set-entry` requires. Fields marked
`(hidden — requires X=Y)` only apply when their precondition is met.

### Modify settings

```
config <path> set-entry <name> <field>=<value> [<field>=<value> ...]
config <path> set-entry <n1> <f>=<v> / <n2> <f>=<v>          # multiple entries, '/' separates
config <path> set-nested <entry> <field> <sub-entry> <f>=<v> # write a nested sub-table row
config <path> delete <name> [<name> ...]
config <path> delete all          # delete all non-fixed entries
config <path> reset               # factory-reset all entries in this section
```

Nested / related fields use dotted paths; `[i]` where `i == current row count`
appends a new row:

```
config <path> set-entry <n> <field>=<variant> <field>.<sub>=<v> <field>.<tbl>[0].<subf>=<v>
config <path> set-entry <n> <field>.<tbl>[<i>].delete=1        # delete nested row i (value must be truthy)
```

### Value & quoting rules

- Spaces: quote the whole pair or the value — `"Comment=my rule"` or `Comment="my rule"`.
  An unquoted space splits the token and the rest is rejected.
- `select` / `radio`: an underscore may replace a space — `Auto_Logout=5_min`.
- `checkbox`: `1/0`, `true/false`, `enable/disable`, `enabled/disabled`
  (case-insensitive). Unrecognized values are rejected with a warning.
- `multiple`: comma-separated object names — `Selected=OBJ1,OBJ2`.
- Auto-ID sections (e.g. NAT Port Forwarding): the row Name you pass only fills
  `Comment`; the backend assigns the real row id. Re-read with `show format` /
  `show list` and use the `[Entry: <id>]` value for later edits — reusing your
  original name inserts a **second** row instead of editing.

### exec (diagnostics / operations, not stored config)

```
exec sysinfo | cpu | mem | ps | session | ping | port | services | cfg
exec reboot_system        # reboots the router — destructive, confirm first
```

## Key config paths (DrayOS)

- WAN profiles: `Configuration WAN WAN_Connections_R` (per-WAN: enable, physical
  type/port, IP version, VLAN, DNS mode, MTU, MAC).
- WAN load balance/failover: `Configuration WAN LB_FAILOVER`.
- Dynamic DNS: `Configuration WAN Dynamic_DNS`; WAN budget: `Configuration WAN WAN_Budget`.
- LAN networks / DHCP: `Configuration LAN LAN_Networks_R` (IP, subnet, DHCP
  server, pool, lease, DNS, IPv6 assignment).
- LAN DHCP options: `Configuration LAN LAN_DHCP_OPTIONS`; VLANs: `Configuration LAN ETH_VLAN`.
- Inter-LAN routing: `Configuration LAN LAN_INTER_ROUTE`.
- Wireless radios: `Configuration Wireless_LAN Radio`; SSIDs: `Configuration Wireless_LAN SSID`.
- NAT: `Configuration NAT Port_Forwarding`, `... DMZ_Host`, `... UPnP`.
- Firewall: `Security Firewall Filter_Sets`, `... Content_Filters`, `... Default_FILT`; `Security Defense_Setup`.
- Physical ports: `Configuration Physical_Interface`.

Model/firmware differences exist — never assume a path; confirm with `search`
and `show format` on the actual device.

## Safety rules

1. **Read before writing.** Run `show format` (and `show changed` to see what
   differs from defaults) before any `set-entry`.
2. **Confirm every change.** A config write can drop the user's connection or
   lock them out. State exactly which section, field, old value → new value, and
   get explicit confirmation before calling `draysh_exec` with a write. Changes
   to WAN, LAN IP/subnet, DHCP, firewall, remote management, and anything that
   could sever access deserve extra caution.
3. **Back up first for anything non-trivial.** Run `config_backup` before bulk
   or risky changes and give the user the (secret, short-lived) link.
4. **`delete all`, `reset`, `exec reboot_system`** are destructive — never run
   them without an explicit, specific request and confirmation.
5. **Secrets stay local.** The router URL and Bearer token, the `config_backup`
   link, Wi‑Fi passwords, VPN pre-shared keys, PIN codes, and client MACs are
   private. Never send them to any external service and never put them in a URL,
   commit, or shared file.
6. **Report faithfully.** After a write, re-read with `show changed` or the
   relevant dedicated tool and confirm the value actually took effect; if a
   command returned an error, say so with the output.

## Common recipes

- "What's my WAN/public IP?" → `get_network_interfaces` (the WAN sub-interface,
  e.g. `eth0.1`, shows the public IP) and `config Configuration WAN WAN_Connections_R show format`.
- "What's on my network?" → `get_connected_clients` + `get_wireless_clients`.
- "Change the DHCP pool / router IP / DNS" → `config Configuration LAN LAN_Networks_R show format`,
  propose the `set-entry`, confirm, apply, then re-read.
- "Is the internet up?" → `ping_host 8.8.8.8` and `get_syslog` for WAN events.
- "Back up the config" → `config_backup`, hand the link to the user, note it expires.
