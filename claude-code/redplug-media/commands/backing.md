---
description: Backing track of a song (vocals taken out), optionally in another key, plus the vocals alone
argument-hint: "<song job id, which song, or a file path; optional key change like +3 or -2 semitones; wav/flac/mp3>"
---

Make a backing track: $ARGUMENTS
Read `media_guide(kind="backing")`. Find the song (`list_my_jobs` or the job id given; a file on the computer: `upload_file`, then send it with the returned curl command). If the song is someone else's, remind the user that its rights holders may need to agree; the user decides. Then `plan_generation(kind="backing", request={...})`, `make_backing` (`semitones` only when a key change was asked for; `format` wav by default), `wait_for_jobs`, `get_result` (index 0 backing, 1 vocals).

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; wait with `wait_for_jobs(timeout_seconds=50)`, called again until `done`. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch.
