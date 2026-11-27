# Redplug Media plugins

Image, video, 4K export, narration and music generation on the private Redplug Media MCP server.
개인용 Redplug Media MCP 서버의 이미지·영상·4K 내보내기·나레이션·음악 생성.

Version 2.0.1. Setup guide for people and AI agents: https://www.redplug.co.kr/plugin-service/
Machine-readable setup: https://www.redplug.co.kr/downloads/redplug-media/v2/agent-setup.json

## Claude Code

```bash
claude plugin marketplace add azossy/redplug-media-plugins
claude plugin install redplug-media@redplug --scope user
```

## Codex (app and CLI)

```bash
codex plugin marketplace add azossy/redplug-media-plugins
codex plugin add redplug-media@redplug
```

Both apps refresh this marketplace from Git, so new versions reach installed plugins.
The plugins contain only the server address, the public OAuth client id and the usage skill. Sign-in happens in
the browser; an account is required and is created by the Redplug administrator.

This repository is generated from the private Redplug Media source (clients/build.py). Do not edit it by hand.
