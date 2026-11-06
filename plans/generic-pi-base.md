# BootBob: generic Pi base packages

## Goal

Change BootBob's generic Pi golden image (`tools/make-pi-golden.sh`, Debian trixie built from
packages, not the Pi OS one) to the package and user list the user approved in the PXE netboot
thread (`plans/pxe-netboot.md`, "Decisions already made"). Split out of that thread on 2026-11-03.

## Environment / context

- Repo: `cinderblock/BootBob` (public: nothing private in it). Shared checkout
  `~/git/Personal Projects/BootBob` is other threads'; don't switch or reset it.
- This thread's worktree `~/git/Personal Projects/BootBob-generic` (branches `generic-pi-base`,
  then `pc-base-packages`) was removed once both were on master.
- Files: `tools/make-pi-golden.sh`, `tools/test-pi-golden.sh` (VM test), `README.md`.
  CI: `.github/workflows/pi-golden.yml` runs on master pushes, weekly, and `workflow_dispatch`
  (so a branch run is `gh workflow run pi-golden.yml --ref generic-pi-base`), on `ubuntu-24.04-arm`.
- The rollout thread's branch `dhcp-time-zone` (worktree `BootBob-rollout`) is **local only, not
  pushed** (`84d86bd` as of 2026-11-03, rebased from `b18c180`). It touches `make-pi-golden.sh`
  (the EEPROM mask block, lines ~150–153) and `test-pi-golden.sh` (the EEPROM check, line 80).
  Building on top of it would publish its unpushed commits when this branch is pushed, so this
  branch starts from `origin/master` and keeps away from those hunks. Whichever lands second
  rebases cleanly.

## Decisions already made (don't re-ask)

- `pi` is the main user. The boot partition's `authorized_keys` now goes to `pi` (not root).
  Keys only (password locked), sudo without a password.
- Add `wpasupplicant rsync curl git htop btop python3-venv build-essential avahi-daemon`.
- **No `cron`**: systemd timers. `--variant=important` pulls it in, so purge it after the
  bootstrap, with a simulated purge first that fails the build if anything else would go (as
  `make-pios-golden.sh` does).
- Pi tools and `raspberrypi-sys-mods` don't have to be in the base. (Existing Pi bits such as
  `rpi-eeprom` stay as they are: the EEPROM handling is the rollout thread's.)
- Merging to master is a deploy (GHCR, Renovate bumps pins on steamboat and uberfall): push to the
  branch only, show the user the result and CI, wait for a yes. Never edit pins.
- Don't touch desky, its assignment, `desky.img` or the `desky-pios` overlay.

## Plan / steps

1. [x] Read the PXE plan's decisions, the scripts, CI, and the rollout branch's state.
2. [x] Edit `make-pi-golden.sh`: packages, `sudo` + `libnss-myhostname` (needed for `pi`'s
   sudo, as in the Pi OS image), cron purge with check, `pi` user, first boot installs the keys
   for `pi`.
