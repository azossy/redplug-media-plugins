---
description: Vertical short (9:16) with narration and music
argument-hint: "<topic, number of scenes>"
---

Make a vertical short: $ARGUMENTS
Follow `media_guide(kind="workflow", topic="shorts")`: finish with `compose_video`, then add subtitles with `make_subtitles` on that compose job unless the user does not want them.

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs(timeout_seconds=50)`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
