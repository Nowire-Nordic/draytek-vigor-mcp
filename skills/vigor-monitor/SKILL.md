---
name: vigor-monitor
description: Set up a live monitoring dashboard for the user's DrayTek Vigor router — a web page (Claude Artifact) that auto-updates with throughput graphs, a port overview, connected devices and anomaly warnings, fed by a scheduled poll every 5 minutes. Use when the user wants to continuously monitor their Vigor router, see traffic/port/usage over time, get warned about suspicious activity, or "start monitoring" / "set up a dashboard" for the router.
---

# Set up Vigor monitoring (dashboard + scheduled polling)

This skill provisions, for the user's OWN router, two things that work together:

1. **A dashboard** — the bundled `dashboard.html`, published as the user's own private Claude Artifact. It declares the `db` + `user` runtime capabilities and renders live from the artifact's database (throughput & session line charts, a schematic Vigor front-panel port overview, connected devices, and an anomaly-warnings panel), plus an "Uppdatera nu" button.
2. **A scheduled poll** — a recurring task (every 5 minutes) built from the bundled `monitor-task.md`, which reads the router over this plugin's `vigor` MCP server and writes each reading into that artifact's database.

The two are decoupled: the task has router access and writes the database; the page has database access and renders it. Neither needs the other's capability.

Both bundled files are in this skill's directory (reference them at `${CLAUDE_PLUGIN_ROOT}/skills/vigor-monitor/dashboard.html` and `${CLAUDE_PLUGIN_ROOT}/skills/vigor-monitor/monitor-task.md`).

Run the steps in order. Keep the user briefly informed; if a prerequisite is missing, stop and say what to fix.

## Prerequisites (check first)
- The `vigor` MCP server must be connected — i.e. this plugin configured with the user's `router_url` + `api_token`. Verify by calling the Vigor MCP tool `get_system_info` (tool name contains "vigor"). If it errors, tell the user to set the plugin's Router MCP URL + Bearer token (userConfig) and stop.
- The **Artifact** tool, the **ArtifactData** tool, and the **scheduled-tasks** tools must be available. Load deferred ones with ToolSearch, e.g. `select:ArtifactData` and `select:mcp__scheduled-tasks__create_scheduled_task`.

## STEG 1 — read device identity
- Call the Vigor MCP `get_system_info` → device name, model, DrayOS firmware/version.
- Call `get_network_interfaces` → the WAN public IP (the WAN sub-interface, e.g. `eth0.1`, that carries a public/non-private IP).

## STEG 2 — publish the dashboard as the user's own artifact
- Read `${CLAUDE_PLUGIN_ROOT}/skills/vigor-monitor/dashboard.html`.
- Publish it with the **Artifact** tool: `capabilities: {db:{}, user:{}}`, `icon: "chart"`, `title: "Vigor-vakt"`. Do not pass a URL (this creates the user's own new artifact).
- Capture the returned artifact **URL** — every later step uses it.

## STEG 3 — seed the database
- With **ArtifactData**, `set` document `meta/info` on that URL to: `{deviceName, model, firmware, wanIp, pollIntervalMin: 5, status: "ok"}` using the values from STEG 1. (The `samples`, `alerts` and `meta/state` are created by the first poll.)

## STEG 4 — create the scheduled poll
- Read `${CLAUDE_PLUGIN_ROOT}/skills/vigor-monitor/monitor-task.md`.
- Replace every `{{ARTIFACT_URL}}` with the artifact URL from STEG 2.
- Create a recurring scheduled task with the filled-in text as its prompt/body: name `vigor-monitor`, run **every 5 minutes** (e.g. cron `2,7,12,17,22,27,32,37,42,47,52,57 * * * *`), Auto mode, same working folder. The task reads the router and writes the database on each run.

## STEG 5 — finish
- Optionally run the task once now (if the user wants data immediately and you can trigger it) to populate the first reading; otherwise it runs within 5 minutes.
- Give the user the **dashboard URL** and explain, briefly:
  - It updates live; open it in Claude (it reads the artifact database as the signed-in owner).
  - The poll runs **only while the Claude app is open** (scheduled tasks don't run in the cloud); missed runs catch up at next launch.
  - Warnings are **anomaly-based** (new devices, spikes in sessions/upload/ICMP/CPU, syslog keywords). For syslog warnings to have data, the router's logging (Web Syslog buffer) should be enabled.
  - The router reports link status only for SFP+ ports; **RJ45 port link isn't exposed by DrayOS**, so those ports show as "unknown" and can be set manually on the page (click a port → "I bruk / Ej i bruk").

## Notes
- Keep all router operations **read-only** — this skill never changes router configuration.
- The dashboard UI text is Swedish; translate the page if the user prefers another language.
- Re-running this skill publishes a *new* artifact and a *new* task. To update an existing dashboard instead, publish to its existing URL and reuse the existing task.
