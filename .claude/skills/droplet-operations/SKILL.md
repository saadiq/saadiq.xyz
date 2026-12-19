---
name: droplet-operations
description: Use when working on the Digital Ocean droplet that hosts saadiq.xyz and its Ghost blog — upgrading Ghost, bumping Node, applying OS updates or reboots, editing nginx config, or reviewing npm supply-chain posture. Covers server layout, the Ghost upgrade procedure, pending-reboot checks, and the nginx routing rules.
---

# Droplet operations

The static Astro site and the Ghost blog share one Digital Ocean droplet (`167.71.169.225`).
The safety-critical prohibitions are duplicated in the repo's root `CLAUDE.md` so they apply
even when this skill is not loaded. This file holds the full procedures.

## How the server is laid out

- **Droplet**: `167.71.169.225` (SSH as `saadiq`, root login disabled), DigitalOcean droplet ID `553572439` for `doctl`
- **DigitalOcean web console: change the login user to `saadiq`.** It defaults to `root`, which sshd refuses (`ROOT LOGIN REFUSED` from a DO address in `journalctl -u ssh`), so the console just fails to connect. The console is SSH to the public IP via droplet-agent, so it dies with public port 22. The VNC Recovery Console is the only path that survives that, and it needs `saadiq`'s password.
- **Tailscale**: the droplet is `ghost` on the tailnet (`ssh ghost` resolves via MagicDNS), tagged `tag:server` since 2026-10-27. The tailnet policy grants member devices → `tag:server` and nothing from it, so a compromised droplet cannot open connections to the Macs. Tailscale SSH is off; plain sshd serves both paths. CI deploys use the public IP (`deploy.yml`), so public 22 must stay open while that is true.
- **sshd hardening** (2026-10-27): `/etc/ssh/sshd_config.d/10-hardening.conf` sets `AllowUsers saadiq`, `X11Forwarding no`, `MaxAuthTries 3` on top of keys-only and root login off. `saadiq`'s keys: nox, proof, `github-actions-deploy@saadiq.xyz` (CI only), plus the console's short-lived `dotty_ssh` key. The Termius key was removed 2026-10-27 (unused here; it's for reaching nox), backup at `~/.ssh/authorized_keys.bak-2026-10-27`. After any sshd change, run `sudo sshd -t` before reloading, then test both `ssh ghost` and `ssh saadiq@167.71.169.225`.
- **OS**: Ubuntu 26.04.1 LTS since 2026-10-08 (22.04 → 24.04 on 2026-02-24, 24.04 → 26.04 on 2026-10-08). `sudo` is `sudo-rs` (classic sudo is still installed as `sudo.ws`), MySQL is 8.4, nginx 1.28.
- **Ghost DB user** `ghost-908`@`127.0.0.1` authenticates with `caching_sha2_password`. MySQL 8.4 disables `mysql_native_password` by default, so never recreate the user with the old plugin. Admin access without the root password: `sudo mysql --defaults-file=/etc/mysql/debian.cnf`.
- **Memory tuning** (2026-10-09). With MySQL 8.4 and kernel 7.0, idle MySQL and Ghost memory sat in swap (mysqld at 17MB resident and 526MB swapped), and a cold `/newsletter` took 5.3s. Three changes fixed it: `/etc/sysctl.d/60-swappiness.conf` (`vm.swappiness = 10`), `/etc/mysql/mysql.conf.d/zz-small-droplet.cnf` (`performance_schema = OFF`, `innodb_log_buffer_size = 16M`; the whole DB is ~15MB), and `/etc/systemd/journald.conf.d/50-size.conf` (`SystemMaxUse=500M`; the journal had reached 2.1G, and fail2ban's sshd jail reads it continuously). The unused `lxd`, `core20` and `core22` snaps from the base image are gone too.
- **Nginx config**: `/etc/nginx/sites-enabled/saadiq.xyz.conf`
- **Static site files**: `/var/www/saadiq.xyz/` (this repo's `dist/` output)
- **Ghost blog**: runs on `127.0.0.1:2368`, served at `/newsletter`
- **Ghost users**: `ghost-mgr` (UID 1000) owns the install and is the user for `ghost` CLI commands; `ghost` (UID 998) is the Node process user only. Run cli as: `cd /var/www/ghost && sudo -u ghost-mgr ghost <cmd>`. Running ghost-cli as `ghost` shows "No installed ghost instances found".
- **Ghost systemd unit**: `ghost_167-71-169-225.service` — use `sudo systemctl restart ghost_167-71-169-225.service` to apply config changes
- **Ghost themes**: `/var/www/ghost/content/themes/` (active theme: `journal-field-notes`; `journal-dark` is a stale fallback dir)
- **Ghost admin**: `https://saadiq.xyz/newsletter/ghost/`
- **Ghost mail config**: `/var/www/ghost/config.production.json` → `mail.from` sets the display name on **admin notification emails** (e.g. new free signup). Distinct from Site Title (general settings) and per-newsletter Sender Name. Restart Ghost after editing.

## Ghost upgrades

Stop Ghost before running `ghost update`. Running both at once OOM'd the droplet on 2026-05-13 (Ghost 6.32.0 → 6.38.0 attempt) — ghost-cli's pre-flight filesystem walk over `content/` combined with the running Ghost process exhausted memory and required a `doctl compute droplet-action power-cycle` to recover. Procedure:

**Swap backstop**: a 2G swapfile (`/swapfile`, fstab `/swapfile none swap sw 0 0`, default swappiness 60) was added 2026-05-13 right after that OOM. It gave the headroom that let the 6.38.0 → 6.44.1 upgrade run cleanly on 2026-06-07 (peak ~1.2Gi free + swap mostly idle), and 6.44.1 → 6.52.1 on 2026-07-11 (same profile: ~1.3Gi available with Ghost stopped, swap idle). 6.57.1 → 6.69.0 on 2026-10-13 had the same profile, with dependencies installed in 21s. 6.69.0 → 6.71.0 on 2026-10-18 too: `ghost doctor` passed clean (no theme chmod needed), dependencies installed in 5.4s, ~1.4Gi available with Ghost stopped. 6.71.0 → 6.72.0 on 2026-10-27 the same (pnpm 12.10.1 installed dependencies in 4.6s), run straight after a reboot with ~1.2Gi available and swap empty. 6.72.0 → 6.77.0 on 2026-11-17 the same: `ghost doctor` clean, pnpm 12.16.1 installed dependencies in 17.4s, ~1.2Gi available with Ghost stopped, again straight after a reboot. 6.77.0 raised the Node floor to `^22.23.5`, which arrived through the routine apt upgrade beforehand. 6.77.0 → 6.78.0 on 2026-11-26 the same: three theme images failed the permission check, pnpm 12.16.1 installed dependencies in 7.1s, ~1.1Gi available before stopping Ghost. 6.78.0 → 6.81.2 on 2026-12-09 the same, straight after a reboot onto kernel 7.0.0-48: three theme images failed the permission check again, pnpm 12.16.1 installed dependencies in 6.4s. 6.81.2 → 6.83.0 on 2026-12-19 the same: `ghost doctor` clean (no theme chmod needed), pnpm 12.27.0 installed dependencies in 10s, ~1.3Gi available with Ghost stopped. 6.83.0 raised the Node floor to `^22.24.0`, which arrived through the routine apt upgrade beforehand. The droplet only has 1.9Gi RAM, so the swap is the safety net — but **stopping Ghost first is still the primary safeguard**, not something the swap lets you skip. Verify with `swapon --show`; if it's ever missing, recreate before upgrading.

```bash
cd /var/www/ghost
sudo -u ghost-mgr ghost stop

# run the update DETACHED so a dropped SSH session can't kill it mid-flight
setsid nohup sudo -u ghost-mgr ghost update <version> </dev/null > /tmp/ghost-update.log 2>&1 &   # pin explicitly
# poll: pgrep -f "gho[s]t update"  (bracket avoids the pattern matching your own shell)
# poll from a SEPARATE ssh call: if the launch and the poll loop share one `ssh host '...'`
# script, that script's own command line contains "ghost update" and the loop never exits

sudo -u ghost-mgr ghost start   # MANDATORY — see below
```

**`ghost update` does NOT restart Ghost if you stopped it first.** Confirmed 2026-07-11. Since stopping first is required, the explicit `ghost start` is a **mandatory step, not a verification step** — skip it and Ghost stays down, nginx proxies to a dead upstream, and `/newsletter` 502s while the static Astro site keeps serving fine (so the site *looks* healthy). Always finish with `ghost start` and confirm `systemctl is-active ghost_167-71-169-225.service`.

**This applies when the update fails too.** `ghost update` runs its own pre-flight *after* you have stopped Ghost, and some of its checks are not in `ghost doctor`. On 2026-10-13 the pnpm version check failed mid-update and left Ghost stopped. Nothing had been changed, so `ghost start` brought 6.57.1 back. Check the global pnpm before stopping (see the npm section): Ghost 6.69.0 needs pnpm ≥ 11.10.0.

**Pin the version, don't take same-day releases.** Pass the version explicitly (`ghost update 6.52.1`). Let a release age a few days first — same reasoning as the ghost-cli pin below. pnpm's built-in 24h cooldown only covers the dependencies in Ghost's lockfile, not the choice of Ghost release.

**Check the Node engine requirement before starting.** `ghost update` hard-fails at the download step if Node is too old, *before* modifying anything — `Ghost v6.57.1 is not compatible with the current Node version. Your node version is 22.22.3, but Ghost v6.57.1 requires ^22.23.1` (hit 2026-08-15). Every 6.53+ release wanted `^22.23.1`, so there was no intermediate Ghost version that avoided the Node bump. Check first, and confirm the *currently installed* Ghost also accepts the new Node so a failed update still leaves a bootable install:

```bash
npm view ghost@<target> engines.node      # what the target needs
npm view ghost@<installed> engines.node   # rollback safety
sudo apt-get install -y nodejs=22.23.2-1nodesource1   # Node comes from deb.nodesource.com/node_22.x
```

A same-major Node bump (22.22 → 22.23) keeps the ABI, so Ghost's compiled native modules stay valid and no rebuild is needed.

**The NodeSource package silently removes the global npm pin.** It logs `Detected old npm client, removing` and installs its bundled npm over yours (11.16.0 → 10.9.8 on 2026-08-15). Re-pin explicitly after every Node bump — never `@latest`, since upstream npm is already on 12.x.

**Automation notes**: `saadiq` has **passwordless sudo to `ghost-mgr`**, so the whole upgrade is drivable over non-interactive SSH (`sudo -n -u ghost-mgr true` to confirm). Stopping Ghost first frees its ~900MB, which is what gives the native-module compiles headroom.

**Run `ghost doctor` before any `ghost stop` / `ghost restart`.** `ghost start` runs the same pre-flight checks and refuses to start on any failure, so a check that fails after `ghost stop` leaves `/newsletter` down. That happened on 2026-10-09. Two checks fail routinely:
- **Theme permissions**: see below.
- **Binary dependencies** after any Node patch bump, including one that arrives through a routine `apt-get upgrade`. ghost-cli compares the running Node version string against `node-version` in `/var/www/ghost/.ghost-cli`. If `node -p process.versions.modules` is unchanged (127 for all of Node 22), the compiled modules are still valid. Set that field to the running version (as `ghost-mgr`, preserving the file) instead of the suggested `ghost update <ver> --force` reinstall. A real Ghost update rewrites it anyway.

If Ghost is down because a check failed, `sudo systemctl start ghost_167-71-169-225.service` starts it without the checks.

**Theme file permissions fail the pre-flight most upgrades, and will keep doing so.** Deploying `journal-field-notes` leaves its assets mode `755`, and ghost-cli refuses to run until they are `664` (four files under `assets/` on 2026-08-15). ghost-cli prints a blanket `sudo find ./ ! -path "./versions/*" -type f -exec chmod 664 {} \;` — **chmod only the files it lists instead**, because the blanket form also widens `config.production.json` (holds mail credentials) to world-readable. The real fix is upstream in whatever deploys the theme setting the exec bit.

**Verify after upgrading** (systemd `active` is not enough — check it actually serves):

```bash
curl -s https://saadiq.xyz/newsletter/ | grep -o '<meta name="generator" content="[^"]*"'   # running version
curl -so /dev/null -w '%{http_code}\n' https://saadiq.xyz/newsletter/                        # expect 200
```

## Droplet OS updates — check for a pending reboot

`unattended-upgrades` is active and keeps **security** packages current by itself, but it cannot reboot. Kernel and glibc fixes therefore install and then sit **inactive** until someone restarts the box. Nothing in this runbook used to prompt for that, which is how the droplet reached **9 weeks 6 days uptime running a kernel 13 revisions behind** what was installed (6.8.0-124 vs 6.8.0-137) on 2026-08-15. Check on every visit:

```bash
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required.pkgs   # what is waiting
sudo needrestart -b | grep NEEDRESTART-K                               # KSTA 1 = current, 3 = reboot needed
apt list --upgradable                                                  # non-security -updates are NOT auto-applied
systemctl --failed --no-legend                                         # expect empty; see fail2ban below
```

Before rebooting, confirm it will come back — this box previously needed a power-cycle, and a bad nginx conf is the known way to strand it: `sudo nginx -t` passes, `ls /etc/nginx/sites-enabled/` holds only `.conf` files, `systemctl is-enabled nginx mysql ghost_167-71-169-225` are all `enabled`, and `/swapfile` is still in `/etc/fstab`. With those green, `sudo systemctl reboot` took ~30s on 2026-08-15 and again on 2026-10-08 (6.8.0-139 → 146), and every service came back unattended both times. On 2026-10-27 the reboot was for a systemd 259.5 → 259.9 update, which does *not* set `reboot-required` (needrestart only lists stale user sessions). Every service came back again, but `/newsletter` returned 502 for about 10s after SSH was up while Ghost booted. Poll for 200 before calling it broken.

Most remaining `-updates` packages are base-image cruft irrelevant to a headless droplet (qemu, plymouth, ovmf, alsa, firmware). Take them all, but **pass `--with-new-pkgs`**. A new kernel arrives as a new `linux-image-<ver>` package that the `linux-generic` metapackage depends on, and plain `apt-get upgrade` holds back any upgrade that needs a package not already installed, so the kernel quietly stays put. Run it detached like `ghost update`, with `NEEDRESTART_MODE=l` so needrestart lists stale services instead of restarting them mid-upgrade (the reboot handles them):

```bash
sudo setsid nohup env DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=l sh -c \
  "apt-get update && apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold --with-new-pkgs upgrade" \
  </dev/null > /tmp/apt-upgrade.log 2>&1 &
# poll: pgrep -f "apt-get -[y]"  (in a separate ssh call, same reason as above; hung on 2026-12-19)
```

`apparmor` sets `reboot-required` again afterwards, so upgrade *before* rebooting and one reboot covers both. A package still in `apt list --upgradable` afterwards that `apt-cache policy <pkg>` marks `(phased N%)` is an Ubuntu staged rollout, not a hold. It installs itself when this machine's turn comes (`open-iscsi` on 2026-10-08).

**Two third-party apt repos ride along: NodeSource (`nodejs`) and Tailscale.** A routine OS upgrade can therefore bump Node, and the NodeSource package strips the npm pin every time (22.23.2 → 22.23.3 reset npm to 10.9.9 on 2026-10-08, 22.23.3 → 22.23.4 did it again on 2026-10-27, and 22.23.4 → 22.23.5 again on 2026-11-17). Re-pin npm after any upgrade that touched `nodejs` (see the npm section below), set `node-version` in `.ghost-cli` to the new version so `ghost doctor` passes (see Ghost upgrades), and confirm the new Node still satisfies the installed Ghost's `engines.node`.

**Tailscale updates come from unattended-upgrades, not Tailscale's auto-update.** `tailscale update` (and the tailscaled auto-updater, which is on but inert) hard-codes `/etc/apt/sources.list.d/tailscale.list` and fails against the deb822 `tailscale.sources`, which left the droplet a release behind on 2026-10-27. `/etc/apt/apt.conf.d/51unattended-tailscale` adds `origin=Tailscale` to the allowed origins so the daily run installs it. For a manual upgrade, use apt **detached** (`sudo systemd-run --unit=ts-upgrade --collect env DEBIAN_FRONTEND=noninteractive apt-get install --only-upgrade -y tailscale`): the package restarts tailscaled, which drops an SSH session that came in over the tailnet.

## Ubuntu release upgrades

24.04 → 26.04 ran on 2026-10-08. The upgrader itself took 18 minutes (01:01 → 01:19 UTC), and `/newsletter` was down for 24 minutes in total. The order that worked:

1. **Fix anything the new MySQL would reject, on the old MySQL first.** 26.04 jumps MySQL 8.0 → 8.4, which disables `mysql_native_password`. The Ghost user was moved to `caching_sha2_password` beforehand with the same password, then Ghost was restarted to prove it reconnects. That makes the riskiest change reversible and tests it before the OS moves. Also grep `/etc/mysql/` for options 8.4 removed (`default_authentication_plugin`, `expire_logs_days` and similar); the stock config had none.
2. **Back up.** `mysqldump --defaults-file=/etc/mysql/debian.cnf --single-transaction --routines --triggers --databases ghost_production` into `/var/backups/ghost/`. Then take a powered-off DigitalOcean snapshot: `doctl compute droplet-action shutdown 553572439 --wait`, then `snapshot --snapshot-name … --wait`, then `power-on --wait`. The whole site was down for about 3.5 minutes. Delete the snapshot once the new release has proved itself.
3. **Stop Ghost, then upgrade detached and non-interactive:**
   ```bash
   sudo setsid nohup env RELEASE_UPGRADER_NO_SCREEN=1 UCF_FORCE_CONFFOLD=1 DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=l \
     do-release-upgrade -f DistUpgradeViewNonInteractive </dev/null > /var/tmp/release-upgrade.log 2>&1 &
   # progress: sudo tail /var/log/dist-upgrade/main.log ; running while pgrep -f "[r]esolute --mode=server"
   ```
   The non-interactive view answers **no** to every dpkg conffile prompt, so locally edited files are kept. `nginx.conf` (the `sites-enabled/*.conf` guard) was the only prompt.
4. **Re-enable the third-party repos, upgrade, reboot.** The upgrader disables every non-Ubuntu source. NodeSource gets `Enabled: no` added (delete the line; the `nodistro` suite needs no change). Tailscale was rewritten as a deb822 `tailscale.sources` pointing at `resolute`. **droplet-agent must stay a one-line `droplet-agent.list`** (`deb [signed-by=/usr/share/keyrings/droplet-agent-keyring.gpg] https://repos-droplet.digitalocean.com/apt/droplet-agent main main`). Its hourly `droplet-agent-update.service` hard-codes that filename and fails every run if the repo is in any other file. A deb822 conversion broke it on 2026-10-08. The repo had also been disabled since the February upgrade, which left the agent at 1.3.2 while 1.4.3 was out. Then run the usual pre-reboot checks and reboot.

**Two alarming moments that were transient:**
- **SSH refused connections for about 5 minutes** while `openssh-server` was being configured (port 22 is socket-activated). The site kept serving. If it does not return, the DigitalOcean web console works through droplet-agent (log in as `saadiq`, not the default `root`).
- **`sudo: command not found`** for a few minutes while `sudo` / `sudo-rs` sat unpacked but not configured. Both setuid binaries kept working by full path the whole time: `sudo.ws` and `/usr/lib/cargo/bin/sudo`.

**Leftovers, harmless:** `ubuntu.sources` now points at `archive.ubuntu.com` rather than DigitalOcean's mirror. `third-party.sources` holds the old noble mirror entries, disabled. Pre-upgrade copies of every sources file are in `/var/backups/apt-sources-2026-10-08/`.

**Obsolete conffiles survive the upgrade and can break things.** The non-interactive upgrader keeps every conffile, including ones dpkg now marks `obsolete`. On 26.04, `cloud-init` became a transitional package and its logrotate entry moved to `cloud-init-base`, but the old `/etc/logrotate.d/cloud-init` stayed. Two files claiming `/var/log/cloud-init*.log` made `logrotate.service` exit 1 every night from 2026-10-10. Other logs still rotated, but the unit showed failed. Fixed 2026-10-13 by moving the identical old file to `/var/backups/logrotate/`. The risk is a *renamed* conffile in a directory that gets loaded wholesale (`logrotate.d/`, `rsyslog.d/`, `profile.d/`). Most of the ~90 `obsolete` entries `dpkg-query -W -f='${Conffiles}\n'` lists are files that moved between packages at the same path, which is harmless. `systemctl --failed` is what surfaced this one.

**Post-upgrade cleanup traps.** Both of these caused outages on 2026-10-09:
- **Never purge the old `mysql-server-8.0` leftover (`rc` state).** Its postrm shares the `mysql.service` unit name with 8.4. Purging it stops MySQL, **disables** the unit, and deletes `/var/log/mysql`. MySQL then refuses to start (`Could not open file '/var/log/mysql/error.log'`). Recovery: `sudo install -d -m 2750 -o mysql -g adm /var/log/mysql && sudo systemctl enable --now mysql`, then restart Ghost. The data directory was untouched. Exclude it from any blanket `apt purge ~c`, or skip purging `rc` packages entirely, since they only hold config files.
- **Never hand-delete `/lib/modules/<ver>` dirs, and never check their ownership with `dpkg -S /lib/...`.** On 26.04, dpkg registers module files under `/usr/lib/modules/`, so `dpkg -S /lib/modules/<running kernel>` reports "no path found" and the directory looks orphaned. Deleting it removed every module for the running kernel. The fix was `apt-get install --reinstall` on every `linux-*<ver>*` package, which also regenerates the initramfs. Let `apt autoremove` remove old kernels.

## fail2ban: check it is actually running

fail2ban failed on every boot from at least 2026-04-22 (the oldest log) to 2026-10-08, and nothing flagged it. Two custom jails in `/etc/fail2ban/jail.d/ghost.conf` (`ghost-auth`, `ghost-ratelimit`) used failregexes with no `<HOST>` group. fail2ban rejects that with `RegexException: No failure-id group`, and **one bad jail aborts the whole server**, so the stock `sshd` jail was down with them. SSH itself was never exposed: keys only, root login off, and ufw `LIMIT` on 22.

**`fail2ban-client -t` passed the entire time.** The config test does not compile the jails' regexes, so the error only appears when the server starts. Check the running server instead:

```bash
systemctl is-active fail2ban
sudo fail2ban-client status                      # expect "Jail list: sshd"
sudo grep -E "ERROR|NOK" /var/log/fail2ban.log*  # current file can be empty after rotation
```

Fixed 2026-10-08 by setting both Ghost jails to `enabled = false` (original kept at `/var/backups/fail2ban/ghost.conf.2026-10-08`), leaving `sshd` as the only jail. The Ghost jails were broken a second way too: `jail.d/defaults-debian.conf` sets `backend = systemd` in `[DEFAULT]`, so their `logpath` was ignored and they would have read the journal rather than Ghost's log files. Rebuilding them needs a `<HOST>` group in each `filter.d/` regex, a per-jail `backend = auto` so `logpath` applies, and confirming that Ghost's JSON logs carry the real client IP behind nginx (not yet checked). Until then, the Tor-exit block below is what stops signup abuse, not fail2ban.

## npm supply-chain hardening

The box pulls from the npm registry in only two spots, so the surface is narrow — but kept deliberately conservative given the 2026 self-propagating worm wave (Shai-Hulud/Miasma; "Phantom Gyp" executes via `binding.gyp` during native builds, so blanket `ignore-scripts` is *not* a fix — and Ghost needs those builds: sqlite3, sharp, re2, dtrace-provider compile during every `ghost update`).

- **Ghost's own deps** install via `pnpm` against a committed `pnpm-lock.yaml` (versions pinned). The global pnpm switches itself to the version in Ghost's `packageManager` field, which carries a sha512, so the pnpm that runs the install is hash-pinned by Ghost. Lowest-risk path.
- **Global pnpm** is pinned like ghost-cli: currently **11.29.1** (`latest-11` tag, installed 2026-12-19; published 2026-12-10). Ghost 6.69.0 pins pnpm 12, and ghost-cli refuses to update with a global pnpm older than 11.10.0 (`pnpm v10.33.0 is too old to install the pnpm version Ghost v6.69.0 requires`). ghost-cli suggests `npm install -g pnpm@latest`. Pin a version instead: `sudo npm install -g pnpm@<ver>`. **Stay on the pnpm 11 line for the global.** pnpm 12 is a native binary whose `preinstall`/`postinstall` scripts swap in the platform executable, and npm's `allow-scripts` gate blocks them. Without those scripts the placeholder falls back to finding or downloading the binary at run time. pnpm 11 is plain JS with no install scripts and no dependencies, and it fetches Ghost's hash-pinned pnpm 12 by itself.
- **pnpm cooldown**: pnpm 11+ has a **built-in 24h `minimumReleaseAge` default**, and a frozen-lockfile install re-checks every lockfile entry against it before fetching. So `ghost update` is covered without any config. The old `minimum-release-age=1440` line in `/home/ghost-mgr/.npmrc` only worked on pnpm 10. pnpm 11 ignores non-auth settings in `.npmrc` (`pnpm config get minimumReleaseAge` reports `undefined` with only that file present, verified 2026-10-13), so the line has done nothing since pnpm 11 took over the Ghost install. Setting the value explicitly in the global `config.yaml` also switches pnpm to strict mode, which aborts on immature picks. Leave it at the default.
- **ghost-cli updates**: do **not** use `@latest`. Pin a specific, already-published-for-a-few-days version and run as root only when deliberately updating:
  ```bash
  npm install -g ghost-cli@1.34.0   # pin the version; let a new release age a few days first
  ```
  Currently **1.35.1** (installed 2026-12-19; published 2026-12-09, so 10 days aged; wants `^22.13.0 || ^24.0.0 || ^26.0.0`). Its chmod suggestion now also excludes `./.pnpm-store/*`, but still widens `config.production.json`. 1.32.5 (installed 2026-09-20) picked up **1.31.0's fix for "nginx failing to start when ap.ghost.org is unresolvable"** — the exact failure that took the site down twice — though that bug lives in ghost-cli's *generated* nginx config, and `saadiq.xyz.conf` is hand-managed and already carried the resolver fix, so nothing in the live config changed. Skip the `next` dist-tag; it carries betas (`1.33.0-beta.0` at the time). Check `npm view ghost-cli@<target> engines.node` first — 1.34.0 wants `^22.13.0 || ^24.0.0`.
- **npm itself** is pinned-bumped the same way (`npm install -g npm@<ver>`), currently 11.16.0. Its `allow-scripts` gate is load-bearing: it blocked the same `yarn@1.22.22` preinstall script during every ghost-cli install (2026-08-15, 2026-09-20, 2026-10-27). Leave it blocked — do not run `npm approve-scripts`. Ignore npm's upgrade notice: upstream is on 12.x and the pin stays at 11.16.0. Re-pin after any Node bump (see above).
- The **Astro site never builds on the droplet** — the server just receives static `dist/` over rsync. Builds run in GitHub Actions on every push to `main` (and on the dev machine for local work), so that supply chain lives in CI and the dev machine. The droplet's SSH deploy key exists in **two** places: the dev machine and the repo's `SSH_PRIVATE_KEY` Actions secret — GitHub repo/secrets access is a crown jewel accordingly.

## Routing (nginx)

- `https://saadiq.xyz/*` — serves Astro static files from `/var/www/saadiq.xyz/`
- `https://saadiq.xyz/newsletter/*` — proxies to Ghost
- `/content`, `/members` — rewritten to `/newsletter/` prefix and proxied to Ghost
- Unknown paths fall through to Ghost via `@ghost_redirect`

### Never hand-edit the live conf in place; the include is `*.conf`-scoped

**Edit nginx configs via a backup location *outside* the include dir — never with `sed -i.bak …` on a file inside `sites-enabled/`.** `sed -i.SUFFIX` writes its backup *next to* the edited file, so editing `sites-enabled/saadiq.xyz.conf` in place drops `saadiq.xyz.conf.bak.<date>` right into the include dir, where nginx loads it as live config.

This caused two outages. Both Apr 4 and Apr 13 ActivityPub edits were done in place (`sed -i.bak.$(date +%Y%m%d%H%M%S)`), leaving two `.bak` files in `sites-enabled/` that still contained the *old* bare `proxy_pass https://ap.ghost.org;` (resolves DNS at config-parse time). On **2026-06-10** a routine acme.sh/certbot reload hit a transient DNS hiccup → `[emerg] host not found in upstream "ap.ghost.org"` → `nginx -t` failed → nginx **stopped and stayed down** (ports 80/443 refused; SSH/ping fine, so the droplet *looked* up). Same failure had already happened **2026-04-10**.

**Hardened 2026-06-10:** the include is now `include /etc/nginx/sites-enabled/*.conf;` (was `/*`), so any stray `.bak`/`.save`/`.orig`/swapfile in that dir is ignored and can't break `nginx -t`. Old backups live in `/etc/nginx/disabled-backups/`. Recovery if it ever recurs (move non-conf cruft out, retest, start):

```bash
sudo mv /etc/nginx/sites-enabled/*.bak.* /etc/nginx/disabled-backups/ 2>/dev/null
sudo nginx -t && sudo systemctl start nginx
```

The **active** `saadiq.xyz.conf` does the ActivityPub proxy right — `resolver 127.0.0.53 valid=300s;` + `set $ap_ghost https://ap.ghost.org; proxy_pass $ap_ghost;`. A variable in `proxy_pass` defers DNS to request-time via the resolver, so a momentary DNS failure can't break `nginx -t`. Keep that pattern; never reintroduce a bare `proxy_pass https://ap.ghost.org;`.

### Tor exits are blocked on the newsletter magic-link endpoint

Added 2026-08-26 after an automated signup campaign: 46 `send-magic-link` POSTs in
three days, each from a different Tor exit, which produced 6 confirmed spam members
(deleted; backup at `/home/ghost-mgr/member-spam-backup-2026-08-26.sql`). 41 of the
43 distinct POST source IPs were Tor exits; the only two that were not are the two
genuine signups in the same logs, so the separation is clean.

The tell in the access log is a **User-Agent whose value is literally wrapped in
quote characters**, which nginx renders as `\x22Mozilla/5.0 ... Chrome/142.0.0.0
Safari/537.36\x22`. No browser sends that. Real signups have an unquoted UA. The
bot drives a real headless browser, fetching `member-attribution.min.js`, the
Content API call, and `integrity-token` before POSTing, so honeypots and
`ignore-scripts`-style tricks do not catch it and per-IP rate limiting is useless
(nearly every POST is a fresh exit).

How it is wired:

- `geo $tor_exit` in `saadiq.xyz.conf` includes `/etc/nginx/snippets/tor-exits.conf`.
  **`snippets/` is not wildcard-included**, unlike `sites-enabled/`, so a stray file
  there cannot break `nginx -t`.
- A `map` on `"$tor_exit$request_method$request_uri"` sets `$deny_tor_signup`, and
  `location /newsletter` and `location /members` each open with
  `if ($deny_tor_signup) { return 403; }`. **Only POSTs to the magic-link path are
  gated** — Tor readers keep full access to the site, the archive, RSS, and Portal
  browsing. Both paths are covered because `/members/...` is a legacy alias that
  rewrites into `/newsletter/members/...`.
- `/usr/local/sbin/update-tor-exits.sh` refreshes the list from
  `https://check.torproject.org/torbulkexitlist` (~1400 entries). It refuses any
  download containing a non-address line or fewer than 500 entries, keeps the prior
  copy at `/var/backups/nginx/tor-exits.conf.prev`, and **rolls back and re-runs
  `nginx -t` if the new list would fail the config test**, because a bad config here
  takes the whole site down.
- `update-tor-exits.timer` runs it daily (`OnCalendar=daily`, 1h jitter,
  `Persistent=true`). The list goes stale fast, so if the timer is ever disabled the
  block quietly decays. Check with `systemctl list-timers update-tor-exits.timer`.

To verify the block end to end without waiting for an attacker, append `127.0.0.1 1;`
to the snippet, reload, and curl through `--resolve saadiq.xyz:443:127.0.0.1`: the
magic-link POST should give 403 while `/`, `/newsletter/`, and
`/newsletter/members/api/member/` still answer 200/204. Always restore the snippet
afterwards (re-running the update script regenerates it clean).

The site's own signup form also carries a honeypot field (`NewsletterSignup.astro`),
but that is a floor, not the control — this bot targets `input[type=email]` directly
and never touches it.

### llms.txt discovery headers are rewritten in nginx (subdirectory workaround)

Ghost's `core/frontend/web/middleware/llms-discovery.js` **hardcodes root-relative** discovery paths — `Link: </llms.txt>` and `X-Llms-Txt: /llms.txt` — with no subdirectory awareness. Ghost lives at `/newsletter`, so the advertised path resolved to this repo's own `public/llms.txt` (the consulting index) and crawlers never reached the archive; `/llms-full.txt` at root was a 404. Since 2026-08-15 the `location /newsletter` block does `proxy_hide_header` on both headers and re-adds the corrected `/newsletter/` paths. Verified safe: those are the *only* `Link` headers Ghost emits under `/newsletter` (admin, Content API, and members endpoints send none).

**Remove the workaround once Ghost fixes this upstream** — `proxy_hide_header` would otherwise keep masking their corrected header indefinitely. Harmless while the replacement value is right, but it is a silent override. Still needed as of 6.83.0 (2026-12-19): Ghost on `127.0.0.1:2368` still sends `Link: </llms.txt>`. Reported upstream as TryGhost/Ghost#34013 (fix PR #34014, which also fixes the llms.txt intro, `.md` example and llms-full.txt footer paths); once it ships in a release, remove the workaround. Re-check after each upgrade with `curl -sI -H "Host: saadiq.xyz" -H "X-Forwarded-Proto: https" http://127.0.0.1:2368/newsletter/ | grep -iE '^(link|x-llms-txt):'`.

The feature itself is the Ghost setting `llms_enabled` (**Settings → General → Meta data**, "Enable structured data for LLMs and AI search engines"). It ships **off for sites predating the 6.46 grandfather migration**, which is why it needed enabling by hand despite the code being present since 6.46. It serves `/newsletter/llms.txt`, `/newsletter/llms-full.txt`, and a `.md` variant of every post. Members-only posts are correctly gated: `.md` returns 403 and `llms-full.txt` carries title/excerpt only. `public/llms.txt` links both Ghost indexes so root-level discovery works from either entry point.
