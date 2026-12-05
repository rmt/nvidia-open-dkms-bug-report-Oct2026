# NVIDIA DisplayPort stays black after suspend

Does your DisplayPort monitor stay black after waking Linux, even after you turn the monitor back on? This repo investigates one version of that problem on Arch Linux with an RTX 2070, an LG UltraGear monitor, and NVIDIA’s open kernel modules (`nvidia-open-dkms`).

The sequence that triggers it here is simple: **suspend with the monitor on, turn it off while the PC is asleep, then wake the PC while the monitor is still off.** Normally you can turn the monitor on later and get your desktop back. With the bug, the display doesn't come back and a reboot may be needed. The kernel log may show NVIDIA `Xid 119` (a GSP firmware timeout), followed by `Xid 154`. This is about monitor power during system resume, not just a screen that won't wake from idle blanking.

**Workaround to try before patching:** If your monitor has a **Deep Sleep** setting, try turning it off in the monitor’s own menu. This may keep the DisplayPort connection visible when the monitor goes to sleep. It’s not a confirmed fix for resuming with the monitor fully powered off, and it’s separate from Linux’s `deep` sleep setting.

## What worked

The latest patch, for **620.85.02**, worked on the test machine with that exact sequence. Without the patch, the same sequence reproduced the no-display problem. An earlier patch for **615.71.09** also passed two monitor-off resume tests. These are local results, not a guarantee for every black-screen issue.

- **620.85.02:** [Download the standalone patch](updates/2026-12-05/patch-620.85.02/dp-resume-620.85.02.patch) · [Build and rollback instructions](updates/2026-12-05/patch-620.85.02/README.txt)
- **615.71.09:** [Patch series and instructions](PATCHES.md) · [All-in-one patch](patches/complete-debug-and-fix.patch)

Check the **loaded** driver with `grep . /sys/module/nvidia/version`; an installed package update doesn't change what's already loaded. Use the patch for the matching source version. These patches are experimental, so keep a way to boot or reinstall the stock driver.

## What’s in the repo

- [Investigation and patch walkthrough](REPORT.md): what went wrong, what each patch changes, and what was tested.
- [October failure log](logs/failure-diagnostics.log) and [patched log](logs/patched-diagnostics.log): compare the failed resume with two working ones.
- [December investigation](updates/2026-12-05/ANALYSIS.md): another failure capture and the port to 620.85.02.
- [Test notes](TESTS.md) and [related NVIDIA reports](RELATED.md): useful if you're comparing symptoms or reviewing the fix.
