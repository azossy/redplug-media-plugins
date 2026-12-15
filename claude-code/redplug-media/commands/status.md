---
description: Check the Redplug Media server, the connection and what it can make right now
---

Call `server_status` and `media_catalog` (locale = the user's language). Report: ready or not (with the error code, message and guidance if not), available kinds and engines, queue, whether the server can write screen designs now (`design_writer`: if `available` is false, its error), and typical run times. If the tools are missing or return MCP-AUTH-*, explain how to set the connection key (see the redplug-media skill, Connection).

Rules: pass `locale` (the user's language) to every tool; this check makes no jobs. On failure relay the error code, message and guidance and stop.
