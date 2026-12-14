# t3-mac-mesh

An Agent Skill for wiring 2+ Macs (Mac Studio, Mac mini, old/current MacBooks) into a load-balanced local **T3 Code + Tailscale + passwordless SSH** mesh—without burning through T3 Connect tunnel slots or syncing folders through iCloud.

Useful when you have spare Apple Silicon hardware sitting around and want agents to offload work that makes more sense locally than in a cloud VM: Xcode / iOS & tvOS simulators / USB-connected phones, Blender Metal renders, local models, or heavy test/build suites.

## Install

Works with Claude Code, Codex, Antigravity, Cursor, Gemini CLI, and anything else using the [Agent Skills](https://agentskills.io) format:

```bash
npx skills add ddinch/t3-mac-mesh
```

Or install globally:

```bash
npx skills add ddinch/t3-mac-mesh -g
```

Once installed, open your agent in T3 Code and ask it to connect your Macs with full SSH and T3 access over Tailscale (or refresh expiring links).

## What the skill handles

- Builds an N-way passwordless SSH mesh with short `~/.ssh/config` aliases (`studio`, `mini`, `m1`, `m3`, etc.) over Tailscale MagicDNS.
- Links every Mac in T3 Code using Tailscale MagicDNS (`http://<host>.<tailnet>.ts.net:3773`) as the primary route—encrypted via WireGuard, direct peer-to-peer on home LAN, and zero T3 Connect slots used.
- Adds automatic `--url` T3 Connect relay fallback on roaming MacBooks while leaving always-on desktops (Studio / mini) on Tailscale only.
- Uniformly names T3 environments and avoids the headless `t3 service` vs. Desktop app `~/.t3/userdata` ownership lock.
- Pairs non-T3-Connect Macs into the Desktop app sidebar / **New Project** picker via Tailscale `t3code://pair?...` deep links.
- Verifies all `N*(N-1)` SSH pairs, all `N*(N-1)` T3 links, live telemetry (`t3_environment_read`), and per-machine provider auth (`orchestrator_capabilities`).

## Repo layout

- [`skills/t3-mac-mesh/SKILL.md`](skills/t3-mac-mesh/SKILL.md) — Agent workflow and verification steps.
- [`skills/t3-mac-mesh/references/architecture-and-gotchas.md`](skills/t3-mac-mesh/references/architecture-and-gotchas.md) — Transport tradeoffs, Desktop vs. headless lock recovery, per-device provider logins, and Git-based project matching.

## License

MIT
