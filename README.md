# Musou for Mac

**Step inside the frame.** Musou is a lightweight, native Swift and Metal Mac app (`2.6 MB`) that keeps your active window or video crisp at full brightness while dropping every other window, browser clutter, or an open secondary MacBook screen to pure `#000000` black.

![Musou 1.4.2 Work Focus on macOS](assets/musou-work-focus.jpg)

- **Website & Interactive Preview:** [https://musouapp.com](https://musouapp.com)
- **Visual Walkthrough & Overview:** [https://musouapp.com/press](https://musouapp.com/press)
- **Direct Download (Apple-Notarized):** [https://musouapp.com/install](https://musouapp.com/install)

> This repository is the official public hub for Musou releases, SHA-256 verification checksums, bug reports, and feature requests. Musou is closed-source commercial software with a Free Forever single-screen tier.

## Highlights

- **Pure `#000000` Focus Without Dimming Your Work:** Keep peak brightness and full HDR contrast on what you are reading, editing, or watching while surrounding clutter vanishes.
- **Open-Lid MacBook Blackout:** Keep your MacBook Pro lid open underneath an external monitor for Touch ID, speakers, and thermals while its display rests in pure black until your cursor moves back down. No DisplayPort disconnects or scrambled windows.
- **Zero-Extension Browser Video Isolation:** Watch YouTube or tutorials in cinema-level darkness without macOS Full Screen Spaces or browser extensions.
- **Four Modes That Stay Out of the Way:** Work Focus (pin 1 to 2 windows), Follow the Mouse, Only the Video, and Away Mode (with optional Stay Awake for long renders and exports).
- **Native Automation:** Official [Raycast Store Extension](https://raycast.com/RichRozza/musou), [Alfred 6 Workflow](https://github.com/RichRozza/alfred-musou), macOS Shortcuts, and `oledctl` CLI.
- **Tiny & Private:** `2.6 MB` DMG (`7.1 MB` installed), `macOS 14.2+` on Apple silicon (`M1` or later), Apple-notarized, zero telemetry, zero accounts.

## Install

### Direct Download
Download the latest Apple-notarized `.dmg` from [GitHub Releases](https://github.com/RichRozza/musou/releases/latest) or [musouapp.com/install](https://musouapp.com/install).

### Homebrew
```zsh
brew tap RichRozza/tap
brew install --cask musou
```

### Verify SHA-256 (`v1.4.2`)
```zsh
shasum -a 256 Musou-1.4.2.dmg
# Expected: cbd50138816fe246f216b093f9a68ad1ab31c0532fdb136c27ba667fad4970f6
```

## Pricing (One-Time Lifetime Only, Zero Subscriptions)

| Tier | Coverage | Price |
| --- | --- | --- |
| **Free Forever** | 1 screen (Work Focus, 1 pinned window, Away + Stay Awake) + 7-day full multi-screen trial | `$0` |
| **Personal** | Multi-display lifetime license (1 Mac) | `$14.99` launch (`$24.99` regular) |
| **Founding** | Multi-display lifetime (3 Macs + 2 Friend Passes) | `$29.99` launch (`$49.99` regular) |
| **Patron** | Multi-display lifetime (5 Macs + 5 Friend Passes + Wall of Patrons) | `$79.99+` |

## Bug Reports & Feature Requests

- Found a display quirk, multi-monitor edge case, or browser issue? [Open a Bug Report](https://github.com/RichRozza/musou/issues/new/choose).
- Have an idea for a new mode, trigger, or automation command? [Start a Feature Request](https://github.com/RichRozza/musou/issues/new/choose) or join [Discussions](https://github.com/RichRozza/musou/discussions).
- Need license or billing help? Email `support@musouapp.com`.
