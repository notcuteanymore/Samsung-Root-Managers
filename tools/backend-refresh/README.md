# Samsung backend-refresh kit

Everything the daily rebuild system needs lives here (plus `patches/`,
`keystores/` and `state/` at the repo root). The orchestrator workflow
[`.github/workflows/samsung-refresh.yml`](../../.github/workflows/samsung-refresh.yml)
drives it; this folder holds the data and the small scripts it calls.

## What it does, once a day

1. **Detect.** `detect_changes.py` asks upstream (`git ls-remote`) for its
   branch HEAD and compares it to the last commit we built
   (`state/kernelsu.json`).
2. **Mirror.** If the backend moved, the orchestrator force-pushes that
   upstream commit to the `upstream-kernelsu` branch of this repo, so the branch
   always reflects the exact upstream we rebuilt from.
3. **Rebuild** (only if changed). `build-kernelsu.yml` clones fresh upstream at
   that commit, re-applies this repo's Samsung patch set
   (`patches/kernelsu-samsung.patch`), swaps in the repository's signing
   certificate, and builds the manager APK + `ksud` + kernel `.ko` modules
   exactly the way KernelSU's own CI does.
4. **Release.** The `kernelsu-samsung` rolling release is updated in place (its
   assets fully replaced, its notes re-rendered). A brand-new release is created
   only if the dedicated one does not exist yet.

If **nothing** moved, the only thing that happens is the *"Last successful
workflow run"* timestamp in the release notes is refreshed.

## Near-real-time rebuilds (debounced upstream watcher)

GitHub can't notify this repo about pushes to repositories we don't own, so
[`.github/workflows/upstream-watch.yml`](../../.github/workflows/upstream-watch.yml)
polls upstream every 5 minutes (GitHub's minimum — in practice GitHub often runs
it far less often, sometimes hours apart). It takes seconds and does nothing
when nothing changed.

Debounce rule:

1. The quiet-period clock starts at the upstream HEAD commit's own timestamp.
2. The backend is rebuilt only once that HEAD commit is at least **10 minutes**
   old (`DEBOUNCE_SECONDS`). A newer commit becomes the new HEAD with a newer
   timestamp, so the timer starts over — a burst of commits yields **one**
   rebuild, of the final commit, after the burst goes quiet. Because the clock is
   the commit time (not when the watcher noticed it), this stays correct even
   when GitHub runs the 5-minute schedule hours late, which it often does: the
   first poll after upstream has been quiet for 10 minutes rebuilds. (If the
   commit time can't be fetched, it falls back to when the watcher first saw the
   SHA, kept in the Actions cache.)
3. The rebuild is a normal *Samsung KernelSU refresh* run dispatched with
   `only=kernelsu` and `pin=kernelsu=<sha>`, so the build can't drift to a newer
   commit mid-burst.
4. No stacking: nothing is dispatched while a refresh run is queued or running;
   the next poll re-evaluates afterwards.
5. Each upstream SHA is dispatched **at most once** by the watcher. If that build
   fails (e.g. the patch no longer applies), it is not re-queued every poll — the
   next upstream commit, the daily run, or a manual run retries it.

The daily scheduled refresh stays as a fallback and as the "last successful run"
heartbeat. Tune the quiet period via `DEBOUNCE_SECONDS` in `upstream-watch.yml`.

## Files

| File | Role |
| --- | --- |
| `targets.json` | Source of truth: upstream repo/branch, patch, keystore, release tag, driver-version formula. |
| `detect_changes.py` | Compares upstream HEAD vs `state/kernelsu.json`; emits `kernelsu_changed` / `kernelsu_sha` outputs. Accepts `force=`, `only=`, `pin=`. |
| `watch_decide.py` | The watcher's debounce decision (10-minute quiet period, once-per-SHA dispatch). |
| `prepare_source.sh` | Clones upstream @ commit, 3-way applies the Samsung patch, swaps the signing cert, prints version/UAPI/cert metadata. Dependency-light (git + openssl); runs inside the DDK container too (`--skip-signing`). |
| `collect_assets.sh` | Flattens a build's artifacts into clean release assets (APK, `ksud-<triple>`, `*.ko`) + `SHA256SUMS`, excluding logs/mappings. |
| `update_state.py` | Writes `state/kernelsu.json` — full rewrite on rebuild, timestamp-only on heartbeat. |
| `render_release_notes.py` | Renders the release notes purely from its state file. |
| `publish_release.sh` | Updates the rolling release in place (or creates it once); replaces all assets. |

