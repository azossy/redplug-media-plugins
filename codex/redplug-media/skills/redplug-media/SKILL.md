---
name: redplug-media
description: "Use for any image, video, narration (text to speech) or music/song generation through the Redplug Media MCP server, including YouTube thumbnails, 4K image export, product videos and voice-overs (이미지·영상·나레이션·음악·노래 만들기, 썸네일, 4K 내보내기, 제품 영상, 목소리)."
---

# Redplug Media

A private MCP server (`https://ai.redplug.co.kr/v2/mcp`) on two RTX 3090 GPUs. Use its MCP tools for every media request; do not substitute other providers, SSH or scripts for generation.

## Tools

| Need | Tool |
|---|---|
| Readiness, kinds, engines | `server_status` |
| How to write prompts, settings, recipes | `media_guide(kind, topic)` — kinds: overview, image, video, speech, music |
| Check settings and advice without a job or GPU | `plan_generation(kind, ...)` |
| Image (Qwen Image 2.1; edit with `reference_job_id`) | `generate_image` |
| Video (LTX 2.5 default with sound, or `model="wan2.2"`) | `generate_video` |
| 16:9 image to 3840x2160 PNG (`variant`: lanczos, ai, illustration) | `export_image` |
| Narration (Qwen3-TTS: preset voice, `voice_description`, or a registered voice) | `generate_speech`, `list_voices`, `register_voice` |
| Music and songs (ace-step default, `engine="yue2"` for songs with an editable score) | `generate_music` |
| Progress, results, history | `job_status`, `jobs_status`, `get_result`, `list_my_jobs`, `cancel_job` |

Prompt templates (`image`, `video`, `narration`, `song`, `product_video`) and the guides as resources (`guide://redplug-media/<locale>/<kind>`) are also offered.

## Workflow

1. `server_status` (pass `locale` = the user's language, `ko` or `en`, to every tool).
2. Read `media_guide` for the kind when the request is not trivial.
3. `plan_generation` and apply its advice to the prompt.
4. Submit with a new unique `request_id`. Reuse a `request_id` only to resend the identical request after a network failure.
5. Poll `job_status` every `poll_after_seconds`. Report stage and step counts; step counts are not overall progress.
6. `get_result` (one call per output index) returns `download_url` and `sha256`. Download in your shell, verify, and tell the user the saved path:
   `curl -fL -o "<file>" "<download_url>" && shasum -a 256 "<file>"`
   Save into the user's project or `~/Downloads/redplug-media/` unless they named a place. Links stay valid until `expires` (90 days); after that call `get_result` again for a fresh one.

## Rules

- On failure relay `error.code`, `message` and `guidance`, then stop. Never lower quality, switch models or regenerate automatically; the user decides.
- Use LTX (default) for video. Choose Wan 2.2 only when the user asks; it takes 20-55 minutes.
- An existing result is reused with `list_my_jobs` + `get_result`, never by generating again.
- Voice cloning only for the user's own voice or with the speaker's consent (`register_voice(consent=true)`).

## Connection

If the tools are missing or return `MCP-AUTH-*`, the connection key is missing or wrong. The plugins read it from the
environment variable `REDPLUG_MEDIA_KEY`; the user gets a key at https://www.redplug.co.kr/plugin-service/#key (anyone, any
number of times), sets the variable and restarts the app. Never print the key. Clients that sign in with an account instead
(Claude Desktop connectors, Gemini CLI): Claude `/mcp` → Authenticate, Gemini CLI `/mcp auth redplug-media`.
Setup for any client: https://www.redplug.co.kr/plugin-service/
