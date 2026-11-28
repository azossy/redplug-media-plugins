# Redplug Media plugins

Image, video, 4K export, narration, music, subtitles and background removal on the private Redplug Media MCP server.
개인용 Redplug Media MCP 서버의 이미지·영상·4K 내보내기·나레이션·음악·자막 생성과 배경 제거.

Version 2.13.0. Setup guide for people and AI agents: https://www.redplug.co.kr/plugin-service/
Machine-readable setup: https://www.redplug.co.kr/downloads/redplug-media/v2/agent-setup.json

Get a connection key at https://www.redplug.co.kr/plugin-service/#key (anyone, any number of times).

## Claude Code

```bash
claude plugin marketplace add azossy/redplug-media-plugins
```

Then install from `/plugin` inside Claude Code: it asks for the key and keeps it in the system credential store.
Includes recipe commands (`/redplug-media:status`, `/redplug-media:cutout`, `/redplug-media:image`, `/redplug-media:music-video`, `/redplug-media:podcast`, `/redplug-media:product-video`, `/redplug-media:shorts`, `/redplug-media:slideshow`, `/redplug-media:story`, `/redplug-media:subtitles`, `/redplug-media:video`)
and the `media-producer` agent for multi-step productions.

## Codex (app and CLI)

Put the key in the environment variable `REDPLUG_MEDIA_KEY` (macOS/Linux: `export REDPLUG_MEDIA_KEY=<key>` in ~/.zshrc or ~/.bashrc;
Windows: `setx REDPLUG_MEDIA_KEY <key>`), restart the app, then:

```bash
codex plugin marketplace add azossy/redplug-media-plugins
codex plugin add redplug-media@redplug
```

Both apps refresh this marketplace from Git, so new versions reach installed plugins.
The plugins contain only the server address, the name of the key variable and the usage skill; never put a key here.

This repository is generated from the private Redplug Media source (clients/build.py). Do not edit it by hand.
