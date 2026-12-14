---
name: t3-mac-mesh
description: Mesh 2+ Macs (Apple Silicon desktops and MacBooks) into a load-balanced local T3 Code + passwordless SSH cluster over Tailscale, without hitting T3 Connect's 3-tunnel limit. Use when setting up, expanding, troubleshooting, or refreshing multi-Mac T3 environments, SSH access, uniform device names, or desktop sidebar pairing.
license: MIT
compatibility: Requires macOS with Remote Login (SSH), Tailscale (MagicDNS), and T3 Code installed on each participating Mac.
metadata:
  author: ddinch
  version: "1.0.0"
  category: multi-machine-orchestration
---

# T3 Mac Mesh

Build, repair, or refresh a full N-Mac **passwordless SSH + T3 Code `full-access` environment mesh** over Tailscale MagicDNS (`*.ts.net:3773`), keeping T3 Connect tunnels reserved only for roaming laptops (as automatic fallback URLs).

## When to use this skill

- Linking 2 or more Macs (e.g., Mac Studio, Mac mini, old/current MacBook Pros) into a single load-balanced T3 Code cluster.
- Bypassing T3 Connect's 3-tunnel limit using direct, encrypted Tailscale MagicDNS links.
- Setting up passwordless bidirectional SSH with clean host aliases across all Macs.
- Fixing a headless `t3 service` vs. Desktop app home-ownership lock conflict.
- Making non-T3-Connect Macs appear in the T3 Desktop sidebar and **New Project** environment picker.
- Refreshing expiring (~30-day) T3 environment links or adding a new Mac to an existing mesh.

## Architecture Principles

Read [references/architecture-and-gotchas.md](references/architecture-and-gotchas.md) before changing an existing setup if you hit unexpected T3 Connect, desktop lock, or pairing behavior.

1. **Transport hierarchy:**
   - **Primary (all Mac-to-Mac links):** Tailscale MagicDNS (`http://<host>.<tailnet>.ts.net:3773`). T3 accepts `.ts.net` over `http://` because Tailscale encrypts traffic with WireGuard, routes peer-to-peer over home LAN (~1ms), works remotely, and has no tunnel limit. Do **not** use plain `http://192.168.x.x:3773` (rejected by `t3 environment link` as unencrypted).
   - **Optional fallback (roaming laptops only):** Pass `--url https://<relay>.t3coderelay.com` when linking to a MacBook that has T3 Connect enabled. Keep always-on home desktops (Mac Studio, Mac mini) on Tailscale without consuming T3 Connect slots.
2. **Two separate T3 layers:**
   - **Server-to-server links (`t3 environment link`):** Used by agents for `t3_environment_read` (live CPU/RAM/disk load balancing) and `delegate_task`.
   - **Desktop app connections (`t3code://pair?pairingUrl=...`):** Populates the UI sidebar and **New Project** environment picker for Macs that don't use T3 Connect.
3. **One T3 server owner per Mac:**
   - Choose **either** the **Desktop app** (`serverExposureMode: "network-accessible"`, `t3 service` *not* installed) **or** the **headless LaunchAgent service** (`t3 up --lan --no-connect`). Never run both against the same `~/.t3/userdata` directory or the Desktop app will block on `DesktopHomeOwner.isHomeOwnershipLocked`.
4. **Never leak or echo pairing tokens:** Keep `t3 pair` tokens inside command variables and never print raw tokens in chat or logs.

## Workflow

### Step 1: Inventory All Participating Macs

On the local Mac (and each reachable peer), gather:
- Tailscale status and MagicDNS hostnames: `tailscale status --json` (or `/Applications/Tailscale.app/Contents/MacOS/Tailscale status`)
- Hardware chip & model for uniform naming: `sysctl -n machdep.cpu.brand_string` and `sysctl -n hw.model`
- Local username (`whoami`), SSH port 22 reachability (`nc -z -w 2 <host> 22`), and T3 port 3773 reachability (`curl -sS -m 3 -I http://<host>.<tailnet>.ts.net:3773/`)
- T3 CLI path (`~/.t3/bin/t3` for Desktop app installs; `~/.local/bin/t3` for standalone headless installs) and current links (`t3 environment list`, `t3 status --json`)

If a Mac is not yet reachable over SSH:
- Call `t3_environment_link` with a `hint` matching the user's description of that Mac and `requestedAccess: "full-access"` (never ask for a pairing code in chat).
- Once linked, delegate a short task via `delegate_task` on that Mac to inspect its username/SSH key and append the other Macs' public keys to `~/.ssh/authorized_keys`.

### Step 2: Configure Full N-Way Passwordless SSH Mesh

