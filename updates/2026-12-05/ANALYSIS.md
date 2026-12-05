# December 5 update: recurrence and port to NVIDIA 620.85.02

The upgraded system again experienced a resume/display failure. Evidence was saved before reboot in [failure-620.73.04/](failure-620.73.04/README.txt). The loaded kernel module was **620.73.04**, while installed `nvidia-open-dkms` and `nvidia-utils` packages were **620.85.02-1**. Following reboot, sysfs confirmed **620.85.02** loaded on **7.3.6-arch1-2**.

The captured failure therefore does not demonstrate a failure of 620.85.02. Its source still lacks our explicit early absent-sink activation guard and rejected-commit cleanup, motivating an updated experimental patch. The tester later confirmed that the patch worked when suspending with the monitor on and resuming with it powered off. Without the patch, the same sequence reproduced the no-display problem. See the [hardware results](../../REPORT.md#what-was-tested). A version string alone cannot distinguish patched from stock modules.

## Captured failure

Boot ID: `7a657099-4be5-42e9-8de9-fef7305e230a`. Loaded driver 620.73.04; kernel 7.3.6-arch1-2; systemd 262.2-1; Mango 0.19.9-1. This capture uses **s2idle**, whereas October's detailed tests used **deep** suspend. Both the driver and sleep mode differ, so this is not a controlled comparison.

| Monotonic time | Evidence |
|---|---|
| 205040.458–205053.433 s | An earlier suspend entry/exit completes. |
| 280218.958 s | A later suspend starts in s2idle. |
| 280296.590 s | Driver reports lost display notification and continues. |
| 280341.595 s | Xid 119: 45-second GSP RPC timeout, control `0x730289`, sequence 325169. |
| 280388.597 s | Xid 119: another 45-second timeout, control `0x730288`, sequence 325170. |
| 280433.717 s | Xid 119: another 45-second timeout, control `0x730275`, sequence 325171. |
| 280435.613 s | Xid 154 changes GPU recovery action to PF FLR. |
| Through 280904.816 s | Repeated hung-task reports; kernel eventually suppresses additional reports. |

The timeout stack passes through GSP control, display audio/modeset configuration, DRM atomic commit, framebuffer-console redraw and `nv_drm_suspend_resume`. Later `systemd-sleep` blocks in `drm_fb_helper_setcmap`. The kernel identifies a hotplug worker as the likely mutex owner; its sampled stack includes `nvEvoWaitForCoreNotifier`, DP detach/modeset, and fbdev hotplug restoration.

This resembles October's display-core/GSP failure sequence. However, the December capture lacks our connection-state instrumentation and does **not** independently establish that an absent DP sink was activated. The precise trigger and firmware root cause remain unproven for this occurrence.

Files: [full kernel journal](failure-620.73.04/kernel-journal.log), [sanitized system journal](failure-620.73.04/journal-current-boot.log), [error timeline](failure-620.73.04/failure-timeline.txt), [capture limitations](failure-620.73.04/README.txt).

Direct dmesg access was denied and a bounded privileged attempt did not finish. The kernel journal contains the failure, GSP RPC/crash details and host hung-task stacks. `tasks.txt` only covers the tool's restricted process namespace. Reading NVIDIA's live procfs version interface also hung; the loaded version was independently read from sysfs and confirmed by the kernel startup log. Empty dmesg/procfs output files are retained as failed capture attempts, not evidence that no errors occurred.

## Source comparison with 620.85.02

Source: [NVIDIA's official repository](https://github.com/NVIDIA/open-gpu-kernel-modules/tree/620.85.02), release tag `620.85.02`, commit `f6913565e860631c94879f463d0f3e0a7e7da9e2`. Local checkout: `/home/user/tmp/nvidia-open-620.85.02`, branch `fix/dp-absent-resume`. The relevant upstream source matched the installed package source; upstream also carries a kernel-open DKMS configuration file not present there.

| Area | Finding in pristine 620.85.02 |
|---|---|
| Proposed-mode validation | No equivalent of our explicit `ValidateProposedDpActivation` check before hardware validation/programming. |
| Resume | Cached fbdev restore still runs before reprobe. Explicit delayed resume reprobe is restricted to certain SoC products. |
| Failed DRM submission after state swap | Still jumps to the end of commit on failure, without the transaction cleanup implemented in our experiment. |
| Input-fence reservations | No equivalent transaction cancellation. Cancellation asserts NOT_READY, rather than allowing a signaled READY reservation. |
| DRM modeset delta from the saved October baseline | A small already-signaled-fence optimization in a platform-specific path; our recovery changes are absent. |
| DPLib pre-modeset | The previous unplugged early return became an assertion, allowing per-head detach processing to proceed. |
| DPLib attach failure | `notifyAttachBegin()` still rejects an absent external sink, but `dpPreModeset()` ignores its boolean return and advances per-head bookkeeping. This is a review target, not proof of the captured failure's cause. |

These observations come from local release-source inspection. The older related-ticket links in [RELATED.md](../../RELATED.md) retain their October lookup dates; their current status has not been reverified for this update. No claim is made that an external PR was merged based solely on similar local code changes.

## Updated patch and validation

Use [dp-resume-620.85.02.patch](patch-620.85.02/dp-resume-620.85.02.patch), a standalone diff against the official release. See [build, application and rollback instructions](patch-620.85.02/README.txt).

The port restores absent-sink validation for both test-only and committed SET_MODE, delayed reprobe on all modeset devices, ordered rejected-event cleanup, old scanout retention and subsequent full modeset, and synchronized cancellation of input-fence semaphore reservations. It preserves the newer upstream unplugged-detach handling and signaled-fence optimization.

It retains concise `DP activation refused`, `RESUME-FIX` and `DP-RESUME` messages. The extensive October `RESUME-DIAG` and `RESUME-DIAG2` instrumentation is not carried forward. The new patch does not change module parameters, systemd configuration, sleep mode or the existing notifier timeout/fallback policy.

Verification completed:

- All five modules build successfully for 7.3.6-arch1-2; vermagic matches, NVIDIA module reports 620.85.02. [Build log](patch-620.85.02/build.log).
- Actual compiled DP presence-helper test passes. [Results](patch-620.85.02/activation-tests.log).
- Seven extracted flip/event scenarios pass in both DRM reference API variants under ASan/UBSan. [Results](patch-620.85.02/flip-tests.log).
- Extracted semaphore callback/cancellation scenarios pass. [Results](patch-620.85.02/semaphore-tests.log).
- `git diff --check`, reverse application on the modified checkout, and forward application check on the then-pristine installed source pass.

The checkout contains nine changed source files, with 449 insertions and 34 deletions. The bundled tests operate on the source selected with `NVIDIA_SOURCE`; no local build directory is required to run the extracted flip/semaphore tests. The presence test requires the corresponding built object.

## Scope and next validation

This is a port of the earlier experimental fix, not the finished upstream redesign discussed after October testing. It still uses a two-second reprobe delay and conservative failed-state retention until a later blocking hardware-flip completion without timeout or teardown. Nonblocking-only/no-flip recovery can retain resources longer, and repeated failures can retain multiple states. A monitor that remains logically connected while AUX/link training fails is outside the presence guard's guarantee.

The October two-cycle log applies only to 615.71.09. The December port has a separate reported hardware pass for the monitor-off resume sequence. Useful follow-up checks include monitor-on resume, repeated monitor-off resume, monitor power-on minutes later, power changes near resume completion, and separate s2idle/deep runs. Keep other settings fixed and capture full journals. Check the `RESUME-FIX` runtime marker to confirm the patched path executed; the version number alone is insufficient.

For upstream discussion, separate topology-aware restoration/presence validation from generic rejected-commit event/resource handling. Prefer an explicit resume-readiness boundary over relying on a delay, and a bounded recovery/lifetime policy over indefinite resource retention. Those are design recommendations; they are not implemented by this port.

The original October files remain intact for comparison. This update adds local artifacts only and does not submit a report publicly. The sanitized December system journal can contain more personal data than the kernel-only excerpts; review attachments before publishing.
