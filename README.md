# Root My Galaxy Next — KernelSU 3.3.2 generic payload source

This is a minimal Root My Galaxy Next **payload source** for SM-X800 (Galaxy Tab S8+)
running kernel `5.10.252-android12-9-2810866-abX800ZCSBEZK3`.

## What it serves

- KernelSU **v3.3.2** (kernel UAPI 7) for KMI `android12-5.10`.
- The daemon is the 3.3.2 Samsung KDP/RKP/DEFEX build from
  `cicoperfetto32-ux/Root-My-Galaxy-Payloads` PR #30
  (`kernelsu/ksud-A536EXXSNGZG3-kdp`, rebuilt by that PR's CI from upstream
  KernelSU v3.3.2 plus `KernelSU-v3.3.2-samsung-kdp-rkp-defex.patch`).
- It is published as a **generic** daemon because it embeds the
  `android12-5.10_kernelsu.ko` module; `ksud` rewrites the module vermagic to
  the running kernel at late-load time, which is what the generic tier is for.

## How to use

1. Push this directory to a public GitHub repository (branch `main`).
2. In Root My Galaxy Next: **Settings → Payload Management → Payload Sources**.
3. Add `xiaomo-666/rmg-ksu332-payload` (branch `main`).
4. Disable the two default sources, or at least make sure this source is read
   first, so the 3.3.2 generic row is the one selected.
5. Open the payload sheet → **Dirty Frag** → **KernelSU / Generic**. The row
   should say KernelSU 3.3.2 and cover `android12-5.10`.
6. Run it. The app will offer/install KernelSU **v3.3.2** manager
   (`KernelSU_v3.3.2_32767-release.apk`) before loading the kernel module.
7. After root, open KernelSU Manager. It should show **Working / 3.3.2** and
   UAPI **7**.

## Provenance

- Upstream KernelSU tag: `v3.3.2` (`fdd2012b...`).
- Samsung patch: PR #30, `kernelsu/patches/KernelSU-v3.3.2-samsung-kdp-rkp-defex.patch`.
- Daemon binary: PR #30's CI-built `kernelsu/ksud-A536EXXSNGZG3-kdp`.
- SHA-256 and size are in `support/kernelsu-generic.json`.
