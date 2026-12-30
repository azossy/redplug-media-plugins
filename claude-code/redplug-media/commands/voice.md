---
description: Narration (text to speech) and voices: a preset voice, a new voice made from a description, or a saved voice from a consented recording
argument-hint: "<the script; the voice wanted (gender, age, tone) or a recording to use>"
---

Narration and voices: $ARGUMENTS
Read `media_guide(kind="speech")`. `list_voices` shows the preset voices with their `gender` (Korean has one preset).
A new voice: describe it in English in `voice_description` (Korean descriptions missed the asked gender; `media_guide(kind="speech", topic="design-clone")`), make a short sample with `generate_speech`, let the user hear it, then `register_voice(name, from_job_id=<sample>, consent=true)` and pass `voice=<name>` for every paragraph so the voice stays the same.
The user's own recording (or one they have the speaker's consent for): `upload_file`, send it with the returned curl command, then `register_voice(name, from_job_id=<upload>, transcript, consent=true)`.
Check with `plan_generation(kind="speech", …)`, then `generate_speech` (new request_id), `wait_for_jobs`, `get_result`, download and verify sha256; the automatic `check` compares what was heard with the script. Music under the narration: `mix_audio`.

Rules: pass `locale` (the user's language) to every tool; a new `request_id` per job; submit jobs on different GPUs together; wait with `wait_for_jobs(timeout_seconds=50)`; pass results to the next tool by job_id. On failure relay the error code, message and guidance and stop: no automatic retries, no lower quality, no model switch. For long productions you may hand the work to the media-producer agent.
