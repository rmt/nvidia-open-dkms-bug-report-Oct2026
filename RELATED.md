# Related tickets and posts

Last checked 2026-12-05. These reports help compare symptoms and driver paths, but none independently confirms the exact monitor-off trigger or tests this repo's fix.

## Closest additional reports

| Report | What matches, and what doesn't |
|---|---|
| [NVIDIA issue #1637 — S3 resume stuck in `EvoCheckNotifier`](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1637) | Open. RTX 3060 Ti, 620.73.04, NixOS/Xorg, dual-cable tiled DisplayPort monitor. Black screen, lost display notification, and a stuck core-channel wait during framebuffer-console restore. No Xid or GSP timeout was logged; the report doesn't establish an absent sink. |
| [NVIDIA forum #387776 — S3 resume stalls in the framebuffer-console DP/GSP path](https://forums.developer.nvidia.com/t/387776) | RTX 4080 on Arch with 615.78.08: three DP monitors stay black and the resume task stalls in console restore and GSP polling. An RTX 2070 SUPER user reports similar symptoms. No controlled monitor-power comparison. |
| [NVIDIA issue #1271 — Xid 119 then Xid 154 after S3 resume](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1271) | Open. Same Xid sequence and no signal, but on 610.43.03 with a kernel oops in `nvEvoDisableVblankSemControl`. No monitor-off trigger was documented. |
| [NVIDIA forum #389789 — DP reconnect wedges GSP](https://forums.developer.nvidia.com/t/389789) and [NVIDIA issue #1392 — DP power cycling hangs KWin](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1392) | The forum reports Xid 119/154 on a TITAN RTX and a similar GSP hang on an RTX 4090 via a DP KVM. #1392 reports an RTX 4070 hanging in a GSP wait after monitor power cycling. These are reconnect/power-cycle cases, not the same system-resume test. |

## Updates on previously listed reports

- **PR #1359** closed without merging. NVIDIA's [615.78.08 release commit](https://github.com/NVIDIA/open-gpu-kernel-modules/commit/ca2d03e6fafd4d4b56b383497d931c25b283bfcf) includes a similar unplugged-detach change, and [one user confirmed](https://github.com/NVIDIA/open-gpu-kernel-modules/pull/1359#issuecomment-6080680522) their monitor power-cycle problem went away on that release. This is separate from rejecting stale activation during console resume.
- **Issue #1371** is still open. A [December 5 follow-up](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1371#issuecomment-7438671745) reports S3 hangs on 620.73.04 and 620.85.02 even with a separate patch that defers fbdev restore by three seconds. On 620.85.02 the hotplug probe spent minutes in GSP mode validation while holding DRM locks, without an Xid. Deferring console restore did not prevent that stall. This repo's absent-sink guard is a different change and was not tested there.
- **Issue #1361** is still open. A [December 4 report](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1361#issuecomment-7400673675) shows per-head flip timeouts on both suspend entry and exit on 620.85.02. The displays eventually returned; this isn't the persistent no-display failure.
- The two previously listed NVIDIA forum threads had no new posts since the October check.

## Original comparisons

| Link | Relevance | Difference from this capture |
|---|---|---|
| [NVIDIA open modules PR #1359 — Allow DisplayPort detach bookkeeping when the sink is unplugged](https://github.com/NVIDIA/open-gpu-kernel-modules/pull/1359) | A 615.71.09 DP power-cycle regression; discusses stale DPLib head/group bookkeeping when unplugged detach is skipped and proposes allowing detach-only cleanup. | Focuses on later DSC/flush recovery, rather than console activation of an absent sink during system resume. This PR has not been applied or tested here. |
| [NVIDIA open modules issue #1371 — 615.71.09 DPMS wake deadlock](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1371) | Same driver; DP wake blocks the display stack, with KWin holding the NVKMS PM lock while waiting in an RM API DP link query. | No system suspend and no Xid/GSP timeout in the reported capture. Our failure has Xid 119/154 after a core notifier stall. |
| [NVIDIA forum — DPMS-off deadlock, 615.71.09 open, RTX 3080 Laptop](https://forums.developer.nvidia.com/t/nvidia-modeset-deadlock-when-external-dp-displays-wake-from-dpms-off-615-71-09-open-rtx-3080-laptop-kwin-wayland/384923) | DP link-training/GSP path, black screens, hung display threads; one monitor powered off. | Awake-system DPMS case with two external monitors; the off monitor still appeared connected. Our resume query successfully reports an absent sink. |
| [NVIDIA open modules issue #1361 — 615.71.09 blocking atomic flip-timeout regression](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1361) | Same driver; three-second per-head waits on compositor exit/suspend and discussion of changed blocking-commit accounting. Useful context for event cleanup review. | Deterministic teardown delay, not the captured GSP RPC/display-restoration failure; not demonstrated as its cause. |
| [NVIDIA forum — 615.71.09 DP link does not recover after DPMS sleep](https://forums.developer.nvidia.com/t/615-71-09-regression-displayport-link-never-re-established-after-monitor-dpms-sleep-connector-marked-zombie-flush-mode-fails-no-signal-until-phy/383236) | Reports HPD churn, stale connector state and failed DP flush/recovery; also discusses PR #1359. | Initial report concerns a Blackwell/DSC DPMS case, not suspend; no Xid in that capture. The long thread includes multiple setups, so it should not be treated as one uniform failure. |

The links may help maintainers cross-reference display-state handling, but this report does not assert an internal NVIDIA bug number or mark any of these as the same root cause. No related patch was incorporated into the attached implementation.
