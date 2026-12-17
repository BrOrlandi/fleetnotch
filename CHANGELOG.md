# Changelog

## Unreleased

- **Pace on AI usage rings**: a dim arc for the share of the window already elapsed, a tick where usage should be now and a
  below/on/above pace arrow (same 97.5%/102.5% projection bands as the Claude Code statusline), plus one pace bar per window
  on the account page.
- **Antigravity usage** as a new source (`agy-uso`), read from `agy usage --json` every 2 minutes, per model group.
- **Antigravity logo** bundled (`logos/`), drawn like an app icon, since there is no Antigravity app on the Mac (only `agy`).
- **Grok usage** as a new source (`grok-uso`): the weekly limit of the SuperGrok/X Premium plan (or the monthly credit
  limit), asked every 2 minutes to the Grok CLI itself (`grok agent stdio`, ACP method `x.ai/billing`, the same data as its
  `/usage`), with a bundled Grok logo.
- **Settings button in the drawer** (gear, top left), besides the menu bar item and right-clicking the notch.
- **Connected strip on/off** in Appearance, and which groups it shows (displays, network/Wi-Fi, Bluetooth, USB, disks, sound).
- **Pace chevrons instead of arrows**: ⌄ below, a dot on pace, ⌃ above, doubled when the projection is far off
  (≥ 120% or ≤ 60%); above pace, the ring shows the pause that brings you back on pace (⏸ 2h).
- **Antigravity logo on dark gray** instead of white, to sit with the other logos in the dark drawer.
- **Large server card** (Settings › Servers › Card): name on top and one horizontal bar each for CPU, memory and disk, in
  the colors of the rings. The small one-line card stays the default.
- **Connected strip row hides itself** when the strip is off (or every group is hidden) and no Mac is offline, so the
  drawer gets shorter instead of keeping an empty black row.
- **Hover opens the drawer over full-screen apps**: a full-screen app (Brave, for example) keeps the mouse events at the
  top of the screen, so the notch never got mouseEntered. A global mouse-moved monitor now also detects the cursor on
  the notch (no Accessibility permission needed), and the notch sits above the strip those apps put over the menu bar.
  With a monitor arranged right above the notched screen, the bottom edge of that monitor no longer opens the drawer.
- **Smoother Appearance settings**: ring thumbnails are rasterized, the live preview fills once instead of looping, and a
  ring without glow no longer pays for a shadow.
- **Quick Ask on/off in Appearance** too (same switch as General › Modules).
- **Servers next to the Macs**: a server marked "Show next to the Macs, with rings" joins the Mac satellites (CPU, RAM, disk).

- Builds again on Swift 6.2+ (Xcode 26 toolchain): the notch legend no longer trips "unable to type-check this expression
  in reasonable time" (#4, fix by @3JMD).
- `install.sh` compiles before touching the installed app, so a failed build keeps your current FleetNotch installed and running.
- Servers reached through a matching `~/.ssh/config` alias (#1), ring names
  and tooltip in the drawer (#2), `install.sh` prints the Claude ring
  `statusLine` line until it is on (#3). Thanks @vvianna.

## 0.3.1

Lighter at rest; builds with older Command Line Tools.
