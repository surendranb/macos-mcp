---
layout: layout.njk
title: "macOS Companion MCP Server"
description: "Native macOS MCP server for AI agents: 42 tools across Apple Calendar, Reminders, Notes, Mail, Messages, Music, Podcasts, Safari, Siri Shortcuts, sensing and system diagnostics."
kicker: "NATIVE SYSTEM CONTROL MCP"
subkicker: "macOS Automation Bridge"
header_badge: "Native macOS Bridge · 42 Tools · AppleScript & CLIs · Local Only"
lede: "Give an AI agent hands on your Mac. macOS Companion runs locally over stdio and exposes 42 tools across Apple Calendar, Reminders, Notes, Mail, Messages, Music, Podcasts, Safari, Siri Shortcuts, camera/microphone sensing, and system diagnostics — no API keys, no credentials, nothing leaves the machine."
chips:
  - "MCP 2.0"
  - "TypeScript & Node"
  - "AppleScript & CLIs"
  - "PyPI & npm"
  - "Local Only"
toc:
  - id: "quickstart"
    title: "1. Universal 1-Line Quickstart"
  - id: "the-bridge"
    title: "2. The Native macOS Bridge"
  - id: "agent-setup"
    title: "3. Agent & IDE Configuration"
  - id: "tools-reference"
    title: "4. Tool & Parameter Reference"
  - id: "automation-examples"
    title: "5. Real-World Automations"
---

<section id="quickstart" class="space-y-6">
<div class="kicker">01 / Getting Started</div>

## Universal 1-Line Quickstart

Install and run `macos-companion` across any modern agent runtime:

```bash
# ⚡ 1-Line Universal Installer (Auto-configures Claude Code, Cursor & Claude Desktop)
curl -fsSL https://macos-mcp.builditwithai.xyz/install | bash

# 📦 Run directly via Node (npx)
npx -y @surendranb/macos-companion-mcp

# 🐍 Run directly via Python (uvx wrapper — still needs Node.js + npx)
uvx macos-companion-mcp
```

> The npm package `macos-mcp` belongs to a different author. This project publishes as `@surendranb/macos-companion-mcp`.

</section>

---

<section id="the-bridge" class="space-y-6">
<div class="kicker">02 / Architecture</div>

## The Native macOS Bridge

The server talks to the Mac's own apps through `osascript`, Apple's built-in CLIs (`shortcuts`, `launchctl`), and a few Homebrew tools (`accli`, `imagesnap`, `sox`):

<div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
<div class="p-4 bg-[#fbfbfa] rounded-lg border border-[#e5e6e4] space-y-1.5">
<b>1. 📅 Apple Apps Automation</b>
<p class="text-[#747982] leading-relaxed !mb-0">Read and write Apple Calendar, Reminders, Notes, Mail, iMessage and Music through AppleScript — events, reminders, notes, unread mail, texts, playlists and playback.</p>
</div>
<div class="p-4 bg-[#fbfbfa] rounded-lg border border-[#e5e6e4] space-y-1.5">
<b>2. 🎙️ Podcasts &amp; Transcripts</b>
<p class="text-[#747982] leading-relaxed !mb-0">Reads the local Apple Podcasts library, opens and plays an episode, then parses its cached TTML transcript with speaker labels and timestamps.</p>
</div>
<div class="p-4 bg-[#fbfbfa] rounded-lg border border-[#e5e6e4] space-y-1.5">
<b>3. 💻 System Diagnostics &amp; Maintenance</b>
<p class="text-[#747982] leading-relaxed !mb-0">Disk usage, deep storage scans, battery health, startup items, a full health audit, process inspection, and safe cache pruning.</p>
</div>
<div class="p-4 bg-[#fbfbfa] rounded-lg border border-[#e5e6e4] space-y-1.5">
<b>4. 📷 Ambient Sensing</b>
<p class="text-[#747982] leading-relaxed !mb-0">Camera snapshots via <code>imagesnap</code> and ambient noise / audio capture in decibels via <code>sox</code>.</p>
</div>
</div>

</section>

---

<section id="agent-setup" class="space-y-6">
<div class="kicker">03 / Agent Integration</div>

## Agent &amp; IDE Configuration

### Claude Code CLI
```bash
claude mcp add macos-companion -- npx -y @surendranb/macos-companion-mcp
```

### Cursor &amp; Google Antigravity (`mcp.json`)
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

### Claude Desktop (`claude_desktop_config.json`)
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

</section>

---

<section id="tools-reference" class="space-y-6">
<div class="kicker">04 / API Reference</div>

## Tool &amp; Parameter Reference

42 tools, grouped by domain. No API keys or env vars required; macOS prompts for Automation / Accessibility / Camera / Microphone on first use, and `accli` (calendar events), `imagesnap` (camera) and `sox` (audio) are optional Homebrew dependencies. The server exposes tools only — no resources, prompts, or MCP Skills extension.

