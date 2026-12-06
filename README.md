<!-- zeroshot-brand-header:start -->
<div align="center">
  <a href="https://zeroshot.now">
    <img src="https://zeroshot.now/logo-512.png" alt="Zero Shot" width="88" height="88" />
  </a>
  <h1>omarchy-zeroshot</h1>
  <p>
    <a href="https://zeroshot.now"><img src="https://api.zeroshot.now/badge/lenses.svg" alt="Zero Shot 996 Lenses" /></a>
    <a href="https://zeroshot.now/demo"><img src="https://img.shields.io/badge/Try_Live_Demo-zeroshot.now-00e5ff?style=flat&labelColor=0b0f17" alt="Try Live Demo" /></a>
    <a href="https://api.zeroshot.now/mcp"><img src="https://img.shields.io/badge/MCP-Streamable_HTTP-ff2bd6?style=flat&labelColor=0b0f17" alt="Zero Shot MCP" /></a>
  </p>
  <p>
    <a href="https://zeroshot.now"><strong>zeroshot.now</strong></a> ·
    <a href="https://zeroshot.now/demo">Live Demo</a> ·
    <a href="https://zeroshot.now/lenses">996 Lenses</a> ·
    <a href="https://zeroshot.now/setup">Setup</a> ·
    <a href="https://zeroshot.now/agents">MCP &amp; Agents</a>
  </p>
  <p>
    <a href="https://zeroshot.now">
      <img src="https://zeroshot.now/og-zeroshot.png" alt="Zero Shot — Transform text anywhere with one hotkey (Alt+Shift+Z)" width="760" />
    </a>
  </p>
</div>
<!-- zeroshot-brand-header:end -->

[![Release](https://img.shields.io/github/v/release/MikeClintonAI/omarchy-zeroshot)](https://github.com/MikeClintonAI/omarchy-zeroshot/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Native **[Omarchy](https://omarchy.org) + Hyprland + Wayland** integration for **[Zero Shot](https://zeroshot.now)** — 996 AI writing lenses, 100% free zero-auth AI-slop & tone auditing, non-focus-stealing Hyprland HUD/Spotlight window rules, `.desktop` web-app/AppImage launcher, and instant `wl-paste`/`wl-copy` clipboard bindings.

---

## Quick Install (1 Line on Omarchy / Arch Linux)

Install standalone `zs` CLI + Wayland clipboard helper + Hyprland rules + `.desktop` launcher:

```bash
git clone https://github.com/MikeClintonAI/omarchy-zeroshot.git ~/.local/share/omarchy-zeroshot && ~/.local/share/omarchy-zeroshot/bin/omarchy-install-zeroshot
```

Want the full **Zero Shot Desktop AppImage** (floating HUD pill + Spotlight 2.0) too? Pass `--desktop`:

```bash
~/.local/share/omarchy-zeroshot/bin/omarchy-install-zeroshot --desktop
```

Uninstall cleanly at any time:

```bash
~/.local/share/omarchy-zeroshot/bin/omarchy-install-zeroshot --uninstall
```

---

## What's Included

| File | Purpose |
| --- | --- |
| [`bin/omarchy-install-zeroshot`](./bin/omarchy-install-zeroshot) | 1-command Omarchy installer for `zs` CLI, optional Desktop AppImage, `.desktop` entry, icon, clipboard helper, and Hyprland config. |
| [`applications/ZeroShot.desktop`](./applications/ZeroShot.desktop) | Omarchy-native `.desktop` entry (`Exec=omarchy-launch-webapp https://zeroshot.now/demo` + right-click Desktop AppImage action). |
| [`config/hypr/zeroshot.conf`](./config/hypr/zeroshot.conf) | Hyprland `windowrule` (`no_initial_focus`, `no_focus`, `float`, `pin`) for `ZeroShot-HUD` & `ZeroShot-Spotlight`, plus `Alt+Shift+Z`, `Alt+T`, and `Alt+U` bindings. |
| [`scripts/omarchy-zeroshot-clipboard`](./scripts/omarchy-zeroshot-clipboard) | Wayland `wl-paste` / `wl-copy` clipboard pipeline through `zs` or 100% free `https://api.zeroshot.now/v1/agent/route` with `notify-send` feedback and 1-key undo. |

---

## Wayland Keybindings

Configured in [`config/hypr/zeroshot.conf`](./config/hypr/zeroshot.conf):

| Shortcut | Action | Notes |
| --- | --- | --- |
| `Alt+Shift+Z` | `omarchy-zeroshot-clipboard transform` | Rewrites Wayland clipboard via `zs` (falls back to free audit if `zs` is not installed yet) and saves an undo snapshot. |
| `Alt+T` | `omarchy-zeroshot-clipboard audit` | **100% free, zero-auth** AI-slop, clarity, and tone-risk audit via `POST https://api.zeroshot.now/v1/agent/route` shown via `notify-send`. |
| `Alt+U` | `omarchy-zeroshot-clipboard undo` | Restores the clipboard snapshot saved before the last Zero Shot transform. |

---

## Direct CLI Usage

```bash
# 100% free zero-auth AI-slop & tone audit (works anywhere)
omarchy-zeroshot-clipboard audit --text "Per my last email, let us delve into this synergy"

# Audit current Wayland clipboard
omarchy-zeroshot-clipboard audit

# Rewrite Wayland clipboard with a specific lens
omarchy-zeroshot-clipboard transform diplomat
omarchy-zeroshot-clipboard polish

# Undo last clipboard transform
omarchy-zeroshot-clipboard undo
```

---

## Hyprland Window Rules (Non-Focus-Stealing HUD Pill)

Zero Shot Desktop's floating HUD pill (`ZeroShot-HUD`) never steals focus from your active Wayland or XWayland window:

```ini
windowrule = float on, pin on, no_initial_focus on, no_focus on, no_anim on, no_shadow on, border_size 0, match:title ^(ZeroShot-HUD)$
windowrule = float on, pin on, no_anim on, no_shadow on, border_size 0, match:title ^(ZeroShot-Spotlight)$
```

---

## Requirements

- **Omarchy / Arch Linux** running **Hyprland** (Wayland)
- `wl-clipboard` (`wl-paste`, `wl-copy`), `curl`, and `libnotify` (`notify-send`) — standard on Omarchy
- `jq`, `python3`, or `node` (for JSON formatting in the clipboard helper)
- Optional: `zs login` for **50 free starter transforms** (or `zs --local` with Ollama for `$0` offline transforms)

## Related Zero Shot Ecosystem

- **Hosted MCP Server:** [`MikeClintonAI/zeroshot-mcp`](https://github.com/MikeClintonAI/zeroshot-mcp) (`https://api.zeroshot.now/mcp`)
- **Herdr Native Plugin:** [`MikeClintonAI/herdr-zeroshot`](https://github.com/MikeClintonAI/herdr-zeroshot)
- **Zsh / Fish Plugin:** [`MikeClintonAI/zsh-zeroshot`](https://github.com/MikeClintonAI/zsh-zeroshot)
- **Tmux Plugin:** [`MikeClintonAI/tmux-zeroshot`](https://github.com/MikeClintonAI/tmux-zeroshot)

## License

MIT — see [LICENSE](./LICENSE).
