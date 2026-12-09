# Redplug Media plugins

Images, video, 4K, narration in new voices, music and sung songs, saved singers, backing tracks, subtitles, background removal and web and mobile screen designs on the private Redplug Media MCP server.
개인용 Redplug Media MCP 서버의 이미지·영상·4K, 나레이션과 새 목소리, 음악과 노래, 가수 저장, 반주, 자막, 배경 제거, 웹·모바일 화면 시안.

Version 2.31.0. Setup guide for people and AI agents: https://www.redplug.co.kr/plugin-service/
Machine-readable setup: https://www.redplug.co.kr/downloads/redplug-media/v2/agent-setup.json

Get a connection key at https://www.redplug.co.kr/plugin-service/#key (anyone, any number of times) and put it in the environment variable `REDPLUG_MEDIA_KEY`
(macOS/Linux: `export REDPLUG_MEDIA_KEY=<key>` in ~/.zshrc or ~/.bashrc; Windows: `setx REDPLUG_MEDIA_KEY <key>`). Both plugins read it from
there; restart the app afterwards. AI agents can get and store a key themselves with the key helper described in
agent-setup.json (connection_key.agent_issue).

## Claude Code

```bash
claude plugin marketplace add azossy/redplug-media-plugins
claude plugin install redplug-media@redplug --scope user
```

Includes recipe commands (`/redplug-media:status`, `/redplug-media:backing`, `/redplug-media:cutout`, `/redplug-media:design`, `/redplug-media:image`, `/redplug-media:music`, `/redplug-media:music-video`, `/redplug-media:podcast`, `/redplug-media:product-video`, `/redplug-media:shorts`, `/redplug-media:singer`, `/redplug-media:slideshow`, `/redplug-media:story`, `/redplug-media:subtitles`, `/redplug-media:video`, `/redplug-media:voice`)
and the `media-producer` agent for multi-step productions. Without `REDPLUG_MEDIA_KEY`, a key entered in `/plugin` → Installed →
redplug-media → Configure is used instead.

## Codex (app and CLI)

```bash
codex plugin marketplace add azossy/redplug-media-plugins
codex plugin add redplug-media@redplug
```

## Updates

Each plugin tells the server its version (X-Redplug-Plugin). When a newer one is published here, the server
says so to the agent (first line of its instructions and `server_status` → `plugin`) with the update command, and
the agent updates it and tells you to restart the app. A new version is used only after the app restarts.

- Claude Code: turn on auto-update for this marketplace once (`/plugin` → Marketplaces → redplug → Enable
  auto-update, or `"autoUpdate": true` in `extraKnownMarketplaces.redplug` of `~/.claude/settings.json`); it then
  fetches new versions within 10 minutes of the first message. Now: `claude plugin marketplace update redplug &&
  claude plugin update redplug-media@redplug`. Restart Claude Code (or `/reload-plugins`).
- Codex 0.174 and later fetch new versions by themselves at every start, but that start still runs the old one
  (measured 2026-12-09): restart once more, or run `codex plugin marketplace upgrade redplug` first and restart once.

The plugins contain only the server address, the name of the key variable and the usage skill; never put a key here.

This repository is generated from the private Redplug Media source (clients/build.py). Do not edit it by hand.
