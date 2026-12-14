# T3 Multi-Mac Mesh: Architecture & Gotchas Reference

## 1. Transport Comparison: Tailscale vs. T3 Connect vs. Plain LAN

| Transport | Path on Home LAN | Works Away from Home? | Accepted by `t3 environment link`? | Tunnel Cap |
|---|---|---|---|---|
| **Tailscale MagicDNS (`http://<host>.<tailnet>.ts.net:3773`)** | Direct peer-to-peer over LAN (~1ms WireGuard) | Yes (encrypted peer-to-peer) | **Yes** | None |
| **T3 Connect (`https://<id>.t3coderelay.com`)** | Cloud relay | Yes (even without Tailscale) | **Yes** | 3 tunnels (standard) |
| **Plain LAN IP (`http://192.168.x.x:3773`)** | Direct LAN | No | **No** (rejected as unencrypted HTTP) | None |

**Best practice:**
- Use **Tailscale MagicDNS** as the primary URL for every Mac-to-Mac link.
- Keep **T3 Connect** on roaming MacBooks and pass their relay URL as a secondary `--url` fallback on `t3 environment link`.
- Leave always-on home desktops (Mac Studio, Mac mini) on Tailscale without using T3 Connect slots.

## 2. Two Separate Connection Layers in T3 Code

| Layer | How It Is Created | What It Enables |
|---|---|---|
| **Server-to-server linked environments** | `t3 environment link` / `t3_environment_link` | Agent delegation (`delegate_task`), live CPU/RAM/disk load balancing (`t3_environment_read`), remote thread/project tools |
| **Desktop app connections** | T3 Connect auto-discovery OR one-time `t3code://pair?pairingUrl=...` | Appearing in the T3 Desktop UI sidebar and the **New Project** environment picker |

If a Mac is linked server-to-server over Tailscale (without T3 Connect), agents can already delegate to it—but it won't appear in the **New Project** picker until you pair the Desktop app once via `t3code://pair`.

## 3. Headless `t3 service` vs. Desktop App Ownership Lock

T3 Code enforces single-owner access to `~/.t3/userdata` via `server-owner.sqlite`.

- **Symptom:** Opening `/Applications/T3 Code (Beta).app` while the standalone LaunchAgent (`~/Library/LaunchAgents/com.t3tools.t3code.service.plist`) is running causes the Desktop app to hang or loop on `DesktopHomeOwner.isHomeOwnershipLocked` in `~/.t3/userdata/logs/desktop.trace.ndjson`.
- **Fix (switching from headless to Desktop app):**
  1. Run `t3 service uninstall` to stop and remove the LaunchAgent.
  2. Quit or `killall "T3 Code (Beta)"` any stuck Desktop app process.
  3. Ensure `~/.t3/userdata/desktop-settings.json` contains `{"serverExposureMode":"network-accessible"}`.
  4. Launch `/Applications/T3 Code (Beta).app` fresh. It will own `~/.t3/userdata`, bind `0.0.0.0:3773`, and regenerate `~/.t3/bin/t3`.
  5. Remove any leftover standalone `~/.local/bin/t3` wrapper to avoid CLI confusion.

## 4. Per-Device Provider Authentication

T3 Code never forwards your local Claude, Codex, or Antigravity credentials across machines. When you delegate a task to a remote Mac, that Mac's T3 server spawns its local provider CLI using that Mac's own login session.

- Check readiness from any linked Mac via `orchestrator_capabilities(environmentId)`.
- If a provider reports `canRunChildTask: false` / not signed in, sign in locally on that Mac (either in T3 Settings or via SSH: `claude auth login` / `codex login`).

## 5. Projects Across Macs (No Folder Sync Required)

- Do **not** put active Git repositories in iCloud Drive or Dropbox.
- T3 matches projects across Macs by **Git remote identity** (e.g., `github.com/org/repo`), regardless of local directory path.
- Clone each Git repo once on the Macs you want to run work on; T3 automatically creates fresh git worktrees from `origin` for delegated/parallel threads and transfers uncommitted edits automatically during **thread handoff** (`t3_thread_handoff`).
- Copy gitignored secrets (like `.env`) once over your SSH mesh: `scp .env mini:~/code/my-app/`.

## 6. Link Expiry & Maintenance

- `t3 environment link` sessions expire after ~30 days (visible in `t3 environment list`).
- Re-running Step 5 of `SKILL.md` refreshes all `N*(N-1)` links in under 30 seconds without touching projects, threads, or provider logins.
- After running `t3 connect unlink` on a desktop Mac, deregister the old relay record on your T3 account's T3 Connect page to reclaim the cloud tunnel slot.
