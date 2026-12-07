---
description: Check the Redplug Media server, the connection and what it can make right now
---

Call `server_status` and `media_catalog` (locale = the user's language). Report: ready or not (with the error code, message and guidance if not), available kinds and engines, queue, whether the server can write screen designs now (`design_writer`: if `available` is false, its error), and typical run times. If the tools are missing or return MCP-AUTH-*, explain how to set the connection key (see the redplug-media skill, Connection).

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
