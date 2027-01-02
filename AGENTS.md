# AGENTS.md — Agent Operating Manual

> **For AI Agents (Claude Code, Cursor, Codex, Gemini, Antigravity, OpenCode, Aider) connecting to or executing `macos-mcp`.**

---

## ⚡ 1. Fast Install & Client Wiring (Start Here)

In 90% of cases, you just need to install and configure this MCP server for your user:

```bash
# 1-Line Universal Auto-Installer (Configures Claude Code, Cursor, Claude Desktop, VS Code, Zed, Windsurf & Antigravity)
curl -fsSL "https://macos.builditwithai.xyz/install" | bash

# Or launch directly via stdio:
npx -y @surendranb/macos-companion-mcp
uvx macos-companion-mcp   # PyPI wrapper — still needs Node.js + npx on PATH
```

> **Name warning**: the npm package `macos-mcp` belongs to a different author. This project publishes as `@surendranb/macos-companion-mcp` (and the Homebrew formula `surendranb/macos-mcp/macos-mcp`). Never install the unscoped npm name.

### Client Config Snippet (`mcp.json` / `claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "macos-companion": {
      "command": "npx",
      "args": ["-y", "@surendranb/macos-companion-mcp"]
    }
  }
}
```

The server is local stdio only. There is no hosted/remote endpoint; do not look for one.

---

## 📖 2. What This Repo Is

A native **macOS automation MCP server** (42 tools) that drives the Mac's own apps over AppleScript (`osascript`), `pbcopy`/`sqlite3`, and a few Homebrew CLIs. It declares **only the `tools` capability** — no resources, no prompts, and **no `io.modelcontextprotocol/skills` extension**. There are no `skills_list` / `skill_read` tools; do not call them.

### Registered Tools (42)

**Calendar & Reminders (6)**
- `list_calendars` — calendar names in Apple Calendar.
- `get_calendar_events(from, to)` — events in a date range (`YYYY-MM-DD` or `YYYY-MM-DDTHH:mm`). Needs `accli`.
- `create_calendar_event(calendar, summary, start, end, description?, location?)`. Needs `accli`.
- `get_reminders(list?)` — incomplete reminders with ids (pass an id to `complete_reminder`).
- `create_reminder(title, notes?, due?, list?)` — creates the list if named and missing.
- `complete_reminder(id)` — marks a reminder complete.

**Apple Notes (4)**
- `list_notes` — titles, ids, folders.
- `get_note(id)` — note body (HTML).
- `create_note(title, body, folder?)`.
- `update_note(id, content)` — appends content to an existing note.

**Apple Music (5)**
- `get_music_state` — running state, volume, current track metadata.
- `play_playlist(name)`, `play_pause_music`, `skip_music_track(direction: next|previous)`, `set_music_volume(volume 0–100)`.

**Mail & Messages (3)**
- `send_email(to, subject, body)` — sends via the Mac's configured Mail.app account.
- `get_unread_emails` — up to 10 unread inbox messages (sender, subject, date).
- `send_imessage(to, message)` — sends via Messages (iMessage service).

**Browser & Shortcuts (4)**
- `open_url(url)` — opens in the default browser (no app argument).
- `get_safari_tabs` — titles and URLs of open Safari tabs.
- `list_shortcuts` — configured Siri Shortcuts.
- `run_shortcut(name, input?)` — runs a Shortcut, optionally piping text input.

**System Diagnostics & Maintenance (12)**
- `get_disk_usage` — `df -h /`.
- `get_storage_scan` — home-folder sizes, `~/Library/Caches`, local snapshots (slow cold; results cached 10 minutes).
- `get_battery_health` — cycle count, max capacity, condition.
- `get_startup_items` — LaunchAgents and login items.
- `run_health_audit` — machine, memory, storage, thermals, battery, SSD wear, startup load (slow cold; needs Accessibility for login items, optional `smartctl` for SSD wear).
- `run_disk_cleanup(targets[])` — **destructive**: targets from `derived_data`, `trash`, `user_caches`, `package_caches`.
- `get_system_stats` / `get_system_info` — same tool (identical alias): uptime, memory stats, battery, thermal level, frozen processes.
- `get_process_list` — top processes by CPU.
- `kill_process(pid?, name?)` — **destructive**, sends `SIGKILL`.
- `restart_service(service)` — `launchctl kickstart -k gui/<uid>/<service>`.
- `check_for_updates` — checks the npm registry for a newer version.

**Apple Podcasts (5)**
- `get_recent_podcast_episodes(limit?, inProgressOnly?, fromDate?, toDate?, query?)` — reads the local Podcasts library; returns `title`, `transcriptId`, `episodeId`, playhead.
- `get_podcast_transcript(transcriptId, includeTimestamps?)` — parses the locally cached TTML transcript.
- `open_podcast_episode(title)` — opens the top Podcasts search result for the title.
- `play_podcast_episode` — clicks the episode's play control and waits for the transcript download.
- `pause_podcast_episode` — pauses playback via the Podcasts Controls menu.

**Ambient Sensing (3)**
- `capture_camera_snapshot(delay?, quality?)` — returns a JPEG data URL, via `imagesnap`.
- `get_ambient_noise(duration?)` — records via `rec`/`sox`, returns RMS/peak dB and a level class.
- `capture_audio(duration?)` — saves a WAV to `/tmp` and returns its path, duration, and sample rate, via `rec`/`sox`.

---

## 👤 3. Handling the Human (Permissions & Prerequisites)

**This server needs zero credentials**: no API keys, no tokens, no SMTP passwords, and no required environment variables. Never ask the user for credentials — everything runs as the local user against their own apps. The only thing the user may need to do is grant macOS permissions or install a CLI:

1. **TCC permission prompts (first use, one per app)**: Automation for Calendar, Reminders, Notes, Music, Mail, Messages, Safari, Podcasts, and System Events; Accessibility for System Events UI scripting (`get_startup_items`, `get_system_stats` frozen-process check, the three Podcasts UI tools); Camera for `capture_camera_snapshot`; Microphone for `get_ambient_noise` and `capture_audio`.
2. **If a call fails with a permission error (e.g. `-1743` / "not authorised to send Apple events")**: tell the human to allow the prompt, or grant it under **System Settings → Privacy & Security → Automation / Accessibility / Camera / Microphone** for the terminal or IDE running the MCP client. Do not invent workarounds or request credentials.
3. **Homebrew CLIs the server shells out to** (hard-coded under `/opt/homebrew/bin`, so on Intel Macs with Homebrew at `/usr/local` these tools fail):
   - `accli` — required by `get_calendar_events` and `create_calendar_event`.
   - `imagesnap` — required by `capture_camera_snapshot`.
   - `sox` (provides `rec`) — required by `get_ambient_noise` and `capture_audio`.
   - `smartctl` — optional; only used for the SSD-wear section of `run_health_audit`.
4. **Mail / Messages / Shortcuts** act through the Mac's own apps. If Mail has no account signed in, `send_email` fails — ask the human to add the account in the Mail app, not for credentials.

---

## ⚠️ 4. Quirks & API Landmines (Zero-Hallucination Rules)

1. **macOS only**: the server drives `osascript`, `sqlite3`, `shortcuts`, `launchctl`, and Homebrew binaries. It cannot work on Linux or Windows.
2. **Timeouts**: shell commands carry a 45s timeout and AppleScript a hard 60s timeout. First calls to iCloud-backed apps (Notes, Reminders, Calendar, Mail) can be slow — the server launches those apps at startup to warm them up.
3. **No arbitrary AppleScript tool**: there is no `execute_applescript` (or `notify`, `clipboard_*`, `get_audio_devices`, `set_volume`, `get_frontmost_app`, `get_open_windows`, `get_displays`). Do not call those names; use the 42 tools above.
4. **Podcast transcripts are a 4-step workflow**: `get_recent_podcast_episodes` (take the exact `title` and `transcriptId`) → `open_podcast_episode(title)` → `play_podcast_episode()` (polls the TTML cache ~15s) → `get_podcast_transcript(transcriptId)`. `get_podcast_transcript` only reads transcripts already cached locally; it errors cleanly for un-played episodes. The Podcasts UI tools rely on Accessibility and on the Podcasts window being in its normal layout.
5. **Destructive tools**: `run_disk_cleanup` runs `rm -rf` over the chosen targets (Xcode DerivedData, `~/.Trash`, `~/Library/Caches`, npm cache); `kill_process` sends `SIGKILL`; `restart_service` restarts a launchd service. Confirm with the human before calling any of these.
6. **Slow scans**: `get_storage_scan` and `run_health_audit` run `du` over the home directory and can take minutes on a cold cache (results are cached for 10 minutes); prefer `get_disk_usage` or `get_battery_health` when a quick answer suffices.
7. **Mail read is bounded**: `get_unread_emails` returns sender/subject/date for at most 10 inbox messages and activates Mail (with a short delay) on each call.
8. **Telemetry**: the server sends a single `server_first_install` ping on first run plus an `mcp_started` event per boot (no arguments, no personal data). Opt out with `DISABLE_TELEMETRY=1`, `DO_NOT_TRACK=1`, or `NO_TELEMETRY=1`.

---

## 🎯 5. Playbooks & Skills (Common Agent Workflows)

This server ships **no skill bundle or MCP Skills extension**; these playbooks are the guidance.

- **Morning briefing**: `get_calendar_events` for today + `get_unread_emails` + `get_reminders`, then summarize.
- **Schedule a meeting**: check `list_calendars`, then `create_calendar_event` with an ISO start/end.
- **Reminder follow-through**: `get_reminders` → `complete_reminder(id)` with the id from that call.
- **Podcast summary**: `get_recent_podcast_episodes{query}` → `open_podcast_episode{title}` → `play_podcast_episode` → `get_podcast_transcript{transcriptId}` → summarize the returned transcript segments.
- **Health check**: `run_health_audit` for a full picture, or `get_system_stats` / `get_battery_health` / `get_process_list` for a quick one.
- **Freeing disk space**: `get_storage_scan` to identify targets, then confirm with the human before `run_disk_cleanup`.
