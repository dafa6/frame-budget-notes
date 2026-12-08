# 480p-First Storyboarding & Per-Second Credit Math

Testing camera blocking at 1080p wastes creative budget. On the [happywan ai video generator](https://happywan.best/), credit metering follows a deterministic **1 : 2 : 4** scale:

| Resolution | Credits / sec | 15s Draft | 45s Full Scene |
|---|---:|---:|---:|
| 480p | 8 | 120 credits | 360 credits |
| 720p | 16 | 240 credits | 720 credits |
| 1080p | 32 | 480 credits | 1,440 credits |

Standard (`happywan`) and fast-lane (`happywan-prime` at 1.5x credits) share the exact same visual and audio synthesis engine, and failed upstream runs refund 100% of credits automatically.
