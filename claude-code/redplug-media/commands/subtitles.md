---
description: Subtitles for a finished video, narration or song (SRT, VTT, burned-in MP4)
argument-hint: "<job id, which result, or a file path; optional style: standard, box, shorts>"
---

Add subtitles: $ARGUMENTS
Read `media_guide(kind="subtitle")`. Find the result (`list_my_jobs` or the job id given; prefer the final `compose_video` job; a video or recording on the computer: `upload_file`, then send it with the returned curl command), then `make_subtitles` (the source's own script is used automatically, a music video's song lyrics included; pass `script` only when the user gives the exact words; an uploaded song: `content="song"` and its `language`), `wait_for_jobs`, `get_result` for the MP4, SRT and VTT. For a song, if the meta says `text_source="transcript"`, tell the user the lyric subtitles are not reliable.

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; wait with `wait_for_jobs(timeout_seconds=50)`, called again until `done`. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch.
