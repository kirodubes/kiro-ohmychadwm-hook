# CLAUDE.md — kiro-ohmychadwm-hook

## What this project is

A pacman hook package. On a `pacman` upgrade of `ohmychadwm` / `ohmychadwm-git` /
`kiro-chadwm`, a `PostTransaction` hook recompiles the UID 1000 user's
personalised chadwm from their home folder and reinstalls it to `/usr/local/bin`.
It is the de-branded Kiro successor to the old ArcoLinux `arcolinux-chadwm` hook.

See [README.md](./README.md) for the user-facing description.

## Layout

- `usr/share/libalpm/hooks/kiro-ohmychadwm-hook.hook` — the pacman hook.
- `usr/share/libalpm/scripts/kiro-ohmychadwm-hook` — the rebuild script it runs.
- Standard Kiro scaffold (`up.sh`, `setup.sh`, `LICENSE`, `kiro.jpg`).
- Build recipe lives at `~/KIRO-PKG-BUILD-APPS/kiro-ohmychadwm-hook/`
  (`PKGBUILD` + `build.sh`); publishes to `nemesis_repo`.

## Patterns & decisions — do not revert

- **The rebuild script is a deliberate template exception.** It does NOT use the
  canonical `on_error → sleep 10` trap, because it runs non-interactively as root
  inside the pacman transaction — a sleep or non-zero exit would stall or warn on
  every upgrade. It uses `set -uo pipefail` (no `-e`), logs failures, and always
  `exit 0`. Recorded in `Kiro-HQ/TEMPLATE_EXCLUSIONS.md`.
- **The `/usr/local/bin/<binary>` guard is load-bearing.** The session launches
  the WM via `PATH` (`while type ohmychadwm; do ohmychadwm`), so a personal
  `/usr/local/bin` build shadows the stock `/usr/bin` one. Rebuilding on mere
  source-dir existence would silently revert ordinary users (who logged in once
  but never personalised) to a recompile of their stale first-login source and
  mask every package upgrade. The guard rebuilds only flavours the user actively
  maintains. Do not loosen it to "rebuild if folder exists".
- **Default `PREFIX=/usr/local`** on `make install` is intentional — it matches
  where a user's manual `make && sudo make install` puts the binary, so the hook
  refreshes the same binary the user runs.
- The old ArcoLinux hook worked because that flow shipped no stock binary, so the
  user's `/usr/local` build was always the only one. Kiro packages ship a stock
  `/usr/bin` binary, which is why the guard exists. See [CHANGELOG.md](./CHANGELOG.md).

## Scaffold scripts

`up.sh` / `setup.sh` are the canonical Kiro templates — self-locating, route
identity by path (KIRO → kirodubes/Kiro Dubes). Do not rewrite them.
