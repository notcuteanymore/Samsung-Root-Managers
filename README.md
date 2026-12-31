# Samsung-Root-Managers

Continuously-rebuilt **KernelSU** manager app made for **Samsung Galaxy
devices** (Knox KDP/RKP/DEFEX, via LKM late-load). **Tested on the Samsung
Galaxy A34 5G** (`SM-A346` family · Android 17 / One UI 9 · kernel
`6.6.127` · KMI `android15-6.6` · 4K pages).

The upstream [tiann/KernelSU@main](https://github.com/tiann/KernelSU/tree/main)
source is tracked automatically and rebuilt whenever it changes, then published
to a rolling GitHub release.

## Tested device — Samsung Galaxy A34 5G

The release has been verified end-to-end on a Galaxy A34 5G running the current
One UI 9 / Android 17 firmware. That firmware uses Linux `6.6.127` with the
`android15-6.6` KMI (4K pages), so the matching kernel module is
`android15-6.6_kernelsu.ko`.

| Spec | Galaxy A34 5G |
| --- | --- |
| **Models** | `SM-A346B`, `SM-A346B/DS`, `SM-A346E`, `SM-A346M`, `SM-A346N`, `SM-A3460` |
| **Announced / released** | March 2023 |
| **Display** | 6.6" Super AMOLED, 1080 × 2340 (FHD+), 120 Hz, 1000 nits (HBM), Gorilla Glass 5 |
| **Chipset** | MediaTek Dimensity 1080 (`MT6877V`, 6 nm) |
| **CPU** | Octa-core: 2× 2.6 GHz Cortex-A78 + 6× 2.0 GHz Cortex-A55 |
| **GPU** | Arm Mali-G68 MC4 |
| **RAM / storage** | 6 or 8 GB RAM · 128 or 256 GB storage · microSD up to 1 TB (shared SIM slot) |
| **Rear cameras** | 48 MP main (f/1.8, OIS) + 8 MP ultrawide (123°, f/2.2) + 5 MP macro (f/2.4) |
| **Front camera** | 13 MP (f/2.2) |
| **Video** | Rear 4K@30 / 1080p@30–60 fps; front 4K@30 fps |
| **Battery** | 5000 mAh (non-removable), 25 W wired charging |
| **OS / updates** | Android 13 (One UI 5.1) at launch, up to Android 17 (One UI 9); 4 OS upgrades, security updates until March 2028 |
| **Kernel (current firmware)** | Linux `6.6.127`, KMI `android15-6.6`, 4K pages |
| **Dimensions / weight** | 161.3 × 78.1 × 8.2 mm · 199 g |
| **Build / protection** | Gorilla Glass 5 front, plastic frame and back, IP67 dust/water resistance |
| **Connectivity** | 5G, Wi-Fi 5 (802.11 a/b/g/n/ac dual-band), Bluetooth 5.3, NFC (market dependent), USB-C 2.0, dual Nano-SIM |
| **Audio / biometrics** | Stereo speakers, no 3.5 mm jack; under-display optical fingerprint sensor |
| **Colors** | Awesome Graphite (Black), Awesome Lime (Light Green), Awesome Silver, Awesome Violet |

> The Galaxy A34 5G originally shipped on a 4.19 pre-GKI kernel (early Android
> 13/14 firmware), which is outside this 5.10–6.18 GKI matrix. Samsung's current
> Android 16/17 firmware moved it to Linux 6.6 (`android15-6.6`), which is
> supported. The patch set was originally developed for the Galaxy S26 Ultra
> (`SM-S948U1`; `android16-6.12`); the full KMI matrix covers both devices.

## Release

| Backend | Rolling release | Upstream |
| --- | --- | --- |
| KernelSU (Samsung) | [`kernelsu-samsung`](../../releases/tag/kernelsu-samsung) | [tiann/KernelSU@main](https://github.com/tiann/KernelSU/tree/main) |

The release always holds the **current** build's outputs:

- the manager **APK** (universal; `arm64-v8a` is the phone ABI),
- the `ksud` **daemon** binaries (one per target triple),
- the **`.ko`** kernel modules for every supported KMI (`android12-5.10`,
  `android13-5.10`, `android13-5.15`, `android14-5.15`, `android14-6.1`,
  `android15-6.6`, `android16-6.12`, `android17-6.18-kg5`,
  `android17-6.18-kg6` — the Galaxy A34 5G on Android 17 uses
  `android15-6.6_kernelsu.ko`),
- **`susfs-guard-autoload.zip`** and the loose `susfs_guard_lkm.ko` modules —
  see [SusFS](#susfs),
- a `SHA256SUMS`.

Logs and build-mapping files are **not** attached.

## Automatic updates

The [**Samsung KernelSU refresh**](../../actions/workflows/samsung-refresh.yml)
workflow runs daily (04:36 UTC). It checks the upstream KernelSU `main` commit
and, when it changes:

1. mirrors that upstream commit into the `upstream-kernelsu` branch,
2. re-applies the Samsung Galaxy patch set from `patches/`,
3. rebuilds the manager + `ksud` + `.ko` the same way KernelSU's own CI does,
   signing with this repository's certificate,
4. updates the `kernelsu-samsung` rolling release (assets + notes).

If no upstream changed, the workflow only refreshes the *"Last successful
workflow run"* timestamp in the release notes.

Between daily runs, the [**Upstream watch**](../../actions/workflows/upstream-watch.yml)
workflow polls upstream every 5 minutes and triggers a rebuild once upstream has
been **quiet for 10 minutes** — each new commit resets that timer, so a burst of
commits produces a single rebuild.

Full design and maintenance notes: [`tools/backend-refresh/README.md`](tools/backend-refresh/README.md).

## Signing and package name

The manager is signed with this repository's own key (`keystores/kernelsu.jks`),
and the kernel module built here expects that certificate's size and SHA-256.
Consequently the APK is not an in-place update over the official KernelSU app:
uninstall any previous copy first.

> KernelSU's official package name is `me.weishu.kernelsu`, so this app cannot
> coexist with OneSU's own manager or with other managers' `me.weishu.kernelsu`
> variants. Uninstall those first.

## Install (Samsung Galaxy devices)

1. Download the manager APK from the release and install it. Uninstall any
   previous copy first — the signing key differs from upstream, so Android
   rejects an in-place update.
2. Check your kernel KMI (`uname -r`) and late-load the matching
   `<KMI>_kernelsu.ko` (e.g. with DirtyFrag). All 9 KMIs are embedded in
   `ksud`, which picks the right one automatically. On the tested Galaxy A34 5G
   (Android 17 / One UI 9) the kernel is `6.6.127-android15-…`, so the module is
   `android15-6.6_kernelsu.ko`. Then **fully reboot and re-load** before relying
   on it — a manager update alone does not replace the loaded kernel module.

## SusFS

SusFS is available through a **fork-agnostic guard LKM** (`susfs_guard_lkm.ko`).
It reconstructs kernel symbols at runtime and resolves the loaded manager's
allow predicate, so one build serves KernelSU without requiring a kernel patch
that a locked bootloader can't take.

Each release carries **`susfs-guard-autoload.zip`**. Install it from the
manager's *Install from storage*, enable it, and fully reboot. The module's
enable/disable toggle is the on/off switch — enabled, it auto-loads the SusFS
guard matching your KMI each root session. You can also load it by hand:

```
su -c 'sh /data/adb/modules/susfs_guard_autoload/load-susfs.sh'
```

**On a locked Samsung bootloader**, the RKP-safe features work (mount/stat
hiding, symbol/cmdline spoofing); **SUS-path visibility and priority-UID
filtering stay blocked by RKP**. This is a ceiling of the locked Samsung kernel,
not a defeat of RKP.

The guard is built once from the pinned KernelSU-Next SusFS source (where the
guard LKM is maintained) with this repository's guard patch, then attached to
the release by the refresh workflow.

## Repository layout

```
patches/                 Samsung Galaxy patch sets
keystores/               signing keystore
state/                   last-built provenance (drives release notes)
modules/
  susfs-guard-autoload/  SusFS guard autoload KernelSU module template
tools/backend-refresh/   detection, source-prep, release scripts + docs
  package_susfs_module.sh  packages the SusFS guard module zip
.github/workflows/
  samsung-refresh.yml        daily orchestrator (detect / mirror / release)
  upstream-watch.yml         5-minute poller with 10-minute debounce
  build-kernelsu.yml         reusable build for KernelSU
  build-susfs-guard.yml      shared SusFS guard LKM + module
```

## Disclaimer

These are automated builds and are **not** hardware-validated by CI. The
current setup has been manually verified on the Galaxy A34 5G (Android 17 /
One UI 9). Rooting a Samsung device carries real bootloop/Knox risk; the
on-device result is your responsibility.
