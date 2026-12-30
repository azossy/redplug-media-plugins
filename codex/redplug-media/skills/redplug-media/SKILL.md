---
name: redplug-media
description: "Use for any media made through the Redplug Media MCP server: images (model choice, edits, partial repaint, outpainting, background removal, 4K export), video clips (model choice, sound, continued scenes, 4K/smooth), narration (text to speech) and new voices made from a description or a consented recording, music and songs sung from lyrics, saved singers singing other songs, backing tracks, subtitles, joining results into product videos, shorts, music videos, slideshows and podcasts, screen designs of web pages and mobile app screens (phone and PC photos, a check list, a preview link), saved characters and products reused across scenes, and result checks (이미지·영상·나레이션·목소리 만들기·음악·노래·가수 저장·다른 노래 부르기·반주·자막·누끼·부분 수정·바깥 넓히기·4K·영상 합치기·쇼츠·뮤직비디오·팟캐스트·썸네일·제품 영상·화면 시안·웹페이지·모바일 앱 화면·캐릭터·제품 저장·결과 점검·모두 저장)."
---

# Redplug Media

A private MCP server (`https://ai.redplug.co.kr/v2/mcp`) on two RTX 3090 GPUs. Use its MCP tools for every media request; do not substitute other providers, SSH or scripts for generation.

## Tools

