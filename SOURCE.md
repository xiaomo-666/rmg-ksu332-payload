# Source and verification

- KernelSU upstream tag: `v3.3.2` (commit `fdd2012b8118...`), UAPI version 7.
- Samsung KDP/RKP/DEFEX patch: `kernelsu/patches/KernelSU-v3.3.2-samsung-kdp-rkp-defex.patch`.
- Daemon: `kernelsu/ksud-generic-kdp`, built by `.github/workflows/ksu-build.yml`
  `generic-ksud` job with `generic_kmis=["android12-5.10"]`, from the
  **no-patch-text** module built by the `module` job.
- Module artifact from build run 51969870085: `kernelsu-v3.3.2-android12-5.10-no-patch-text`,
  485704 bytes, sha256 `4f1433125187d1f69d75ab87825b43868c3538f9af99d05cdc4e8f14d7196ce2`,
  vermagic `5.10.252-dirty`, contains
  `patch_text disabled for this Samsung target`.
- Daemon: 3989016 bytes,
  sha256 `d1d91e98ce8dcb82c75c1c1945c8893161aa77d8f134515a7fd3b7f1047a16bf`,
  strings `3.3.2 (uapi: 7)`, `32767`, `android12-5.10_kernelsu.ko`.
- The module was built against DDK 5.10.252, the same 5.10.252 kernel version
  as the SM-X800 device. The generic loader rewrites vermagic to the device's
  `5.10.252-android12-9-2810866-abX800ZCSBEZK3` release.
