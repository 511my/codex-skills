# Codex Skills

个人 Codex Skill 集合，用于沉淀可复用的工作流程。

## audio-to-meeting-minutes

将中文会议录音（包括 iPhone `.m4a`）整理为一份可流转的简体中文会议纪要。

它适合以下场景：

- “把这段录音整理成会议纪要”
- “提取会议结论、待办和责任方”
- “重点分析录音中的 OTA、架构、交付或职责边界”

默认只交付最终会议纪要，不保存或交付全文逐字稿；转写和 WAV 仅作为本地临时处理文件。纪要包含会议结论、重点讨论、行动项，以及需要时的专项技术分析与上线准入建议。

Skill 文件：[skills/audio-to-meeting-minutes](skills/audio-to-meeting-minutes/)

在 Codex 中可这样使用：

```text
使用 $audio-to-meeting-minutes，把这段中文录音整理成会议纪要。
```
