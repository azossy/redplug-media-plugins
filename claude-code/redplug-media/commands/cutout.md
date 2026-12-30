---
description: Remove the background of an image (transparent PNG or a plain colour)
argument-hint: "<image job id, which image, or a file path; optional background colour like #FFFFFF, crop>"
---

Remove the background: $ARGUMENTS
Read `media_guide(kind="cutout")`. Find the image (`list_my_jobs` or the job id given; a file on the computer: `upload_file`, then send it with the returned curl command), then `remove_background` (background "transparent" by default or the colour asked for; `crop=true` to trim the margin), `wait_for_jobs`, `get_result` (index 0 cutout, 1 mask).

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; wait with `wait_for_jobs(timeout_seconds=50)`, called again until `done`. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch.
