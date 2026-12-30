---
description: One continuous scene longer than 15 s (each clip continues from the last frame)
argument-hint: "<how the scene unfolds, number of clips>"
---

Make one long continuous scene: $ARGUMENTS
Follow `media_guide(kind="workflow", topic="long-video")`: pass each previous video job as reference_job_id (reference_frame="last"), then join with `compose_video` (transition="cut"). When the same person must stay identical across separate scenes (not a continuation), `model="h3"` with the person image as `reference_images` keeps them; it takes over 12 minutes per scene.

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs(timeout_seconds=50)`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
