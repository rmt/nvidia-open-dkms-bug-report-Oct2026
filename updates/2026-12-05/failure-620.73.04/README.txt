Live NVIDIA failure capture — 2026-12-05, before reboot

Boot ID: 7a657099-4be5-42e9-8de9-fef7305e230a
Kernel: 7.3.6-arch1-2
Loaded NVIDIA module (sysfs): 620.73.04
Installed nvidia-open-dkms and nvidia-utils packages: 620.85.02-1
The current failure occurred with the older loaded module. Installed package
version is not evidence that the newer module was running.

Evidence
  journal-current-boot.log: current-boot system journal, monotonic times,
    with dnsmasq entries removed
  kernel-journal.log: full current-boot kernel journal, including GSP crash
    details/RPC history, Xids and hung-task stacks
  latest-kernel-errors.log: tail of kernel journal
  error-index.txt and failure-timeline.txt: navigation excerpts
  tasks.txt: process/thread states and wait channels
  loaded-modules.txt, loaded-nvidia-version.txt, packages.txt, uname.txt
  suspend-services.log, suspend-unit-state.txt, sleep-mode.txt, config/

Initial findings
  GSP RPC timeouts and Xid 119/154 occur in the resume framebuffer-console
  modeset path. Later systemd-sleep waits in drm_fb_helper_setcmap; the kernel
  identifies a hotplug worker as the likely mutex owner. Its reported stack
  includes nvEvoWaitForCoreNotifier, DP detach/modeset, and fbdev hotplug restore.
  This resembles the previous failure family, but current diagnostics do not
  prove the same absent-sink trigger. Analyze the first failure before porting
  any earlier patch.

Capture limitations
  tasks.txt is restricted to the capture tool's process namespace, not a full
  host task inventory. The host hung-task stacks are in kernel-journal.log.
  This boot used s2idle, whereas the October before/after tests used deep sleep.
  Unprivileged dmesg was denied. A bounded privileged attempt did not finish;
  dmesg*.log files are empty and must not be treated as successful captures.
  The full kernel journal is saved and contains the failure and stacks.
  Reading /proc/driver/nvidia/version hung; nvidia-version.txt may be empty.
  That sequential capture stopped there, so nvidia-params.txt may be absent.
  Loaded module version was obtained independently from sysfs.
  sudo itself did not complete during the privileged capture attempt.
  No GPU reset, module unload, suspend, reboot or patch was performed.

These are sanitized diagnostic logs; no upload or public submission occurred.
All dnsmasq log entries have been removed. Local username and home-directory
references are anonymized as user and /home/user. Checksums cover these edits.
After reboot, compare the loaded sysfs module version with installed packages
before deciding whether the latest driver still reproduces the failure.
