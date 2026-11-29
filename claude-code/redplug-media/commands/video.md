---
description: Make a video clip with Redplug Media
argument-hint: "<scene and one action, optional image job id>"
---

Make a video: $ARGUMENTS
Read `media_guide(kind="video")`, check with `plan_generation`, then `generate_video` (LTX by default; image or earlier video job as reference_job_id when given; `model="h3"` — slower, about 12 min — when the user wants top quality for a person or product, or `reference_images` to keep the same person or product, named `<Picture 1>`, `<Picture 2>` … in the prompt; agree on h3 with the user first), `wait_for_jobs`, `get_result`.

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
