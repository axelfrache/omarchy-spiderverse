# Spiderverse for Omarchy

Across-the-Spider-Verse-inspired radial app launcher and lock screen for
[Omarchy](https://omarchy.org) (Quattro). Two independent pieces -- take
whichever one you want. Matching theme: [omarchy-spiderverse-theme](https://github.com/axelfrache/omarchy-spiderverse-theme).

## Preview

![app launcher](launcher/preview.png)
![lock screen](lock-plugin/preview.png)

## Install everything

Theme + launcher + lock screen in one go:

```bash
curl -fsSL https://raw.githubusercontent.com/axelfrache/omarchy-spiderverse/main/install.sh | bash
```

Or pick just the pieces you want below.

## Launcher

```bash
curl -fsSL https://raw.githubusercontent.com/axelfrache/omarchy-spiderverse/main/launcher/install.sh | bash
```

Standalone Quickshell app, no system hooks. See
[`launcher/`](launcher/) for keybindings and details.

## Lock screen

```bash
curl -fsSL https://raw.githubusercontent.com/axelfrache/omarchy-spiderverse/main/lock-plugin/install.sh | bash
```

Clones Omarchy's real lock service and overlays this theme on top. Read
[`lock-plugin/README.md`](lock-plugin/README.md) first -- it explains what
gets touched.

Prefer to read the scripts before running them? Clone the repo instead and
run `./install.sh`, `./launcher/install.sh`, or `./lock-plugin/install.sh`
locally -- same scripts, no piping to bash.

## Requirements

- Omarchy Quattro (the `omarchy-shell` / Quickshell-based version)
- `qs` (Quickshell CLI), which Omarchy already ships

## Theme-bound install (optional)

Both installers above are permanent: once the lock plugin is cloned and the
launcher is in `~/.local/bin`, they stay in place no matter which Omarchy
theme is active.

If you would rather have them follow the theme, the matching theme repo
([omarchy-spiderverse-theme](https://github.com/axelfrache/omarchy-spiderverse-theme))
now ships the same files as a theme payload, driven by
[omatheme](https://github.com/jorisdev/omatheme): selecting the Spiderverse
theme installs the launcher and overlays the lock screen, and selecting any
other theme restores Omarchy's own.

Same files, same result — the difference is only whether the install is
permanent or bound to the theme. Nothing here changes for the one-shot path.
