Experimental absent-DisplayPort resume patch for NVIDIA 620.85.02

Repository: https://github.com/NVIDIA/open-gpu-kernel-modules.git
Release tag: 620.85.02
Base commit: f6913565e860631c94879f463d0f3e0a7e7da9e2
Working branch: fix/dp-absent-resume
Checkout: /home/user/tmp/nvidia-open-620.85.02
Build target: 7.3.6-arch1-2

Verification completed
  Full five-module build: exit 0, target 7.3.6-arch1-2.
  Compiled presence-helper host test: PASS.
  Seven flip/event scenarios, two reference API variants, ASan/UBSan: PASS.
  Semaphore callback/cancellation regression scenarios: PASS.
  git diff --check: clean.
  Reverse-apply check on modified checkout: PASS.
  Forward-apply check on installed pristine /usr/src/nvidia-620.85.02: PASS.
  Runtime markers present in compiled nvidia-drm module.
  Hardware test and installation: not performed.

Purpose
  Port the October 615.71.09 experimental fix to the current release. Reject
  absent external DP activation before hardware validation/programming; permit
  detach and explicit forced SST/internal-panel exceptions, with per-sink MST
  checks. Reprobe all modeset devices after resume so late monitor power-on can
  use normal hotplug recovery. Resolve rejected atomic submissions, order flip
  events FIFO, preserve old scanout state, and cancel input-fence reservations
  safely against late callbacks.

Adaptation
  Preserve 620.85.02's dpPreModeset unplugged-detach handling unchanged.
  Preserve its platform-specific already-signaled input-fence optimization.
  Rebase DP helper insertion and resume restoration onto pristine upstream
  source, rather than importing the old diagnostic build wholesale.
  Retain concise DP activation refused / RESUME-FIX / DP-RESUME runtime markers.
  Extensive RESUME-DIAG/RESUME-DIAG2 instrumentation is not included.

Scope and limitations
  This is an updated experimental patch, not a claim of upstream acceptance.
  It carries forward the reviewed October recovery design; it does not finish
  the broader upstream architecture redesign discussed in the conversation.
  Retained failed atomic states are released after a blocking hardware-flip
  completion without timeout or device teardown. Nonblocking-only/no-flip
  recovery may retain resources; repeated failures can retain multiple states.
  The two-second delayed reprobe is a settling interval, not a PM barrier.
  The existing HPD system_wq is retained for consistent queue ownership; newer
  kernels can warn that this queue is deprecated.
  A logically present monitor with broken AUX/link training is not covered by
  the absent-sink guard. Host tests do not model real IRQ concurrency or GPU
  firmware. Hardware testing of this version remains required.
  No installed source, modules, initramfs or power settings were changed.

Evidence motivating the update
  October: two successful powered-off-monitor resumes with the previous patch.
  December failure capture: loaded module 620.73.04, kernel 7.3.6, s2idle,
  Xid 119/154 and fbdev restore/hotplug notifier stalls. That capture does not
  establish that pristine 620.85.02 reproduces the same absent-sink trigger.

Artifacts
  dp-resume-620.85.02.patch: complete functional diff against the base commit.
  tests/: repeatable mocked regressions and actual compiled presence-helper test.
  *-tests.log: results from the updated source.
  build.log: full build output, when compilation completes.

Apply (source only, to an unmodified 620.85.02 checkout)
  git apply --check /absolute/path/dp-resume-620.85.02.patch
  git apply /absolute/path/dp-resume-620.85.02.patch
  make -j8 KERNEL_UNAME=7.3.6-arch1-2 modules

Optional installation on this machine, after reviewing the patch
  First preserve the unmodified /usr/src/nvidia-620.85.02 source directory.
  From that directory, check and apply dp-resume-620.85.02.patch as above.
  Then run:
    sudo dkms build --force -m nvidia -v 620.85.02 -k 7.3.6-arch1-2 &&
    sudo dkms install --force -m nvidia -v 620.85.02 -k 7.3.6-arch1-2 &&
    sudo mkinitcpio -p linux
  Reboot only after the commands succeed. These steps have not been performed
  by preparing this patch. Apply to DKMS source before rebuilding; a patch in
  the separate git checkout alone does not affect a DKMS build.

Host regressions (from this directory)
  NVIDIA_SOURCE=/absolute/path/to/patched/source python3 tests/flip-regression.py
  NVIDIA_SOURCE=/absolute/path/to/patched/source python3 tests/semaphore-regression.py
  NVIDIA_SOURCE=/absolute/path/to/built/source bash tests/activation-regression.sh

Hardware test after a separately arranged installation/reboot
  Verify loaded version and RESUME-FIX runtime marker. Test monitor-on resume,
  monitor-off resume, then monitor power-on several minutes later. Preserve full
  journals. Test s2idle and deep separately and record which was selected.
  Do not equate absence of errors in two cycles with long-term reliability.

Source rollback
  git apply --check --reverse /absolute/path/dp-resume-620.85.02.patch
  git apply --reverse /absolute/path/dp-resume-620.85.02.patch
  Rebuilding/reinstalling modules is a separate step from reverting source.
