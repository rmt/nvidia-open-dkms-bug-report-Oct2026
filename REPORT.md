# Report: NVIDIA DisplayPort doesn't come back after suspend

On the affected machine, Linux can wake from suspend but leave the DisplayPort output stuck. Turning the monitor back on doesn't restore the picture, and a reboot was needed in the detailed failure. SSH worked during some earlier failures, so a black screen doesn't necessarily mean the whole machine is dead.

## How to reproduce it

1. Start with the DisplayPort monitor powered on and working.
2. Suspend the PC, then turn the monitor off while the PC is asleep.
3. Wake the PC with the monitor still off.
4. Turn the monitor back on. The picture should return without a reboot. Without the patch, it can stay black.

The key condition is that the driver sees the external DisplayPort monitor as disconnected during resume. This is not the same as idle blanking (DPMS). Some monitors still report a connection when asleep or powered off; this fix doesn't cover a monitor that reports itself present but fails link training.

The test machine runs Arch Linux with a GeForce RTX 2070 and an LG UltraGear monitor connected by DisplayPort. The detailed October tests used NVIDIA open kernel modules **615.71.09**, kernel **7.2.9-arch1-1**, and `deep` sleep. NVIDIA DRM modesetting and fbdev were enabled. The desktop was Mango/Wayland, but a local service switched to TTY2 before suspend, and the failing restore was in the framebuffer console path. See [the captured configuration](environment.txt) for more details.

## What the logs show

In the [October failure](logs/failure-diagnostics.log), the connection query succeeds and reports no DisplayPort monitor (`detected_plugged=0`, `previous_plugged=1`). The driver initializes with no active display heads, but the console restore then tries to activate the old output anyway. The display engine doesn't signal completion. After three seconds the existing driver fallback treats the update as complete, and subsequent DisplayPort commands to the GPU System Processor (GSP) time out. The log shows `Xid 119`, then `Xid 154`, and a later display cleanup also gets stuck. An earlier resume with the monitor connected in the [same boot](logs/failure-kernel.log) completed normally.

That points to restoring a stale display configuration as the trigger on this machine. It doesn't tell us why the firmware or display engine stalled internally. The patch avoids the trigger; it doesn't reset a stuck GPU or change the timeout behavior.

The [December capture](updates/2026-12-05/ANALYSIS.md) showed similar GSP timeouts and hung display work on kernel **7.3.6-arch1-2** with `s2idle`. The loaded driver was **620.73.04**, even though **620.85.02** packages were already installed. That capture lacks the October connection tracing, so it doesn't prove the same internal sequence or show a failure of 620.85.02. The later patched/unpatched hardware comparison is a separate test.

## What each patch does

### October series: 615.71.09

- [0001: Resume diagnostics](patches/0001-resume-diagnostics.patch) logs device resume, framebuffer-console restore, early DisplayPort packet calls, and slow waits for the display engine to signal completion. It marks when the existing timeout fallback kicks in, so a wait returning isn't mistaken for a successful hardware update. It helps locate the stall but doesn't fix it.
- [0002: DisplayPort resume diagnostics](patches/0002-dp-resume-diagnostics.patch) adds logs for connection detection, hotplug events, link setup, and display updates. It shows the important mismatch: the driver detects that the monitor is gone, then tries to restore its old display mode. It adds tracing, not a behavior change.
- [0003: DisplayPort resume fix](patches/0003-dp-resume-fix.patch) stops the stale activation, schedules a connector recheck, and cleans up if a disconnect happens midway through a modeset. The details are below.
- [Complete debug-and-fix patch](patches/complete-debug-and-fix.patch) is the same three changes in one file, not an extra patch. Apply it **or** apply 0001–0003 in order. See [build and rollback instructions](PATCHES.md).

### December standalone patch: 620.85.02

[The 620.85.02 patch](updates/2026-12-05/patch-620.85.02/dp-resume-620.85.02.patch) ports the functional changes to [NVIDIA's official 620.85.02 source](https://github.com/NVIDIA/open-gpu-kernel-modules/tree/620.85.02). It keeps the newer driver's unplugged-detach handling and drops the verbose October tracing, keeping a few short messages to confirm the fix is active. It doesn't need any October patches. See [build and rollback instructions](updates/2026-12-05/patch-620.85.02/README.txt).

### How the functional changes help

1. **Don't enable an output that isn't there.** Before validating or programming a mode (`SET_MODE`), the driver rejects activation of an absent external DisplayPort monitor. This runs for test-only requests as well as real commits, so a monitor that's already absent can be rejected before Linux swaps its display state. Disabling an output still works. Internal panels and explicitly forced single-stream connections are exempt; multi-stream (MST) outputs need both the upstream link and the downstream display to be present.
2. **Check the connectors after resume.** The driver marks connectors for rechecking and schedules a reprobe after two seconds, also on desktop GPUs. That lets Linux refresh its connector state instead of relying on the pre-suspend layout. When the monitor powers on later, normal hotplug handling can restore it. The delay isn't a guarantee that every display is ready.
3. **Handle a disconnect between the check and the commit.** If the driver rejects a modeset after Linux has already swapped its software state, there won't be a hardware flip to finish it. The patch cleans up only the rejected commit, completes its events in order behind earlier flips, and releases only the vertical-blank references it acquired. It keeps the old scanout buffers alive and forces a full modeset on recovery so the next update doesn't assume hardware matches the software state.
4. **Give back unused fence slots.** A rejected commit may already have reserved a hardware semaphore slot to wait for a rendering fence. The patch cancels the reservation safely even if the fence has already signaled, and prevents a late callback from writing into a slot that another commit has reused.

## What was tested

| Driver | Hardware result |
|---|---|
| **620.85.02** | The latest patch worked when suspending with the monitor on and resuming with it powered off. Without the patch, the same sequence reproduced the no-display problem. This is the latest result reported by the tester, after the port and build notes were written. |
| **615.71.09** | Two patched monitor-off resumes completed. The logs show the guard rejecting the old activation and the monitor coming back after power-on, roughly 30 and 23 seconds after resume. Neither cycle logged the earlier GSP timeouts or Xid errors. See [patched diagnostics](logs/patched-diagnostics.log) and [timeline](logs/patched-timeline.log). |

Both versions built successfully for their target kernels. The [test notes](TESTS.md) and [December build and test results](updates/2026-12-05/ANALYSIS.md#updated-patch-and-validation) cover the presence check, flip/event ordering, and semaphore cancellation. The October hardware logs show early rejection, not the later disconnect race. The post-rejection cleanup was tested with host-side regression tests; the monitor-off hardware result does not prove that the race handling works on real hardware.

These are experimental patches, not an upstream fix. The exact regression boundary and behavior on the same-version proprietary driver are unknown. Other GPUs, multi-monitor setups, and monitors that still report a connection while powered off need separate testing. The recovery path can hold old scanout resources until a later blocking commit completes a hardware flip without timing out, or until device teardown. Repeated failures or recovery without such a flip can keep those resources around longer than intended.

See [related NVIDIA issues](RELATED.md) for similar symptoms that may have different causes. For upstream review, the main questions are where resume should validate connector presence, why the display engine stalls when the old output is restored, and how the driver should recover when a commit is rejected after the software state has changed.
