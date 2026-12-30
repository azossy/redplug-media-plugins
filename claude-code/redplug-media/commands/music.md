---
description: Make music or a song sung from lyrics (background music, instrumentals, several versions)
argument-hint: "<style, mood, length; the lyrics or what the song is about>"
---

Make music: $ARGUMENTS
Read `media_guide(kind="music")`. Engines: `ace-step` (default: fast, instrumentals and songs, up to 4 variations in one job) and `engine="yue2"` (48 kHz stereo songs with an editable score). A song needs lyrics with section tags (`[Verse]`, `[Chorus]` …), with ace-step also `instrumental=false`: use the user's lyrics, or draft them and get the user's approval before submitting. Background music is ace-step with `instrumental=true`. yue2 refuses `instrumental`, `bpm`, `keyscale`, `count`, `duration_seconds` and `timesignature`: leave them out and put the tempo in `style`. Check with `plan_generation(kind="music", …)` (for yue2 its `song_length` estimates the length from the lyrics), then `generate_music` (new request_id), `wait_for_jobs`, `get_result` (several outputs: choose by index), download and verify sha256, and read the result's automatic `check`.
Next steps when the user wants them: `make_backing` (backing track, another key), `save_singer` and `change_singer` (the same singer on other songs: `/redplug-media:singer`), `make_subtitles` (lyrics subtitles), `mix_audio` or `compose_video` (under narration or video).

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs(timeout_seconds=50)`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
