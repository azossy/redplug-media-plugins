---
description: Make a video clip with Redplug Media
argument-hint: "<scene and one action, optional image job id>"
---

Make a video: $ARGUMENTS
Read `media_guide(kind="video")`, check with `plan_generation`, then `generate_video` (LTX by default; image or earlier video job as reference_job_id when given), `wait_for_jobs`, `get_result`.

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
