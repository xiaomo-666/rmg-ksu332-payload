# Root My Galaxy Next — KernelSU 3.3.2 generic payload source

This is a payload source for SM-X800 (Galaxy Tab S8+) on kernel
`5.10.252-android12-9-2810866-abX800ZCSBEZK3`.

## What it serves

- KernelSU **v3.3.2** (version code **32767**, kernel UAPI **7**).
- A **generic** daemon carrying `android12-5.10_kernelsu.ko`.
- The module is the **no-patch-text** Samsung KDP/RKP/DEFEX build from the
  `ksu-build.yml` workflow, built against DDK 5.10.252 (same 5.10.252 kernel
  version as the device). `ksud` rewrites the module vermagic to the running
  kernel release before `init_module`.
- Samsung patch: `kernelsu/patches/KernelSU-v3.3.2-samsung-kdp-rkp-defex.patch`.

## Feed

`support/kernelsu-generic.json` points at
`kernelsu/ksud-generic-kdp`, size 3989016,
sha256 `d1d91e98ce8dcb82c75c1c1945c8893161aa77d8f134515a7fd3b7f1047a16bf`.

The build run is `xiaomo-666/rmg-ksu332-payload` Actions run 51969870085.
The no-patch-text module artifact from that run is 485704 bytes,
sha256 `4f1433125187d1f69d75ab87825b43868c3538f9af99d05cdc4e8f14d7196ce2`,
vermagic `5.10.252-dirty`.

## Use

In Root My Galaxy Next: **Settings → Payload Management → Payload Sources**,
add `xiaomo-666/rmg-ksu332-payload` (branch `main`), disable the default
sources, then use **DirtyFrag → KernelSU · Generic payload** after a clean
boot. The manager to install is KernelSU **v3.3.2 / 32767**.
