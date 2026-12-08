# HappyWan 45-Second Video Specification Notes

Independent reference notes documenting Alibaba's December 2026 `happywan` and `happywan-prime` video models—covering single-pass 2–45 second generation, 30+ language native audio synthesis, and browser workflow constraints.

## Core Capabilities

- **Single-pass length:** 2–45 seconds at 24 fps
- **Resolutions:** 480p, 720p, and 1080p (no native 4K; `21:9` outputs `2206x946`)
- **Aspect ratios:** `21:9`, `16:9`, `9:16`, `4:3`, `3:4`, and `1:1`
- **Multimodal references:** Up to 70 files per request (50 images, 10 videos, 10 audio tracks)
- **Execution verification:** Direct browser access via [happywan.best](https://happywan.best/) attaches an official `model_id` and `task_id` receipt to every completed MP4.

For the full December 2026 release timeline and Black Falcon arena Elo scores, see [what HappyWan is and how Black Falcon performed](https://happywan.best/what-is-happywan).
