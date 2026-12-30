---
description: Make an image (optionally 4K) with Redplug Media
argument-hint: "<what to show, purpose>"
---

Make an image: $ARGUMENTS
Read `media_guide(kind="image")` and pick the model that fits the purpose (`media_guide(kind="image", topic="models")`: qwen-image default and Korean text, h3-image for large photoreal pictures and edits, ming-image for English-text design drafts), check with `plan_generation`, then `generate_image` (new request_id), `wait_for_jobs`, `get_result`, download and verify sha256. For a 16:9 thumbnail that needs 4K, follow with `export_image`.

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs(timeout_seconds=50)`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
