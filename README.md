# NVIDIA powered-off DisplayPort resume report

Updated 2026-12-05. Start with the [December update](updates/2026-12-05/ANALYSIS.md) for the new failure capture, comparison with upstream 620.85.02, and updated patch. [REPORT.md](REPORT.md) retains the detailed October 615.71.09 / kernel 7.2.9 investigation on the RTX 2070 and LG UltraGear monitor.

Latest patch: [dp-resume-620.85.02.patch](updates/2026-12-05/patch-620.85.02/dp-resume-620.85.02.patch), based on official upstream tag 620.85.02. All five modules build for 7.3.6-arch1-2 and host regressions pass. Hardware validation of this port is pending. The December failing capture used loaded driver 620.73.04, despite 620.85.02 packages already being installed.

The October evidence shows an absent sink still being activated by the pre-fix console restore, followed by a notifier stall and GSP timeouts. Two October patched monitor-off resumes avoided activation and restored the monitor when powered on later. This is promising initial evidence, not a proven universal fix or a hardware test of the December port.

## Contents

- [December update](updates/2026-12-05/ANALYSIS.md): current analysis, sanitized failure capture and self-contained 620.85.02 patch/test bundle.
- [REPORT.md](REPORT.md): environment, reproduction, failing sequence, experimental changes, latest hardware results and open questions.
- [RELATED.md](RELATED.md): verified NVIDIA GitHub/forum links, with differences from this failure.
- [PATCHES.md](PATCHES.md): patch series, complete diff provenance, application/rollback and design caveats.
- [TESTS.md](TESTS.md): compile/host/hardware verification and remaining gaps.
- `patches/`: diagnostics stage one, diagnostics stage two, functional fix, and an alternative complete diff against original source.
- `logs/`: failing/patched kernel journals, focused excerpts, successful suspend-service log, build and host-test outputs.
- `tests/`: source-extracting mocked regressions and a compiled DP policy harness; no binary modules or full NVIDIA source distribution.
- [environment.txt](environment.txt): concise captured configuration.
- `SHA256SUMS`: integrity hashes of report attachments.

## Publishing checklist

The bundled logs omit all dnsmasq entries. Local username and home-directory references have been anonymized as `user` and `/home/user`; attachment checksums reflect these edits. Driver patch code is unchanged by this sanitization.

This directory has not been uploaded or submitted. Raw logs contain the local hostname and may include boot arguments, hardware/filesystem identifiers and other personal data. Build output also includes local filesystem paths. Review/redact attachments before public posting and regenerate hashes after redaction.

Before posting, fill in the exact monitor model, actual test mode/refresh rate, cable topology and monitor deep-sleep setting. A same-version proprietary-driver comparison and a precisely established previous-good driver/kernel pair are not available. `nvidia-bug-report.log.gz` is not included; do not imply it was captured during the failure.

The report distinguishes hardware-tested early rejection from host-tested race cleanup. The top-level patches/logs/tests describe 615.71.09; December artifacts live under `updates/2026-12-05/`. Do not apply October patches to 620.85.02. For October, the incremental series and complete patch are alternative representations; apply only one. The December patch is a standalone functional diff and does not require the October diagnostics.
