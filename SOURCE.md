# Source and verification

- KernelSU upstream commit: `0225fe2780312e9a8187eb289356c78da5551d86`
  (23 commits after `v3.3.2`), version name `3.3.2-23-g0225fe27`, version code
  32790, UAPI 7.
- Samsung KDP/RKP/DEFEX patch:
  `kernelsu/patches/KernelSU-0225fe2780312e9a8187eb289356c78da5551d86-samsung-kdp-rkp-defex.patch`.
- Daemon: `kernelsu/ksud-generic-kdp`, built by `.github/workflows/ksu-build.yml`
  `generic-ksud` job with `generic_kmis=["android12-5.10"]`, from the
  **no-patch-text** module built by the `module` job.
- Module artifact from build run 53247544285:
  `kernelsu-0225fe2780312e9a8187eb289356c78da5551d86-android12-5.10-no-patch-text`,
  507984 bytes, sha256 `e6d7b9cb7c76fc3926da5a13d40dd3ab78ff0fb4549c608e845bc64074fa82fc`,
  vermagic `5.10.252-dirty`, contains
  `patch_text disabled for this Samsung target`.
- Daemon: 3998232 bytes, sha256 `5062a425e26519eb6d2204aed898fe7bc150e60c2a18e58e5250334ca9b357b7`,
  strings `3.3.2-23-g0225fe27 (uapi: 7)`, `32790`,
  `android12-5.10_kernelsu.ko`.
- The module was built against DDK 5.10.252, the same 5.10.252 kernel version
  as the SM-X800 device. The generic loader rewrites vermagic to the device's
  `5.10.252-android12-9-2810866-abX800ZCSBEZK3` release.