For every Mac in the mesh:
1. Ensure `~/.ssh/id_ed25519` exists (generate with `ssh-keygen -t ed25519 -N "" -C "<user>@<host>" -f ~/.ssh/id_ed25519` if missing).
2. Collect every Mac's `~/.ssh/id_ed25519.pub` and write the deduplicated set into `~/.ssh/authorized_keys` (`chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`) on all Macs.
3. Add a managed `# >>> mac-mesh-ssh >>> ... # <<< mac-mesh-ssh <<<` block to `~/.ssh/config` (`chmod 600`) on every Mac with short aliases (e.g., `studio`, `mini`, `m1`, `m3`), `HostName <host>.<tailnet>.ts.net`, the correct `User`, `IdentityFile ~/.ssh/id_ed25519`, `IdentitiesOnly yes`, and `StrictHostKeyChecking accept-new`. Preserve all existing SSH config entries.
4. Verify every directed pair `(src -> dst)` succeeds with `ssh -o BatchMode=yes <dst> 'whoami'`.

### Step 3: Ensure T3 Code Is Installed & Properly Exposed on Every Mac

Choose the mode per Mac:
- **Desktop Mac (GUI used or screen-shared):**
  - Ensure `/Applications/T3 Code (Beta).app` is on the same version across all Macs.
  - Confirm no headless service is installed (`t3 service status` -> not installed; if installed and conflicting, run `t3 service uninstall` first).
  - Ensure `~/.t3/userdata/desktop-settings.json` includes `"serverExposureMode": "network-accessible"`.
  - Confirm `server-runtime.json` shows `"host": "0.0.0.0"` and `"port": 3773`.
- **Truly Headless Mac (never opening Desktop GUI):**
  - Install standalone CLI: `curl -fsSL https://t3.codes/install.sh | sh`
  - Start LAN/Tailnet LaunchAgent without consuming a T3 Connect tunnel: `~/.local/bin/t3 up --lan --no-connect --yes`

### Step 4: Uniform Naming & T3 Connect Allocation

1. Apply uniform names across all Macs (e.g., `"Processor Device Name"` such as `"M4 Max Mac Studio"`, `"M4 Pro Mac Mini"`, `"M1 Max MacBook Pro"`, `"M3 Max MacBook Pro"`):
   ```sh
   t3 environment name "<Uniform Name>"
   ```
   Do **not** rename Tailscale DNS hostnames if the user has active Tailscale Serve/Funnel URLs bound to them.
2. Keep **T3 Connect** enabled on roaming laptops (up to the user's tunnel limit) and disabled on always-on home desktops (`t3 connect unlink`). Remind the user to deregister unlinked desktops on their T3 Connect account page if they want to reclaim the cloud slot.

### Step 5: Link All Directed T3 Environment Pairs

For every ordered pair `(src, dst)` where `src != dst`:
1. If already linked with a stale URL or old name, unlink first: `t3 environment unlink <dst_env_id>`.
2. Mint a short-lived token on `dst`:
   ```sh
   TOK=$(ssh <dst> '~/.t3/bin/t3 pair --label "<src_name>" --ttl 5m' | awk '/^Token:/{print $2}')
   ```
3. Link `src -> dst` with Tailscale MagicDNS primary (and `--url <dst_relay>` if `dst` is a roaming laptop with T3 Connect):
   ```sh
   # Desktop target (Tailscale only):
   t3 environment link --access full-access --pairing-code "$TOK" "http://<dst_host>.<tailnet>.ts.net:3773"

   # Laptop target (Tailscale primary + T3 Connect relay fallback):
   t3 environment link --access full-access --pairing-code "$TOK" \
     --url "https://<dst_relay>.t3coderelay.com" \
     "http://<dst_host>.<tailnet>.ts.net:3773"
   ```

### Step 6: Pair Non-T3-Connect Macs into the Desktop UI Sidebar

So Macs without T3 Connect appear in the Desktop app sidebar and **New Project** environment picker:
1. Mint a pairing token on the target Mac (`dst`).
2. Construct the Tailscale deep link and open it on the Desktop Mac (`src`):
   ```sh
   open "t3code://pair?pairingUrl=http%3A%2F%2F<dst_host>.<tailnet>.ts.net%3A3773%2Fpair%23token%3D<TOKEN>"
   ```
3. Ask the user to approve the pairing card that appears in the T3 Desktop window.

### Step 7: Verify End-to-End & Check Provider Readiness

1. Verify all `N*(N-1)` SSH pairs (`BatchMode=yes`).
2. Verify all `N*(N-1)` T3 links via `t3 environment list` on every Mac (`reachable`, `access full-access`).
3. From the coordinator Mac, verify `t3_environment_links`, `t3_environment_read` (confirming live CPU/RAM/disk telemetry), and `orchestrator_capabilities` for each remote `environmentId`.
4. Report any Mac whose local providers (`claude`, `codex`, `antigravity`) are not yet signed in—T3 executes providers locally on each target Mac using that Mac's own credentials.