## Patch sets

`patches/kernelsu-samsung.patch` is the diff that makes KernelSU boot-safe on
Samsung Galaxy devices (tested on the Galaxy A34 5G; originally developed for
the Galaxy S26 Ultra, SM-S948U1): the Samsung KDP/RKP/DEFEX late-load compat
layer, the `__nocfi` CFI fix, the kprobe-redirect SELinux hiding, and the `ksud`
late-load staging. It is applied with `git apply`, falling back to a
**conflict-free 3-way merge** against the upstream base blobs (the build uses a
full clone, so those blobs are present). A real conflict **stops the run before
anything is built** — that is the signal that upstream moved under the patch and
it needs a human refresh. To refresh the patch, re-apply it onto the new upstream
by hand, fix the conflict, and regenerate:

```bash
git -C <upstream-checkout> diff <base> <head> \
    -- . ':(exclude).github/**' ':(exclude)**/keystore/**' \
    > patches/kernelsu-samsung.patch
```

Keep `.github/**` and the upstream keystore out of the patch — this repo supplies
its own build workflows and signing keys.

## Signing

The manager is signed with the repository's own key
(`keystores/kernelsu.jks`). The kernel's expected-manager signature is injected
at build time from the keystore via `KSU_EXPECTED_SIZE` / `KSU_EXPECTED_HASH`
(`prepare_source.sh` computes the certificate size/hash and the build workflow
passes them to Kbuild).

Official KernelSU (`tiann/KernelSU`) uses the package name `me.weishu.kernelsu`,
so it cannot coexist with OneSU's own manager or with other managers'
`me.weishu.kernelsu` variants.

The keystore is committed with its known password (see `targets.json`). It is a
throwaway self-rooting key, not a secret — its only job is to be *stable* so the
baked-in hash keeps matching. Rotating the keystore just needs a new `.jks` here;
the fingerprint is recomputed every build.

## SusFS guard module

SusFS works through one fork-agnostic guard LKM (`susfs_guard_lkm.ko`) instead of
a built-in SusFS kernel patch that a locked bootloader can't take.
`build-susfs-guard.yml` builds the guard per KMI from the pinned KernelSU-Next
SusFS source (where the guard LKM is maintained) — pinned via `SUSFS_SOURCE_SHA`,
with this repo's Samsung guard patch applied (it adapts the guard's symbol
resolver) — and `package_susfs_module.sh` wraps it, plus the
`modules/susfs-guard-autoload/` template, into `susfs-guard-autoload.zip`.

The orchestrator builds the guard once whenever the manager rebuilds (or on a
`susfs_only` dispatch), and the `attach-susfs` job uploads the zip to the
`kernelsu-samsung` release *after* it publishes (`publish_release.sh` wipes
assets first, so the guard must go last). A guard-build failure never blocks the
manager release.

To bump the guard, change `SUSFS_SOURCE_SHA` in
`build-susfs-guard.yml` and `build-kernelsu.yml` (and the guard patch's base if
needed), then run the workflow with `susfs_only=true` (rebuilds + re-attaches the
guard without rebuilding the manager).

## Caveats

- These are **automated builds, not hardware-validated by CI.** The on-device
  result is the user's responsibility.
- Re-applying a patch onto moving upstream is inherently fragile; a conflicting
  week fails loudly and waits for a human, by design.
- A manual run is available from **Actions → Samsung KernelSU refresh → Run
  workflow**, with a `force` input (`all` or `kernelsu`) and a `susfs_only`
  input for guard-only updates.
