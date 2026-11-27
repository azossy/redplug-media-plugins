---
description: Vertical short (9:16) with narration and music
argument-hint: "<topic, number of scenes>"
---

Make a vertical short: $ARGUMENTS
Follow `media_guide(kind="workflow", topic="shorts")` and finish with `compose_video`.

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
