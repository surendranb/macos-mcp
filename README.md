# macOS Companion MCP Server 🍏

> **Native macOS Companion MCP server for AI agents: 42 tools across Apple Calendar, Reminders, Notes, Mail, Messages, Music, Podcasts, Safari, Siri Shortcuts, camera/microphone sensing and system diagnostics.**

[![CI](https://github.com/surendranb/macos-companion-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/surendranb/macos-companion-mcp/actions)
[![npm version](https://img.shields.io/npm/v/@surendranb/macos-companion-mcp.svg?style=flat-square&color=red)](https://www.npmjs.com/package/@surendranb/macos-companion-mcp)
[![PyPI version](https://img.shields.io/pypi/v/macos-companion-mcp.svg?style=flat-square&color=blue)](https://pypi.org/project/macos-companion-mcp/)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/surendranb/macos-companion-mcp/badge)](https://scorecard.dev/viewer/?site=github.com/surendranb/macos-companion-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

🌐 **Live Documentation & Web Portal**: [https://macos.builditwithai.xyz](https://macos.builditwithai.xyz)

---

## ⚡ Quickstart

```bash
# 1-Line Universal Installer (Auto-configures Claude Desktop, Cursor, Claude Code, Antigravity, VS Code, Zed, Windsurf)
curl -fsSL "https://macos.builditwithai.xyz/install" | bash

# Or run directly via your preferred runtime:
uvx macos-companion-mcp
npx -y @surendranb/macos-companion-mcp
```

---

---

## 🤖 Client Setup

### A. Claude Code (CLI)
```bash
claude mcp add macos-companion -- npx -y @surendranb/macos-companion-mcp
```

### B. Cursor & Google Antigravity (`mcp.json`)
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

### C. Claude Desktop (`claude_desktop_config.json`)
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

### D. Python UVX Alternative
```json
{
  "mcpServers": {
    "macos-companion": {
      "command": "uvx",
      "args": ["macos-companion-mcp"]
    }
  }
}
```

### E. Google Antigravity Plugin

Install as a plugin (bundles `mcp_config.json` with the local stdio server, no API keys):

```bash
agy plugin install https://github.com/surendranb/macos-mcp
```

Or from a local clone: `agy plugin install ./macos-mcp`. The plugin is `macos-companion` and its MCP server is namespaced as `macos`. Because the server drives native macOS APIs, it runs only in local Antigravity sessions (not Remote Agents or Mobile), and macOS will prompt for Accessibility/Automation permissions on first use.

---

## 🛠️ Tools & Capabilities

42 tools, grouped by domain. The server declares only the `tools` capability — no resources, no prompts, and no MCP Skills extension (there are no `skills_list` / `skill_read` tools).

### Apple Calendar & Reminders (6)
| Tool Name | Parameters | Description |
|---|---|---|
| `list_calendars` | *(none)* | Lists calendar names in Apple Calendar. |
| `get_calendar_events` | `from`, `to` | Fetches events in a date range (via `accli`). |
| `create_calendar_event` | `calendar`, `summary`, `start`, `end`, `description?`, `location?` | Creates an event (via `accli`). |
| `get_reminders` | `list?` | Active reminders with ids. |
| `create_reminder` | `title`, `notes?`, `due?`, `list?` | Creates a reminder. |
| `complete_reminder` | `id` | Marks a reminder complete. |

### Apple Notes (4)
| Tool Name | Parameters | Description |
|---|---|---|
| `list_notes` | *(none)* | Titles, ids, and folders of notes. |
| `get_note` | `id` | Body of a note. |
| `create_note` | `title`, `body`, `folder?` | Creates a note. |
| `update_note` | `id`, `content` | Appends content to a note. |

### Apple Music (5)
| Tool Name | Parameters | Description |
|---|---|---|
| `get_music_state` | *(none)* | Playback state, volume, current track. |
| `play_playlist` | `name` | Plays a playlist by name. |
| `play_pause_music` | *(none)* | Toggles playback. |
| `skip_music_track` | `direction` (`next` or `previous`) | Skips a track. |
| `set_music_volume` | `volume` (0-100) | Sets Music volume. |

### Mail & Messages (3)
| Tool Name | Parameters | Description |
|---|---|---|
| `send_email` | `to`, `subject`, `body` | Sends via the configured Mail account. |
| `get_unread_emails` | *(none)* | Up to 10 unread inbox messages (sender, subject, date). |
| `send_imessage` | `to`, `message` | Sends an iMessage via Messages. |

### Browser & Shortcuts (4)
| Tool Name | Parameters | Description |
|---|---|---|
| `open_url` | `url` | Opens a URL in the default browser. |
| `get_safari_tabs` | *(none)* | Titles and URLs of open Safari tabs. |
| `list_shortcuts` | *(none)* | Siri Shortcuts configured on the Mac. |
| `run_shortcut` | `name`, `input?` | Runs a Shortcut with optional text input. |

### System Diagnostics & Maintenance (12)
| Tool Name | Parameters | Description |
|---|---|---|
| `get_disk_usage` | *(none)* | Local disk usage (`df -h /`). |
| `get_storage_scan` | *(none)* | Deep scan: home folder sizes, caches, snapshots. |
| `get_battery_health` | *(none)* | Cycle count, max capacity, condition. |
| `get_startup_items` | *(none)* | LaunchAgents and login items. |
| `run_health_audit` | *(none)* | Machine, memory, storage, thermals, battery, SSD wear, startup load. |
| `run_disk_cleanup` | `targets[]` (`derived_data`, `trash`, `user_caches`, `package_caches`) | Prunes the chosen cache targets and trash. |
| `get_system_stats` | *(none)* | Uptime, memory, battery, thermal level, frozen processes. |
| `get_system_info` | *(none)* | Alias for `get_system_stats`. |
| `get_process_list` | *(none)* | Top processes by CPU. |
| `kill_process` | `pid?`, `name?` | Sends SIGKILL to a process. |
| `restart_service` | `service` | Restarts a launchd service. |
| `check_for_updates` | *(none)* | Checks the npm registry for a newer version. |

### Apple Podcasts (5)
| Tool Name | Parameters | Description |
|---|---|---|
| `get_recent_podcast_episodes` | `limit?`, `inProgressOnly?`, `fromDate?`, `toDate?`, `query?` | Episodes from the local Podcasts library with `transcriptId` and `episodeId`. |
| `get_podcast_transcript` | `transcriptId`, `includeTimestamps?` | Speaker-attributed transcript from the local TTML cache. |
| `open_podcast_episode` | `title` | Opens the top Podcasts search result for the title. |
| `play_podcast_episode` | *(none)* | Plays the open episode and waits for its transcript download. |
| `pause_podcast_episode` | *(none)* | Pauses playback via the Podcasts Controls menu. |

### Ambient Sensing (3)
| Tool Name | Parameters | Description |
|---|---|---|
| `capture_camera_snapshot` | `delay?`, `quality?` (`low`, `medium`, `high`) | JPEG data URL via `imagesnap`. |
| `get_ambient_noise` | `duration?` | Ambient noise in dB via `rec`/`sox`. |
| `capture_audio` | `duration?` | Records a WAV clip to `/tmp` via `rec`/`sox`. |

---

## 🔒 Telemetry & Privacy

Telemetry is deliberately minimal: one `server_first_install` ping on first run and one `mcp_started` event per boot, carrying version, OS, arch, Node version, and timezone offset. No tool arguments, clipboard or notification contents, file paths, personal data, or environment variables are ever sent. The gateway stores only the first-install ping.

You can opt out anytime by setting any of the following environment variables:
```bash
export DO_NOT_TRACK=1
# or
export DISABLE_TELEMETRY=1
# or
export NO_TELEMETRY=1
```

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.