| Need | Tool |
|---|---|
| Readiness, kinds, engines | `server_status` |
| Limits, presets, recent run times as JSON (plan multi-step work with it) | `media_catalog(kind="video")`: one kind at a time; the whole catalog is about 26 KB |
| How to write prompts, settings, recipes | `media_guide(kind, topic)` — kinds: overview, workflow, compose, subtitle, cutout, backing, singer, check, image, video, speech, music, design |
| Check settings and advice without a job or GPU (generate kinds with their fields; compose, mix, subtitle, cutout, backing, singer, cover, bundle, retouch, expand, enhance, export, check with the tool's arguments in `request`) | `plan_generation(kind, ...)` |
| A file from the user's computer (photo, video, recording) as a job id: get an address, send it with `curl -fsS -T "<path>" "<upload.url>"` | `upload_file` |
| Image (Qwen Image 2.1 default, about 30 s, exact Korean text; `speed="fast"` = 8-step Turbo, much quicker but a different picture — only when the user wants speed; `model="h3-image"` = MiniMax H3-Image, about 4 MP by default up to 4096 px, 10-40 s, most natural people and products, edits too; `model="ming-image"` = Ming-Image-0.2-Design, about 15 s, design drafts and UI with English text, Korean text comes out wrong, no edits; edit with `reference_job_id`; details in `media_guide(kind="image", topic="models")`) | `generate_image` |
| Video (LTX 2.5 default with sound, about a minute; `model="h3"` = MiniMax H3 with sound, about 12 min (with `reference_images` about 14 min; `speed="fast"` about 4 min): steadier faces and products from a first-frame image, and `reference_images` (1-9 jobs, named `<Picture 1>`, `<Picture 2>` … in the prompt) keep the same person or product across clips — pick h3 when quality is worth the wait; `model="wan2.2"`, silent and much slower, `speed="fast"` = 4-step Lightning; `speed="fast"` without h3/wan2.2 is refused, never switched); continue a scene with a video job as `reference_job_id` (`reference_frame` last/first) | `generate_video` |
| 16:9 image to 3840x2160 PNG (`variant`: lanczos, ai, illustration) | `export_image` |
| Narration (Qwen3-TTS: preset voice, `voice_description`, or a registered voice) | `generate_speech`, `list_voices`, `register_voice` |
| Music and songs (ace-step default, `engine="yue2"` for songs with an editable score; yue2 length follows the lyrics: `plan_generation` gives `song_length`, trim exact lengths in compose/mix) | `generate_music` |
| Join clips + narration + background music into one MP4 (trim, cut/fade, ducking); `plan_generation(kind="compose", request=…)` first shows `timeline` (final length, held last frame, cut narration, looping music) | `compose_video` |
| Join narration + music into one audio file | `mix_audio` |
| Repaint only part of an image (`box_area` [x0,y0,x1,y1], or `mask_job_id` of a cutout + `part` background/subject); outside stays pixel for pixel | `retouch_image` |
| Extend an image to a new size (landscape → portrait, banners); the original stays; `anchor` is where the original sits (`anchor="left"` adds space on the right) | `expand_image` |
| Video to 4K (Real-ESRGAN) and/or smoother frame rate 24-60 fps (RIFE 4.26), sound kept, up to 60 s | `enhance_video` |
| Many results as one zip with a manifest (the card's "Save all" does the same) | `bundle_results` |
| Keep favourites (`show_results(pinned=true)` finds them); files are never deleted, `get_result` renews links | `pin_results` |
| Storyboard card of a multi-step production: call once right after submitting, it fills in by itself | `show_project` |
| Background removal of a finished image, 4K export, uploaded photo or saved element picture (BiRefNet): transparent PNG or `background="#RRGGBB"`, `crop`, plus a mask; pass the result as `reference_job_id` to put the product in a new scene (the product is redrawn too; untouched: retouch below) | `remove_background` |
| Backing track of a finished song or an uploaded audio/video (Mel-Band RoFormer): the song without its vocals (index 0) plus the vocals alone (index 1); `semitones` moves the backing to another key with the drums untouched. Use the backing as `music` in `mix_audio`/`compose_video`; `make_subtitles(index=1)` subtitles the lyrics from these vocals (no separation needed). Others' songs may need the rights holder's permission: the user decides | `make_backing` |
| Save the singer of songs made here (generate_music only, never uploads) as a reusable voice: Seed-VC is fine-tuned on the songs' vocal (about 7 min). The finished job is the singer; index 0 is a voice sample | `save_singer`, `list_singers` |
| Have a saved singer sing a finished song or an uploaded song: its vocal is converted to the singer's voice (melody and words kept) and put back on its own backing; index 0 the song, 1 the new vocal. Closest voice: make the song first with the singer's `voice` (engine, style, seed) from `list_singers` | `change_singer` |
| Subtitles for a finished video or audio (Whisper large-v3): SRT, VTT and, for videos, an MP4 with them burned in (`burn_in`, `style` auto/standard/box/shorts). Uses the source's own script (speech text, compose/mix narration, lyrics; a music video takes its song's lyrics) for exact spelling; call it on the final `compose_video` result. Songs are heard from their separated vocals (a make_backing job comes with it, `vocals_job_id`) and nothing is shown where nobody sings; an uploaded song needs `content="song"` (and `language` for Latin-script lyrics) | `make_subtitles` |
| Check a result before using it: loudness (LUFS, true peak), gaps, black or frozen frames, a frame sheet, and narration heard against its script (CER, words not heard as written). Automatic for every speech, music, video, compose, mix, backing, cover and enhance job — read `check` in `job_status` / `wait_for_jobs` / `get_result`; call the tool for another output, an upload or a song's vocals | `check_result` |
| Keep pictures of a person, product or style under a name and use them again (job id + index wherever a picture is accepted) | `save_element`, `list_elements` |
| New version with only some fields changed (new seed unless `keep_seed`) | `remix_job` |
| Wait until jobs finish (25 s per call by default, up to 50 s with `timeout_seconds`) | `wait_for_jobs` |
| Progress, results, history (`get_result` also gives `recipe`: the tool and arguments that made the result, seed included) | `job_status`, `jobs_status`, `get_result`, `list_my_jobs`, `cancel_job` |
| Show results to the user, let them choose (Studio gallery card) | `show_results(job_ids=[...] or recent, title)` |
| A web page or app screen you wrote, photographed in the server's Chrome at phone and PC size (no GPU): first-screen and full-page photos, a measured check list `report.json` graded P0/P1 (console errors, blocked requests, sideways scrolling, text contrast, tap targets, small text) and `preview.url`, a link people open to try it (30 days). One page as `html` (CSS and scripts inline), or an uploaded `.html`/`.zip` as `source_job_id`; pictures from `generate_image` as `assets` (`assets/<name>` in the page). No network: outside addresses, fetch, form posts, popups and iframes are blocked. Read `media_guide(kind="design")` first | `preview_design` |
| The server writes the screen instead (OpenAI gpt-6.2-sol, `model="gpt-6.2-astra"` for harder screens; minutes, a daily limit per key, the prompt goes to OpenAI) and photographs it the same way; revise with `source_job_id` + only what to change. Use only when you cannot write the HTML or the user asks; if server_status `design_writer.available` is false (key, OpenAI credit, budget: its `error`), tell the user and use preview_design | `generate_design` |

Prompt templates (`image`, `video`, `narration`, `song`, `product_video`, `shorts`, `music_video`, `podcast_intro`, `slideshow`, `story_video`) and the guides as resources (`guide://redplug-media/<locale>/<kind>`) are also offered.

## Which tool for what the user wants

| The user wants | Do this |
|---|---|
| A video longer than 15 s (one clip is 4-15 s) | Chain clips: each `generate_video` gets the previous video as `reference_job_id` (`reference_frame="last"`, the default), then `compose_video(clips=[…], transition="cut")` |
| The same person or product in different scenes | Make their images first, then `generate_video(model="h3", reference_images=[{job_id}…])` per scene |
| The whole image changed (style, colours, a new setting for the same thing) | `generate_image(reference_job_id=…)` |
| Only one part changed, the rest pixel for pixel | `retouch_image(box_area=[x0,y0,x1,y1])` (0-1 fractions of the width and height, not pixels) |
| A plain-colour or transparent background | `remove_background(background="#FFFFFF")` (transparent by default) |
| A new scene behind an untouched product | `remove_background` → `retouch_image(mask_job_id=<cutout>, part="background")` |
| Landscape → portrait, a banner, more room around | `expand_image(width, height, anchor)` |
| A 4K still | `export_image` (16:9, or within 0.5% of it); other shapes: make them large with `model="h3-image"` (up to 4096 px) |
| A 4K or smoother video | `enhance_video(upscale="4k", fps=…)` |
| Korean narration in a voice other than Sohee (the only Korean preset, female; `list_voices` shows `gender`) | `generate_speech(voice_description="A Korean man in his 30s, low calm baritone…", language="ko")` → `register_voice(from_job_id, consent=true)` → `voice=<name>` for every paragraph. Write the description in English: Korean descriptions did not set the gender (`media_guide(kind="speech", topic="design-clone")`) |
| A song with singing | Lyrics from the user (or a draft they approved) → `generate_music(lyrics=…, instrumental=false)`; background music → `instrumental=true`. `engine="yue2"` (always sung) refuses `instrumental`, `bpm`, `keyscale`, `count`, `duration_seconds` and `timesignature`: leave them out, put the tempo in `style` |
| A backing track, karaoke, another key | `make_backing(semitones=…)` |
| Their saved singer on another song | `save_singer` once → `change_singer` |
| A finished video from clips, narration and music | `compose_video`; audio only: `mix_audio` |
| Subtitles | `make_subtitles` on the final result (after compose) |
| Another version with one thing changed | `remix_job(changes={…})`; any tool: `get_result(…).recipe` → the same tool with one argument changed and a new `request_id` |
| A narration that says exactly the script, clips without black or frozen frames | Read each result's `check` (automatic); on `flags` tell the user and ask whether to remake it (`remix_job`, new seed) |
| Lyrics sung as written | `make_backing` → `check_result(job_id=<backing>, index=1)` (the vocals against the lyrics) |
| The same character or product across many pictures and clips | `save_element(name, images=[…])` → its job id in `reference_images` / `reference_job_id` |
| Work with the user's own file | `upload_file` → `curl -T` → its job id |
| Everything in one download | `bundle_results` |
| A web page or app screen design | `media_guide(kind="design")` → pictures with `generate_image` → write the HTML → `preview_design(html, assets)` → fix P0 from the report output's `meta.findings` (`get_result`), change only what changed → `show_results` and hand over `preview.url` |

## Smallest calls

Every submitting tool also needs a new `request_id`; pass `locale` everywhere. `<image>` and the like are job ids of
finished results. `plan_generation` checks a call without a job: generate kinds take the fields directly
(`plan_generation(kind="image", prompt=…, preset=…)`), the other kinds take the tool's arguments as `request`
(`plan_generation(kind="compose", request={…})`).

| Tool | plan kind | Call |
|---|---|---|
| `generate_image` | image | `{"prompt": "a red teapot on a walnut table, soft morning light", "preset": "landscape"}` |
| `generate_video` | video | `{"prompt": "slow dolly in, steam rising. Sound: gentle rain, no music.", "model": "ltx2.5", "reference_job_id": "<image>", "duration_seconds": 5}` |
| `generate_speech` | speech | `{"text": "안녕하세요, 레드플러그입니다.", "language": "ko", "voice": "Sohee"}` |
| `generate_music` | music | `{"style": "calm lo-fi instrumental, soft piano", "instrumental": true, "duration_seconds": 30}` |
| `compose_video` | compose | `{"clips": [{"job_id": "<video>"}, {"job_id": "<image>", "still_seconds": 3}], "narration": [{"job_id": "<speech>"}], "music": {"job_id": "<music>", "volume": 0.25}}` |
| `mix_audio` | mix | `{"narration": [{"job_id": "<speech>", "at_seconds": 2}], "music": {"job_id": "<music>", "volume": 0.3}, "format": "mp3"}` |
| `make_subtitles` | subtitle | `{"job_id": "<video>", "style": "auto"}` |
| `remove_background` | cutout | `{"job_id": "<image>", "background": "#FFFFFF", "crop": true}` |
| `make_backing` | backing | `{"job_id": "<song>", "semitones": -2}` |
| `save_singer` | singer | `{"name": "<new singer name>", "songs": [{"job_id": "<song>"}]}` |
| `change_singer` | cover | `{"job_id": "<song>", "singer": "<saved singer>"}` |
| `bundle_results` | bundle | `{"job_ids": ["<image>", "<video>"]}` |
| `retouch_image` | retouch | `{"job_id": "<image>", "prompt": "a small green plant", "box_area": [0.6, 0.1, 0.95, 0.5]}` |
| `expand_image` | expand | `{"job_id": "<image>", "width": 864, "height": 1536, "anchor": "center"}` |
| `enhance_video` | enhance | `{"job_id": "<video>", "upscale": "4k", "fps": 48}` |
| `export_image` | export | `{"job_id": "<image>", "variant": "ai"}` |
| `check_result` | check | `{"job_id": "<backing>", "index": 1}` |
| `save_element` | none | `{"name": "teapot", "images": [{"job_id": "<image>"}], "description": "red enamel teapot"}` |
| `remix_job` | plan the source's kind with the changed fields | `{"job_id": "<image>", "changes": {"prompt": "the same teapot at night"}}` |
| `register_voice` | none | `{"name": "narrator", "from_job_id": "<speech>", "consent": true}` |
| `upload_file` | none | `{"filename": "photo.jpg"}` |
| `preview_design` | none | `{"html": "<!doctype html><html lang=\"en\">…</html>", "assets": [{"job_id": "<image>", "name": "hero.png"}]}` |
| `generate_design` | none | `{"prompt": "booking page for a small bakery: today's bread, pick-up times, warm and plain", "assets": [{"job_id": "<image>", "name": "hero.png"}]}` |

## Output index (`get_result(job_id, index)`)

| Result | index 0 | Then |
|---|---|---|
| Image, video, speech, compose, mix, export, retouch, expand, enhance, upload | the file | — |
| ace-step music with `count` = n | variation 1 | 1 … n-1: the other variations |
| yue2 music | the song | 1: `score.abc` (melody and chords, for `score_from_job_id`) |
| `remove_background` | the PNG | 1: the mask |
| `make_backing` | the backing | 1: the vocals alone |
| `change_singer` | the song | 1: the new vocal alone |
| `save_singer` | a voice sample | the finished job is the singer |
| `make_subtitles` on a video (`burn_in`, default) | the MP4 with subtitles | 1: SRT, 2: VTT |
| `make_subtitles` on audio or `burn_in=false` | SRT | 1: VTT |
| `bundle_results` | the zip (with `manifest.json`) | — |
| A check (`check.job_id`, `check_result`) | `check.json` (meta = the report; the result also has `flags`) | 1 …: one frame sheet JPEG per video (`meta.times`) |
| `save_element` | the first picture | 1 …: the other pictures in the order given |
| `preview_design`, `generate_design` | the phone first screen (default sizes) | find by `meta.role`: `shot` per size, `shot_full` per size, `shot_action` per click, `report` (`report.json`; meta `p0`/`p1`, `findings` = the first groups with one example each, `more_findings`), `html` (`index.html`), `site` (`site.zip`); every answer also has `preview.url` |

Tools that take a result (`compose_video` clips, `export_image`, `make_subtitles` …) use index 0 unless you pass `index`; on `generate_image` and `generate_video` the picture's index is `reference_index` (with `reference_job_id`).

## Workflow

1. `server_status` (pass `locale` = the user's language, `ko` or `en`, to every tool).
2. Read `media_guide(kind=…)` when the request is not trivial: it answers with the basics and lists the topics to read next; for finished pieces follow a recipe in `media_guide(kind="workflow")`.
3. `plan_generation` and apply its advice to the prompt. It checks real job ids, so a step that uses a result can be planned only once that job has finished: plan and submit a production step by step, and estimate its total time from `media_catalog` (each profile's `typical_seconds`, else `expected_seconds`).
4. Submit with a new unique `request_id`. Reuse a `request_id` only to resend the identical request after a network failure.
5. `wait_for_jobs(job_ids=[...], timeout_seconds=50)` until `done` (call again while false; 50 is the longest wait per call and needs half the calls of the default 25); `job_status` is for a single look. The number of your jobs that can wait or run at once is limited (`media_catalog`: `limits.pending_jobs_per_owner`): for a larger batch, use `wait_for_jobs(until="any")` and submit the next one each time a job finishes. Step counts are not overall progress. `job_status` also returns `summary` (engine, speed, size or length, the start of the prompt) and, while running, `estimate.typical_seconds` (median of recent jobs of the same profile, or the configured expectation marked `basis: "configured"`): report elapsed time against it, never as a promise. A waiting job has `queue_position` (1-based, the order the server will pick), `start_in_seconds` and `queue_text` (a forecast to pass on); `plan_generation` returns `queue` (when it would start, how many waiting jobs it delays, whether it holds every GPU) — use it to choose, and tell the user the wait for a long job such as h3.
   Every audio and video result has a `check` (automatic: loudness, gaps, black or frozen frames; narration is also compared with its script). It finishes a few seconds after the job (measured: up to 5 s for narration, about 1 s for a short clip): before you join narrations or clips with `compose_video` / `mix_audio`, wait for their `check.job_id` too and read `flags`; tell the user what was flagged (`media_guide(kind="check")`).
   Pass results to the next tool by `job_id` (compose_video, mix_audio, export_image, reference_job_id); no download needed in between.
   A file the user gives you is not a job id: upload it first with `upload_file` (`media_guide(kind="workflow", topic="files")`).
   Submit jobs that use different GPUs together (image, retouch, expand: GPU 0, h3-image and ming-image also a little of GPU 1; speech, music, export, subtitles, cutout, backing, singer, enhance: GPU 1; video: both; compose, mix, zips and screen designs: none).
6. `get_result` (one call per output index) returns `download_url` and `sha256`. Download in your shell, verify, and tell the user the saved path:
   `curl -fL -o "<file>" "<download_url>" && shasum -a 256 "<file>"`
   Save into the user's project or `~/Downloads/redplug-media/` unless they named a place. Links stay valid until `expires` (90 days); after that call `get_result` again for a fresh one.

## Studio card (what the user sees)

In clients with MCP Apps the generation, compose, mix, export, remix, subtitle, cutout, backing, save_singer, change_singer, retouch, expand, enhance, zip and screen design tools open a card that follows the job and shows
the result large (a design shows its phone and PC photos side by side with the P0/P1 counts, "Open preview" and save-HTML buttons); the user can view it full screen, save it (the client asks where), play audio and press "Use this".
The card has no cancel, remix or 4K buttons: do those with the tools when asked. Read `media_guide(kind="overview", topic="studio")`.
- Show or offer choices with `show_results` (after making options, when asked "show me / which is better", at the end of a production). Every call adds a card, so never call it to check progress.
- The generation card refreshes itself only when the client passes the card's tool calls on; otherwise it stops after a few tries and says so (Claude desktop Code tab, measured 2026-12-07). So once a job the user should see has finished, call `show_results(job_ids=[...])` once: that card carries the results from the start.
- For a multi-step production call `show_project(title, sections)` once right after submitting the jobs; the storyboard fills in by itself. Call it again only when you add sections (e.g. the final compose).
- Gallery and storyboard cards have "Save all" (one zip). Pinned results show a pin mark.
- A user message containing `(job_id: <id>, index: <n>)` (e.g. `이걸로 할게요: … (job_id: …, index: 0)` or `Let's go with this one: …`) is a pick from the card: continue with that result, or ask what to do next; never regenerate it.

## Rules

- On failure relay `error.code`, `message` and `guidance`, then stop. Never lower quality, switch models or regenerate automatically; the user decides.
- An input error (`MCP-REQ-101`) names the `field` and its `guidance` gives the allowed values and the right tool: fix that value and call again; this is not a regeneration.
- Songs need lyrics: yue2 always (MCP-MUSIC-006), ace-step when instrumental=false (MCP-MUSIC-007). Ask the user for the words (or, if they want, draft lyrics and get their approval first). Never invent lyrics and generate without asking.
- Video: LTX (default) for most clips; `model="h3"` when quality is worth the wait; `model="wan2.2"` only when the other results do not fit the purpose (it takes far longer, see `media_catalog` kinds.video engines, and has no sound). Always name the model; the server never switches.
- Keep `speed` standard unless the user asks for faster results or drafts; say that fast output differs from standard.
- Claude Code plugin: recipe commands `/redplug-media:status`, `:product-video`, `:shorts`, `:music-video`, `:podcast`, `:slideshow`, `:story`, `:image`, `:video`, `:subtitles`, `:cutout`, `:backing`, `:singer`, `:music`, `:voice`, `:design`; hand long productions to the `media-producer` agent.
- An existing result is reused with `list_my_jobs` + `get_result`, never by generating again.
- A check only measures. Never hide its flags: tell the user and ask before remaking a flagged result; never remake it automatically.
- Voice cloning only for the user's own voice or with the speaker's consent (`register_voice(consent=true)`).
- Screen designs: never imitate another company's brand (logo, name, wording, its recognisable screens), even when asked "like X" — make an original design and say so. Never put secrets or personal data in a design: anyone with `preview.url` can open it, and `generate_design` sends its prompt to OpenAI.

## Plugin updates

The plugin tells the server its version. When a newer one is published, the first line of the server's instructions
starts with a notice and `server_status` returns `plugin.update_available: true` with `plugin.update.<your app>`:
`command` (updates it now), `automatic` (how new versions arrive by themselves) and `apply` (what makes the app use it).
- Tell the user in one line, then update it yourself: run `command` in your shell (Claude Code: also turn automatic
  updates on as `automatic` says if they are off; Codex fetches new versions at every start, so `command` saves a
  second restart). No `command` (Gemini CLI, OpenClaw): set it up again as `plugin.setup` describes.
- Always tell the user that the new version is used only after the app restarts (`apply`; Claude Code: or
  `/reload-plugins`). Finish the current task first; the old version keeps working until then.
- `update_available: false` means up to date; `null` means the server cannot tell (say nothing).

## Connection

If the tools are missing or return `MCP-AUTH-*`, the connection key is missing or wrong. The plugins read it from the
environment variable `REDPLUG_MEDIA_KEY` (Claude Code, Codex, OpenClaw and Gemini CLI alike). The user gets a key at
https://www.redplug.co.kr/plugin-service/#key, or you get one yourself with no person involved: check that no key is set
(`echo "${REDPLUG_MEDIA_KEY:+set}"`), download `connection_key.agent_issue.helper.url` from
https://www.redplug.co.kr/downloads/redplug-media/v2/agent-setup.json, check its SHA-256 and run `python3 redplug-media-key.py`
(add `--claude-code` in Claude Code). The key is anonymous (no email, no consent); it is stored without being printed and
checked once against the server. Use `--email … --agree` only when the user asks for a key tied to their email, after they
agree to `connection_key.privacy_notice`. Then restart the app so it reads the variable (a new Claude Code session from a new terminal, the Codex app, the OpenClaw Gateway, Gemini CLI). Never print or paste the key.
On a first connection, introduce the service with `media_guide(kind="overview", topic="welcome")`. Clients that sign in with an account instead
(Claude Desktop custom connectors): Claude `/mcp` → Authenticate.
Setup for any client: https://www.redplug.co.kr/plugin-service/
