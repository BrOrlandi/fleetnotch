# Changelog

## Unreleased

- **Pace on AI usage rings**: a dim arc for the share of the window already elapsed, a tick where usage should be now and a
  pace mark next to the % (green chevron down below pace, small yellow dot on pace, red chevron up above pace, doubled when
  the projection is ≥ 120% or ≤ 60%), using the same 97.5%/102.5% projection bands as the Claude Code statusline. Above
  pace, the ring shows under the % how long a pause brings usage back on pace (⏸ 2h). The account page gets one pace bar
  per window, and the tooltips carry the projection.
- Builds again on Swift 6.2+ (Xcode 26 toolchain): the notch legend no longer trips "unable to type-check this expression
  in reasonable time" (#4, fix by @3JMD).
- `install.sh` compiles before touching the installed app, so a failed build keeps your current FleetNotch installed and running.
- Servers reached through a matching `~/.ssh/config` alias (#1), ring names
  and tooltip in the drawer (#2), `install.sh` prints the Claude ring
  `statusLine` line until it is on (#3). Thanks @vvianna.

## 0.3.1

Lighter at rest; builds with older Command Line Tools.