3. [x] Extend `test-pi-golden.sh`: log in as `pi`, packages present, no cron, avahi running.
4. [x] README (the tools table's `make-pi-golden.sh` entry).
5. [x] Push the branch, run `pi-golden.yml` on it (CI, arm64): green on `d54c8bc`,
   run https://github.com/cinderblock/BootBob/actions/runs/41769203815.
6. [x] Show the user; merged on their yes (Pi `2d44a8a`, PC `8f87b84`).

## Findings / gotchas

- `test-rollout.sh` and `test-trim.sh` log in as root, but use the PC image and write root's
  key themselves, so they're unaffected.
- mmdebstrap doesn't install Recommends, so `avahi-daemon` arrives without `libnss-mdns`
  (resolving other machines' `.local` names). User said yes 2026-11-04: added in `a50e29e`.
- Debian has no `gpio`/`i2c`/`spi` groups (Pi OS makes them with `raspberrypi-sys-mods`). `pi`
  gets the ones Debian has: adm dialout cdrom sudo audio video plugdev users input render.
  `netdev` left out (not sure Debian creates it without NetworkManager; it's for NM/connman).
- The cron purge runs with `--autoremove` in both the simulation and the real purge, so the check
  covers anything autoremove would take too.
- Test structure: `as_pi` (ssh as pi) and `vm` (as pi, then `sudo -n sh -c`, command sent as
  base64 so nested quoting can't break). Existing checks stay byte-identical, so the rollout
  branch's EEPROM line (80) doesn't conflict: `git merge-tree` of `b91d15b` with
  `dhcp-time-zone` is clean.
- No local Docker on this machine; builds only in CI (arm64 runner, native).

## Progress log

- [x] 2026-11-03: worktree and branch made.
- [x] 2026-11-03: `b91d15b` committed and pushed to `generic-pi-base`; CI run dispatched.
- [x] Run 41768394189 (7:41 PM PST, 03:41Z 11-04): build passed (cron purge check fine), VM booted
  in ~70 s, pi/groups/key/packages/venv+cc checks passed. Failed on the no-cron check: a test bug,
  `dpkg-query` prints `not-installed` for a purged package and `grep installed` matched it. Fixed
  in `d54c8bc` (`grep -x`).
- [x] Run 41769203815 on `d54c8bc`: **green** (7:55 PM PST, 03:55Z 11-04). Every check passed:
  pi login, groups, key to pi not root, the nine packages, venv and cc, no cron, avahi active, no
  failed units, NBD restart under writes. Artifact `debian-trixie-rpi-arm64-20261104`, 399 MiB.
  Restart writes went only "1 then 4", like the Pi OS test's slow rate right after `apt-get
  update`; it passes, so left as is.
- [x] 2026-11-04: user approved `libnss-mdns`; `a50e29e` adds it and a test (package installed,
  `mdns4_minimal` in nsswitch's hosts line).
- [x] Run 41933664383 on `a50e29e`: **green** (3:35 PM PST, 23:35Z 11-04), mdns4_minimal in nsswitch.
- [x] Master moved meanwhile: the rollout thread merged `dhcp-time-zone` (time zone, EEPROM updates
  on) and `213c7d0` (masks `71-default.network`, wired only). Merged `origin/master` into the branch
  (additive, no force push) as `2d44a8a`; no conflicts.
- [x] Run 41935053936 on `2d44a8a` (the combined tree): **green** (3:45 PM PST, 23:45Z 11-04). Master unchanged since.
- [x] 2026-11-05: user said yes; master fast-forwarded to `2d44a8a`. Master runs green: CI
  42137695329 (publishes the server image; Renovate takes the pins from there) and Pi golden
  42137695328. Branch `generic-pi-base` deleted (fully in master).
- [x] PC image: user said "same list, but root" (2026-11-05). Branch `pc-base-packages`, `8f87b84`:
  the packages incl. `libnss-mdns`, cron purged with the same check, root stays the login user.
  Checked by `test-rollout.sh` (packages, no cron, avahi active; its "running" health also
  proves no failed units). README entry updated.
- [x] PC CI run 42142160525 on `8f87b84`: **green** (5:30 PM PST, 01:30Z 11-06), base-package check and the whole rollout test passed. Master unchanged, so it fast-forwards.
- [x] 2026-11-05: user said ok; master fast-forwarded to `8f87b84`. Master runs green (5:57 PM PST,
  01:57Z 11-06): CI 42144397986 and PC golden 42144398019. Branch and worktree `BootBob-generic`
  removed. **Thread done.**

## What a merge to master does (checked 2026-11-04)

- `ci.yml` runs on every master push, no path filter, and its `publish` job pushes
  `ghcr.io/cinderblock/bootbob:<sha>` and `:latest`. None of this branch's files are in that
  image (the Dockerfile copies `backend/`, `web/`, `ipxe/`, the NBD hook and `tools/machine/`), so
  the server code is the same as `9be2b1a`'s. But it's a new tag, and Renovate bumps the pins in
  ops (`servers/steamboat/stacks/bootbob/pin.json`, `servers/uberfall/stacks/bootbob-store/pin.json`),
  so BootBob restarts on steamboat and the store restarts on uberfall.
- `pi-golden.yml` builds the new generic image as a CI artifact. Nothing adopts it by itself:
  no machine changes until someone uploads it to a store and makes or rolls an image onto it.
- desky runs the `desky` image (a Pi OS clone), not the generic base, so the image change doesn't
  reach it. The BootBob restart does serve it; desky's 1:04 AM hang came a minute after a Renovate
  deploy, but was later traced to what `desky-pios` serves, not the restart.

## Open questions for the user

1. ~~PC image same list?~~ Yes, but the user stays root (2026-11-05).
2. ~~`libnss-mdns`~~: yes (2026-11-04).
3. ~~Merge `generic-pi-base`?~~ Yes, merged 2026-11-05.
4. ~~Merge `pc-base-packages`?~~ Yes, merged 2026-11-05.

## Things not to do

- Don't base this branch on `dhcp-time-zone` (unpushed; pushing would publish it).
- Don't merge to master or touch pins without the user's yes.
