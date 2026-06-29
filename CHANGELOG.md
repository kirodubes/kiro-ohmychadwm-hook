# Changelog

## 2026.06.29

### What Changed

- Initial package. A de-branded Kiro successor to the old ArcoLinux
  `arcolinux-chadwm` pacman hook, reworked so the personal-chadwm rebuild is
  robust enough to run unattended.
- Ships a `PostTransaction` hook on `ohmychadwm` / `ohmychadwm-git` /
  `kiro-chadwm` upgrades that recompiles a user's personalised chadwm from
  their home folder and reinstalls it to `/usr/local/bin`.

### Technical Details

- The rebuild script runs as root, non-interactively, inside the pacman
  transaction. Unlike the original ArcoLinux script it:
  - resolves the UID 1000 user with `getent passwd 1000` (field-anchored)
    instead of `grep 1000 /etc/passwd`, which could match anywhere in a line;
  - compiles as the user via `runuser` and installs as root, instead of an
    incorrect `sudo make install`;
  - guards each flavour on an existing `/usr/local/bin/<binary>` so it only
    refreshes builds the user actually maintains, never shadowing the freshly
    upgraded stock `/usr/bin` binary for ordinary users;
  - never aborts or hangs the transaction — no `sleep`-on-error trap, always
    `exit 0` (logged failures only).
- Handles both shipped chadwm flavours: `~/.config/ohmychadwm/chadwm`
  (`ohmychadwm`) and `~/.config/chadwm/chadwm` (`chadwm`).

### Files Modified

- `usr/share/libalpm/hooks/kiro-ohmychadwm-hook.hook`
- `usr/share/libalpm/scripts/kiro-ohmychadwm-hook`
- `README.md`, `CLAUDE.md`, `CHANGELOG.md`
- standard scaffold: `up.sh`, `setup.sh`, `LICENSE`, `kiro.jpg`, `.gitignore`
