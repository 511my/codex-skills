---
name: audio-to-meeting-minutes
description: Convert local Chinese meeting recordings from iPhone, Android, HarmonyOS, recording pens, and chat applications into a decision-ready Simplified-Chinese meeting-minutes document with action items and focused technical analysis when requested. Use when a user asks to turn any common audio recording or voice-note export into meeting minutes, summarize a Chinese meeting, or analyze a topic such as OTA, architecture, delivery, or responsibility boundaries from a recording.
---

# Audio to Meeting Minutes

## Deliverables

Create an output folder beside the requested destination or use `转写结果/` in the current workspace. Preserve the source audio. Produce only:

1. `<name>_会议纪要.md` — decisions, discussion, action items, acceptance conditions, and requested focused analysis.

Use the source basename for `<name>`. Never overwrite the source recording.

## Workflow

1. Inspect format, codecs, streams, and duration with `ffprobe` first; use `afinfo` only as an optional macOS supplement. Report the detected format and duration before extended processing.
2. Accept common audio containers and codecs emitted by iPhone, Android, HarmonyOS, recording pens, and chat applications, including `.m4a`, `.aac`, `.mp3`, `.wav`, `.amr`, `.3gp`, `.ogg`, `.opus`, `.flac`, `.wma`, and audio tracks extracted from common video containers. Do not rely on the filename extension alone.
3. Use FFmpeg to decode every accepted source into a 16 kHz mono WAV working copy before transcription. This normalizes device-specific containers and avoids assuming that the transcription engine can read the original file directly. Leave the original untouched.
4. Transcribe with Chinese language selection where supported. Hold the raw machine transcript only as a temporary working artifact; do not save or deliver it unless the user explicitly requests it.
5. Convert Traditional Chinese output to Simplified Chinese with OpenCC (`t2s.json`) when available. Do not silently rewrite uncertain proper nouns, product names, numbers, or technical terms.
6. Read the entire transcript in manageable sections before drafting a summary. Treat obvious ASR noise as uncertain, not as a fact.
7. Write the meeting minutes in Simplified Chinese. State that it was machine-transcribed and flag ambiguous names, dates, versions, and technical labels.
8. Delete temporary transcript and WAV artifacts after the meeting-minutes file has been verified, unless the user asks to retain them. Verify the requested output exists and is non-empty. Return its clickable local-file link and a concise quality caveat.

If FFmpeg cannot decode a file, report the exact probe/decode error and request a lossless export or a conversion to WAV/M4A/MP3. Do not claim support for proprietary encrypted, DRM-protected, corrupted, or zero-length recordings.

## Meeting-Minutes Structure

Use this structure unless the user requests another format:

```markdown
# <meeting title>会议纪要

> 说明：依据自动转写整理；专有名词、数字和人名请结合参会人员确认。

## 一、会议结论
## 二、重点讨论
## 三、会后行动项
| 事项 | 责任方 | 交付物/验收点 | 时间要求 |
## 四、下次评审准入条件（如适用）
```

Separate confirmed conclusions from proposed ideas, unresolved questions, and commitments. Do not invent owners or dates: use “供应方 / 项目方 / 双方 / 待确认” only when the speaker identity is clear enough.

## Focused Technical Analysis

For a request such as “着重分析 OTA 升级怎么做”, produce an evidence-based explanation with these sections:

1. **Observed architecture** — a small text flow showing components and data/artifact direction.
2. **Confirmed responsibilities** — distinguish who owns source code/model, who builds the pipeline, where it runs, and who triggers releases.
3. **Current readiness** — distinguish implemented, awaiting interfaces/docs, planned, and unverified.
4. **Gaps and risks** — mention only gaps not evidenced in the recording; do not claim a control exists because it was discussed.
5. **Release acceptance checklist** — include version compatibility, signing/integrity, device authentication, staged rollout, device-side status, retry, rollback, test evidence, and release notice when applicable.

For example, distinguish these statements precisely:

- “They build the CI/packaging program” is different from “they own the business/model code.”
- “The program runs on the project’s private server” is different from “the supplier hosts the OTA service.”
- “A single-device trial was discussed” is not proof that gray release or rollback already exists.

If ASR makes the architecture ambiguous, label the interpretation as an inference and ask for the original technical document or confirmation before treating it as a final commitment.

## Privacy and Quality

Prefer local transcription for recordings containing meeting, customer, device, or operational information. Do not upload audio to external services unless the user explicitly authorizes it. Treat intermediate WAV and transcript files as temporary working files; retain them only when the user asks.