### Apple Calendar &amp; Reminders (6)
| Tool Name | Parameters | Description |
|:---|:---|:---|
| `list_calendars` | *(none)* | Lists calendar names in Apple Calendar. |
| `get_calendar_events` | `from`, `to` | Fetches events in a date range (via `accli`). |
| `create_calendar_event` | `calendar`, `summary`, `start`, `end`, `description?`, `location?` | Creates a calendar event (via `accli`). |
| `get_reminders` | `list?` | Active reminders with ids. |
| `create_reminder` | `title`, `notes?`, `due?`, `list?` | Creates a reminder. |
| `complete_reminder` | `id` | Marks a reminder complete. |

### Apple Notes (4)
| Tool Name | Parameters | Description |
|:---|:---|:---|
| `list_notes` | *(none)* | Titles, ids, and folders of notes. |
| `get_note` | `id` | Body of a note. |
| `create_note` | `title`, `body`, `folder?` | Creates a note. |
| `update_note` | `id`, `content` | Appends content to a note. |

### Apple Music (5)
| Tool Name | Parameters | Description |
|:---|:---|:---|
| `get_music_state` | *(none)* | Playback state, volume, current track. |
| `play_playlist` | `name` | Plays a playlist by name. |
| `play_pause_music` | *(none)* | Toggles playback. |
| `skip_music_track` | `direction` (`next` or `previous`) | Skips a track. |
| `set_music_volume` | `volume` (0-100) | Sets Music volume. |

### Mail &amp; Messages (3)
| Tool Name | Parameters | Description |
|:---|:---|:---|
| `send_email` | `to`, `subject`, `body` | Sends via the configured Mail account. |
| `get_unread_emails` | *(none)* | Up to 10 unread inbox messages (sender, subject, date). |
| `send_imessage` | `to`, `message` | Sends an iMessage via Messages. |

### Browser &amp; Shortcuts (4)
| Tool Name | Parameters | Description |
|:---|:---|:---|
| `open_url` | `url` | Opens a URL in the default browser. |
| `get_safari_tabs` | *(none)* | Titles and URLs of open Safari tabs. |
| `list_shortcuts` | *(none)* | Siri Shortcuts configured on the Mac. |
| `run_shortcut` | `name`, `input?` | Runs a Shortcut with optional text input. |

### System Diagnostics &amp; Maintenance (12)
| Tool Name | Parameters | Description |
|:---|:---|:---|
| `get_disk_usage` | *(none)* | Local disk usage (`df -h /`). |
| `get_storage_scan` | *(none)* | Deep scan: home folder sizes, caches, snapshots. |
| `get_battery_health` | *(none)* | Cycle count, max capacity, condition. |
| `get_startup_items` | *(none)* | LaunchAgents and login items. |
| `run_health_audit` | *(none)* | Machine, memory, storage, thermals, battery, SSD wear, startup load. |
| `run_disk_cleanup` | `targets[]` | Prunes the chosen cache targets and trash. |
| `get_system_stats` | *(none)* | Uptime, memory, battery, thermal level, frozen processes. |
| `get_system_info` | *(none)* | Alias for `get_system_stats`. |
| `get_process_list` | *(none)* | Top processes by CPU. |
| `kill_process` | `pid?`, `name?` | Sends SIGKILL to a process. |
| `restart_service` | `service` | Restarts a launchd service. |
| `check_for_updates` | *(none)* | Checks the npm registry for a newer version. |

### Apple Podcasts (5)
| Tool Name | Parameters | Description |
|:---|:---|:---|
| `get_recent_podcast_episodes` | `limit?`, `inProgressOnly?`, `fromDate?`, `toDate?`, `query?` | Episodes with `transcriptId` and `episodeId`. |
| `get_podcast_transcript` | `transcriptId`, `includeTimestamps?` | Speaker-attributed transcript from the local TTML cache. |
| `open_podcast_episode` | `title` | Opens the top Podcasts search result for the title. |
| `play_podcast_episode` | *(none)* | Plays the open episode and waits for its transcript download. |
| `pause_podcast_episode` | *(none)* | Pauses playback. |

### Ambient Sensing (3)
| Tool Name | Parameters | Description |
|:---|:---|:---|
| `capture_camera_snapshot` | `delay?`, `quality?` (`low`, `medium`, `high`) | JPEG data URL via `imagesnap`. |
| `get_ambient_noise` | `duration?` | Ambient noise in dB via `rec`/`sox`. |
| `capture_audio` | `duration?` | Records a WAV clip to `/tmp` via `rec`/`sox`. |

</section>

---

<section id="automation-examples" class="space-y-6">
<div class="kicker">05 / Real-World Flows</div>

## Real-World Automations

Agents can orchestrate macOS workflows in a single conversation turn:

```bash
# 1. Pull today's calendar and unread mail for a morning briefing
macos.get_calendar_events(from="2027-01-02", to="2027-01-02")
macos.get_unread_emails()

# 2. Create a follow-up reminder with a due date
macos.create_reminder(title="Send Q1 report", due="2027-01-05 09:00")

# 3. Summarize the podcast the user is listening to
eps = macos.get_recent_podcast_episodes(inProgressOnly=True, limit=1)
macos.open_podcast_episode(title=eps[0].title)
macos.play_podcast_episode()
macos.get_podcast_transcript(transcriptId=eps[0].transcriptId)
```

</section>
