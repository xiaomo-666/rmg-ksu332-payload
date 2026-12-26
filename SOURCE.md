# Source and verification

- KernelSU upstream tag: `v3.3.2` (commit `fdd2012b8118...`), UAPI version 7.
- Samsung KDP/RKP/DEFEX patch: `kernelsu/patches/KernelSU-v3.3.2-samsung-kdp-rkp-defex.patch`
  from `rushiranpise/Root-My-Galaxy-Payloads` PR #30
  (`cicoperfetto32-ux/Root-My-Galaxy-Payloads` branch `main`).
- Daemon: `kernelsu/ksud-generic-kdp` = PR #30's CI-built
  `kernelsu/ksud-A536EXXSNGZG3-kdp`, which embeds the 3.3.2
  `android12-5.10_kernelsu.ko` (Samsung no-patch-text build).
- The daemon reports KernelSU 3.3.2 (32767) and UAPI 7; its asset table
  contains exactly `android12-5.10_kernelsu.ko`.
- SHA-256: see `support/kernelsu-generic.json`.

The module's vermagic is for the A536E build; the generic tier's `ksud`
rewrites it to the running kernel's vermagic before `init_module`, which is
why this single-KMI daemon can be served as a generic payload for SM-X800.
