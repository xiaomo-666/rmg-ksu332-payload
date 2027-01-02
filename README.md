# Root My Galaxy Next — KernelSU 3.3.2-23-g0225fe27 generic payload source

Payload source for SM-X800 (Galaxy Tab S8+) on kernel
`5.10.252-android12-9-2810866-abX800ZCSBEZK3`.

## What it serves

- KernelSU **3.3.2-23-g0225fe27** (version code **32790**, kernel UAPI **7**).
- A **generic** daemon carrying `android12-5.10_kernelsu.ko`.
- The module is the **no-patch-text** Samsung KDP/RKP/DEFEX build from the
  `ksu-build.yml` workflow, built against DDK 5.10.252 (same 5.10.252 kernel
  version as the device). `ksud` rewrites the module vermagic to the running
  kernel release before `init_module`.
- Samsung patch: `kernelsu/patches/KernelSU-0225fe2780312e9a8187eb289356c78da5551d86-samsung-kdp-rkp-defex.patch`.

## Feed

`support/kernelsu-generic.json` points at
`kernelsu/ksud-generic-kdp`, size 3998232,
sha256 `5062a425e26519eb6d2204aed898fe7bc150e60c2a18e58e5250334ca9b357b7`, version `3.3.2-23-g0225fe27`.

Build run: `xiaomo-666/rmg-ksu332-payload` Actions run 53247544285.
The no-patch-text module artifact from that run is 507984 bytes,
sha256 `e6d7b9cb7c76fc3926da5a13d40dd3ab78ff0fb4549c608e845bc64074fa82fc`,
vermagic `5.10.252-dirty`.

## Use

In Root My Galaxy Next: **Settings → Payload Management → Payload Sources**,
add `xiaomo-666/rmg-ksu332-payload` (branch `main`), disable the default
sources, then use **DirtyFrag → KernelSU · Generic payload** after a clean
boot. Install the matching manager APK
`KernelSU_v3.3.2-23-g0225fe27_32790-release.apk` first.
