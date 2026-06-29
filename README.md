<p align="center">
  <img src="kiro.jpg" alt="Kiro" width="220" />
</p>

# kiro-ohmychadwm-hook

A small pacman hook that **recompiles your personalised chadwm** after the
`ohmychadwm` or `kiro-chadwm` package is upgraded.

chadwm is configured in C and compiled. If you personalise it — editing
`config.def.h` and running `make && sudo make install` from your own
`~/.config/.../chadwm` folder — your binary lands in `/usr/local/bin` and wins
on `PATH` over the stock binary the package ships to `/usr/bin`. After a package
or toolchain upgrade that personal build can fall out of step. This hook rebuilds
it for you, automatically, at the end of the upgrade transaction.

## What it does

On a `pacman` upgrade of **`ohmychadwm`**, **`ohmychadwm-git`** (legacy name) or
**`kiro-chadwm`**, a `PostTransaction` hook runs
`/usr/share/libalpm/scripts/kiro-ohmychadwm-hook`, which:

1. Resolves the primary desktop user (UID 1000).
2. For each chadwm flavour it knows about, pairs the personal source dir with its
   installed binary:
   - `~/.config/ohmychadwm/chadwm` → `ohmychadwm`
   - `~/.config/chadwm/chadwm` → `chadwm`
3. **Only rebuilds a flavour you actually maintain** — i.e. when
   `/usr/local/bin/<binary>` already exists. This is the safety guard: if you
   never built your own copy, the freshly upgraded stock binary is left in
   charge and nothing is shadowed.
4. Compiles as your user, installs as root (default `PREFIX=/usr/local`), then
   cleans build artifacts.

It is deliberately tolerant: a missing folder or a failed build is logged and the
pacman transaction always completes — the script never hangs or aborts it.

## What it does NOT do

- It recompiles **your existing source**; it does **not** pull new upstream
  features. Those ship to `/etc/skel` only — use `rebuild` / `kiro-skell` to
  refresh your config from skel if you want the latest upstream changes.
- It does not touch users who have not built their own chadwm.

## What it ships

```
/usr/share/libalpm/hooks/kiro-ohmychadwm-hook.hook
/usr/share/libalpm/scripts/kiro-ohmychadwm-hook
```

## Heritage

This is the de-branded Kiro successor to the old ArcoLinux `arcolinux-chadwm`
pacman hook, reworked so the rebuild is robust enough to run unattended inside
the pacman transaction.

## Installation

### From `nemesis_repo` (recommended)

```ini
[nemesis_repo]
SigLevel = Never
Server = https://erikdubois.github.io/$repo/$arch
```

```bash
sudo pacman -Syu
sudo pacman -S kiro-ohmychadwm-hook
```

### Manual

```bash
git clone https://github.com/kirodubes/kiro-ohmychadwm-hook.git
cd kiro-ohmychadwm-hook
sudo cp -r usr/. /usr/
```

## See also

- [ohmychadwm](https://github.com/kirodubes/ohmychadwm) — the full chadwm desktop.
- [kiro-chadwm](https://github.com/kirodubes/kiro-chadwm) — the tutorial chadwm config.

## Websites

Information : https://kiroproject.be

## Social Media

Youtube : https://www.youtube.com/erikdubois

<!-- KIRO-FUNDING-FOOTER:START — managed by Kiro-HQ/cascade-readme-footer.sh -->
## Help fund Kiro

Everything I build here stays free and open — always. If Kiro or any of these
tools have ever saved you time or taught you something, a small monthly
contribution helps keep the work going. Donations target break-even, nothing
more — the core always stays free for everyone.

- GitHub Sponsors: https://github.com/sponsors/erikdubois
- Patreon: https://www.patreon.com/c/kiroproject
- YouTube memberships: https://www.youtube.com/@ErikDubois/join
- Ko-fi: https://ko-fi.com/erikdubois
- PayPal: https://www.paypal.me/erikdubois
<!-- KIRO-FUNDING-FOOTER:END -->

## License

See [LICENSE](./LICENSE).
