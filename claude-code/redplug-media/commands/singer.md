---
description: Save the singer of a song made here as a reusable voice, or have a saved singer sing another song
argument-hint: "<save: which song(s) and a name | sing: which song and which saved singer; wav/flac/mp3>"
---

Saved singer: $ARGUMENTS
Read `media_guide(kind="singer")`.
To save a voice: find the song(s) made here with `generate_music` (`list_my_jobs`; uploads cannot be saved), all in the same voice. `plan_generation(kind="singer", request={...})`, then `save_singer(songs=[{job_id, index}], name)`. It trains for about 7 minutes: `wait_for_jobs` until done, then `get_result` (index 0 is a voice sample to play to the user).
To sing a song: `list_singers` (use only `ready` singers). For a new song in the singer's voice, first make it with `generate_music` using the singer's `voice` (engine, style, seed) and the new lyrics (yue2 needs lyrics from the user: ask or draft them for approval). A file on the computer: `upload_file`, then send it with the returned curl command; if the song is someone else's, remind the user that its rights holders may need to agree. Then `plan_generation(kind="cover", request={...})`, `change_singer(job_id, singer)`, `wait_for_jobs`, `get_result` (index 0 the song, 1 the new vocal).

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; wait with `wait_for_jobs(timeout_seconds=50)`, called again until `done`. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch.
