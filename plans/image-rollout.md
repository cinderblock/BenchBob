# Rolling a new golden image out to the machines on it

Status: **done.** Rollouts and the DHCP time zone are deployed (BootBob `213c7d0`, since 3:51 PM PST
2026-11-04), `time_zone` is empty so the network's zone (`America/Los_Angeles`, option 101) is used,
the real Pi test passed, and the test leftovers are gone. Parent plan: `plans/pxe-netboot.md`.

## Goal

From the host, on a schedule, move the machines that share a golden image onto a new version of
it, and be able to move them back. Approved by the user 2026-11-01 as a separate thread from TRIM.

Only for "cattle": machines whose state lives outside the root (a data disk, NFS). Plain disks
such as `desky.img` are pets and stay out; desky updates itself (`pxe-netboot.md`, "Updates on
desky").

## Environment / context

| Thing | Value |
| --- | --- |
| BootBob | `~/git/Personal Projects/BootBob`, public, so nothing private goes in it. Work is in the worktree `~/git/Personal Projects/BootBob-rollout`, branch `rollout` |
| Deploys | A master push publishes to GHCR; Renovate bumps both pins (steamboat, uberfall) and they restart. **So master is a deploy.** Never edit pins |
| Live on 2026-11-01 (read from the API) | Images `desky` (plain), `debian-trixie-rpi`, `debian-trixie-amd64` (both copy-on-write, on uberfall). Machines: desky on `desky`, two others only "seen". **Nothing shares a base today** |
| Test host | sentinel: Docker, 8+ cores, `~/bootbob-vmtest`. Throwaway privileged containers change nothing on the host |
| Local builds | `~/.srm/bin/srmctl run --slots 4 --low --label ... -- cargo ...` |

## How it works

**A track** is a named series of versions of one golden image. **A version** is an ordinary
BootBob image over its own immutable, dated disk file, e.g. `debian-trixie-rpi-arm64-20261108.img`.
A track points at one version as `current`.

**A machine follows a track** by opting in: its assignment gets `track: "<id>"`. The assignment's
`image` is still a plain version, which is the key simplification: `resolve`, TFTP, iPXE, NBD and
the store check need no change. They only ever see an ordinary assignment to an ordinary image.

**Moving a machine** means changing `assignment.image` to the new version and having the machine
reboot. It boots the new disk, and since overlays are named after their disk, it gets a new
overlay by itself. **The rollout never resets or deletes an overlay.** The old one stays exactly
as it was, so going back is the same operation in reverse, and the machine gets its state back.

**The host decides, the machine obeys.** A timer in the image asks `GET /boot/rollout?mac=…` every
2 minutes, saying its systemd state and whether it's busy (someone logged in, apt running, or an
optional `/etc/bootbob/busy` hook). The answer is the word `stay` or `reboot`. Any error means
stay. So the schedule, the ordering and the health check all live on the host.

**One machine at a time, stop at the first failure.** Every 30 s, for each track:

1. A machine in flight finishes first. It's done once it has booted the target and then reported
   `running`. A machine that reports busy before rebooting goes back on its old assignment and
   stays in the queue. One that never reboots (10 min) goes back and waits for the next window.
2. **A machine that boots but isn't healthy in 15 min halts the track.** Its assignment goes back,
   and if it's still answering, it's told to reboot onto its old version. If it isn't, it needs a
   person, and the log says so.
3. Inside the window (default 05:00 for 60 min in the configured time zone), or after "Run now", if
   nothing's in flight and the track isn't halted, it checks the target's boot files can be read
   (so no machine reboots into a dead store, or a download that isn't there yet) and starts the
   next idle machine. A machine that hasn't reported for 30 min isn't waited on: its assignment
   moves, and it gets the new version whenever it next boots.

**Publishing:** upload the dated disk, then `POST /api/tracks/{id}/versions {"source": …}`, which
copies the current version's definition onto the new disk. It's refused unless the disk's boot
files can be read. That makes it `current`; the next window does the rest.

**Rollback:** `POST /api/tracks/{id}/release {"image": <older version>, "now": true}`.

## Decisions already made (don't re-ask)

- Rollouts are for cattle only. A shared base can't change under an overlay (`35b9f4b`).
- Phase 3 (the controller) needs its own go-ahead, and isn't built here.
- `rpi-eeprom-update` stays on in golden images, as `51b22f2` set it (user, 2026-11-02: "I don't mind
  updates that nominally don't break things"). An earlier note here called masking it the user's rule.
  It never was: it came from the TRIM thread's brief, and that thread has corrected it.
- Decided here, smallest useful version:
  - **A track only takes copy-on-write versions with one disk source**, whose command line uses
    `{disk}` and `{bootbob}`. A plain disk can't get on one, so pets are excluded by construction.
  - **Opt-in per machine.** Following a track is what says "this root is disposable". Nothing else
    does: a machine merely assigned a version never moves.
  - **Nothing is deleted automatically.** Old versions and their overlays stay until a person
    deletes them, because deleting one is what loses state. A version can't be deleted while it's
    current, or any machine runs it, is assigned it, or may be sent back to it.
  - **One window, in settings**, not per track. One machine at a time needs no batch size.
  - **A person publishes.** CI builds dated images, and nothing adopts one by itself. Automatic
    adoption (BootBob watching a feed) is a good next step, but it would ship every CI build
    unreviewed, and the user hasn't asked for that.
  - **The machine reports its own MAC**, the same trust as `/boot/ipxe?mac=`: LAN only, no auth. A
    liar on the LAN can report busy or healthy for another machine, which could delay or wrongly
    pass a rollout. It can't reboot anything or reach another machine's disk.
  - **Shell + curl agent, not a Rust binary.** Under 40 lines, and systemd already gives a timer.
  - **`jiff` for "5 AM local"**: pure Rust with a bundled time zone database, so DST is right and the
    container needs no tzdata.

## Where this stops short of Phase 3

- **BootBob can't reboot anything.** A machine reboots only if its own timer is alive. A wedged
  machine stays wedged until someone power-cycles it (its assignment is already back on the old
  version, so that's all it needs).
- **Health means systemd's opinion of itself.** A service that fails marks the machine `degraded`,
  which is a failure here. Nothing looks inside the service.
- **No classes**, no power control, no screen, no way to see a machine that never reached userland
  beyond the boot log.

## Limits of the smallest version

- A new version is a fresh root: new SSH host keys and machine-id (`bootbob-first-boot`). That's what
  cattle means, but `known_hosts` will notice. Stable identity across versions isn't built.
- The image has no credentials, so keys are added to a copy before upload, as today
  (`mcopy` of `authorized_keys`). That's a reason publishing stays a person's job.
- Returning to a version resumes its old overlay rather than starting fresh. Reset it by hand first
  if that's not wanted. The rollout won't.

## Plan / steps

1. [x] Backend: `track` on assignments, `Track` table, `{disk}`/`{bootbob}` for Pis, rollout engine,
   `/boot/rollout`, tracks API, settings. Unit tests for every branch above.
2. [x] Machine side: `tools/machine/`, baked into both golden images. `curl` added.
3. [x] `rpi-eeprom-update` masked in the Pi golden image, checked by `test-pi-golden.sh`. **Undone**:
   master still has the mask (`981e83e`), and BootBob branch `dhcp-time-zone` restores `51b22f2`.
4. [x] Web UI: Rollouts tab, follow a track from a machine. Typecheck and build pass; **not looked at
   in a browser**.
5. [x] CI: dated images, weekly, PC image built too (`pc-golden.yml`).
6. [x] `tools/test-rollout.sh`: real VMs on a private bridge, real agent, real reboots, real
   rollback. Passed on sentinel in a throwaway container.
7. [x] README, BootBob ISSUES.
8. [x] Branch CI on `89eefbf`: success on every job, conclusions read from the runs. CI 41357709779
   (`publish` skipped, as it should be off master), PC golden 41357708246, which ran a real rollout on
   GitHub's runner, Pi golden 41357712636, which checked the EEPROM mask in an arm64 VM.
9. [x] `rollout` taken out of `pc-golden.yml`'s push branches again (the only change since).
10. [x] Merged: master `f80a805`, a fast-forward (user yes, 2026-11-01), then `7091b0f`, a test-only
    fix. CI on `7091b0f` success on every job, `publish` included (41365972494), and PC golden success,
    a real rollout on GitHub's runner (41365972479). Pi golden success on `f80a805` (41362729264).
    desky was the only NBD root, running `bootbob-nbd-client`.
11. [x] Deployed: Renovate bumped both pins to BootBob `9be2b1a` at 1:03 AM PST (09:03Z) on 2026-11-03,
    after skipping 2026-11-02's run. That's `7091b0f` plus the PXE thread's Pi OS Lite golden image.
    `/api/tracks` answers `application/json` (`[]`, no tracks yet).
12. [x] `time_zone` set to `America/Los_Angeles` through `PUT /api/settings`, 10:31 AM PST (18:31Z)
    2026-11-03, read back. `dhcp-time-zone` isn't deployed, so it had to be set by hand. Once it is, set
    it back to empty.
13. [x] **The real Pi test passed on desky, 7:37–8:22 PM PST 2026-11-03 (03:37–04:22Z 11-04).** The
    user said "watch the other thread and continue when you can"; the TRIM thread had put desky back on
    image `desky` and was idle. CI's `debian-trixie-rpi-arm64-20261101` (BootBob `f80a805`) with keys
    added, uploaded as `pi-rollout-1/2/3.img`, a track `pi-test`, settings unchanged.
    - v1 booted, but reported **"degraded"**: `ip=dhcp` makes systemd-network-generator write
      `/run/systemd/network/71-default.network`, matching every link; wlan0 never gets a carrier, so
      `systemd-networkd-wait-online` timed out. Fixed live (`ln -s /dev/null
      /etc/systemd/network/71-default.network`): "running". Fix in BootBob `213c7d0` on the branch.
    - v3 (v1 plus that fix) published, Run now: desky rebooted itself at its next check-in, came up on
      a fresh root (a file written on v1 gone), "Now on pi-rollout-3, healthy" in about 3 minutes.
    - v2 (unfixed) published, Run now: it booted, said "degraded", and at 8:10 PM PST the track halted
      ("said "degraded" after 15 min"); desky took itself back to v3, healthy at 8:14 PM PST.
    - Back on image `desky` by hand: root rw, "running", BenchBob active. Track, images and disks
      deleted; the TRIM thread's Pi OS overlay (6 GB) untouched. `GET /api/tracks/{id}` isn't a route
      (the web app answers); use `GET /api/tracks`.
14. [x] `dhcp-time-zone` merged (user, 2026-11-04: "merge as you like"), a fast-forward to `213c7d0` at
    3:33 PM PST (23:33Z) after CI and the Pi golden build passed on the branch. Renovate bumped both pins
    to it by 3:51 PM PST (23:51Z). Master's CI, Pi and PC golden builds all passed.
15. [x] 10:30 AM PST (18:30Z) 2026-11-05: `time_zone` set back to empty; `network_time_zone` is
    `America/Los_Angeles` and the doctor says "time-zone ok: America/Los_Angeles, over DHCP option
    101." Worktree `BootBob-rollout`, branch `dhcp-time-zone` (local and remote), sentinel's
    `~/bootbob-rollout` and its two Docker volumes removed. The next scheduled Pi golden build is
    Monday 2026-11-09 1:17 AM PST (09:17Z); master's own build of `213c7d0` already passed.

## Findings / gotchas

- A systemd timer's default `AccuracySec` is 1 minute, so the test's 15 s timer could run up to a
  minute late. That made the login check flaky: PC golden failed on master (run 41362729127, `FAIL: a
  login wasn't reported`) after passing on the branch and twice on sentinel. It's the test, not the
  rollout: every earlier step in that run passed. The test's drop-in now sets `AccuracySec=1s`.
- `A Pi that reboots quickly ignores a new assignment` (BootBob ISSUES, from another thread): a
  rollout tells a Pi to reboot well over 60 s after its last TFTP read. If it ever did hit, the move
  times out and the machine is put back.

- A rollout runs `rpi-eeprom-update` on every Pi that boots a version, one at a time, so a new EEPROM
  reaches the track's Pis in the same order. It only runs on boards that have an EEPROM, and it keeps
  the EEPROM's settings, `BOOT_ORDER` and `TFTP_IP` included. The health check doesn't look at it.
- `debian-trixie-rpi`'s command line names its export by hand. A copy onto a new disk would boot
  the old disk's root under the new disk's kernel. `{disk}` for Pis fixes that, and a track refuses
  a version without it.

- GHCR refuses a pull from sentinel (`error from registry: denied`). The VM test takes iPXE builds
  and the NBD client from BootBob's own `/files/` over HTTP instead (read-only).
- An empty `OnUnitActiveSec=` in a drop-in clears **every** timer in the section, `OnBootSec` too.
  The timer then sits `active (elapsed)`, `Trigger: n/a`, and never fires. That was the test's
  speed-up drop-in, not the shipped timer.
- The PC image had no logind (no `dbus`, no `libpam-systemd`), so "someone's logged in" could never
  fire there. Both added to `make-pc-golden.sh`, and the VM test checks a real session is reported.
- `tail` in a pipeline hides the exit code: one run looked fine with the VM step never started.
- A snapshot of an overlay taken while its machine runs changes before the machine leaves: a running
  system writes to its root up to shutdown. The check starts once it has left.
- A bare `wait` in `test-rollout.sh` waits for QEMU and BootBob too, so it hung. Wait for the pid.
- Killing `ssh sentinel` also ended the container running there, so a timed-out test left nothing.
- `~/bootbob-rollout` on sentinel and Docker volumes `bootbob-rollout-cargo` and
  `bootbob-rollout-target` were this thread's; removed 2026-11-05.

## Progress log

- [x] Read the plan, BootBob's code, live state (read-only). Design written.
- [x] Engine, API, UI, machine timer, golden image changes written. Unit tests: all pass on Linux in
      `rust:1` on sentinel (95 in `bootbob`). Clippy and Windows still to run.
- [x] VM test passed on sentinel, with an image built without keys, as CI's are.
- [x] All nine mutations caught, after adding one test. Windows and clippy clean.
- [x] Committed on branch `rollout` (`89eefbf`), CI success on all three workflows, merged to master.

## What's proven (2026-11-01)

`tools/test-rollout.sh`, about 12 minutes, on sentinel with KVM in a throwaway `debian:trixie`
container, private bridge, real `bootbob` binary, firmware netboot (SeaBIOS), a real
`make-pc-golden.sh` image with no key in it, real check-in timer (sped up to 15 s). Run in the
afternoon of 2026-11-01 PST:

| Check | Result |
| --- | --- |
| Published, window closed, 35 s | Nothing moved |
| "Run now" | One machine at a time; the second went after the first said healthy |
| The file machine 0 wrote on version 1 | Gone on version 2's fresh root |
| Machine 0's overlay of version 1, after it left | Byte for byte the same through machine 1's move |
| Rollback | Both moved back, and **machine 0's file was there again** |
| `/etc/bootbob/busy` printing | Reported; machine 1 went ahead; machine 0 took its turn once it stopped |
| An open SSH session | Reported as `login` |
| A version with a failing service | `degraded`, track halted after 3 min, machine took itself back, other machine never left |
| SHA-256 of every version's disk | Unchanged |

Unit tests: 96 in `bootbob`, all passing on Linux and Windows.
fmt and clippy clean. **Mutation-checked** on a private copy, all nine caught: busy machines
rebooting, two at once, a halted track moving, any report counting as healthy, a report from before
the reboot counting, a plain disk on a track, ignoring the window, no check that the disk is
readable, deleting a version still running. That last one wasn't caught at first, which is why
`the_version_a_machine_is_leaving_stays_until_it_has_left` exists.

**Not proven:**

- ~~A real Pi~~: proven on desky 2026-11-03 (step 13), including the shipped 2-minute timer, a
  self-reboot, a halt and a take-back.
- A machine on a **store**: the VMs' disks were local to BootBob. Nothing in the rollout is
  store-specific beyond the readable-disk check, which uses the same path as boot files.
- The daily window firing by itself on real machines. "Run now" drove the VM test; the window is
  unit-tested, including the morning the clocks changed.
- A catalogue-fetched version. `ready` goes through the same hold as a boot, tested only that far.
- The web UI in a browser.
- The hour-long failure paths on real machines: a machine that never reboots (unit-tested only).

## Steps for desky, once deployed (approved 2026-11-01)

The artifact is `debian-trixie-rpi-arm64-20261101` from run 41362729264, expires 2026-12-01. This
thread no longer resumes itself: the test needs desky back from the PXE thread first. desky is now on
image `desky-pios`, so "back on image `desky`" below means whatever image it's on when the test starts.

Only if idle: `who`, load, and no other thread `running` on it (`pxe-netboot.md`: a quiet machine
isn't proof). The golden image needs the new build, with keys added, uploaded twice under two names.
Follow a test track, boot it, publish the second, Run now, expect it to reboot itself. Then
`PUT` `{"image":"desky","once":false}` and reboot it from root's login, and confirm image `desky`,
root rw. `desky.img` isn't touched by any of this: it's a plain disk, and only its assignment changes.

## LAN-level settings (user, 2026-11-01: "we should have a LAN level setting")

What the network hands out today, read from real leases on sentinel and steamboat:

- **NTP: yes.** DHCP gives `NTP=10.255.0.9`, the Home Assistant Yellow, whose `chrony` add-on serves
  it (stratum 3, running). steamboat syncs from it. The UXG (`10.255.0.1`) and steamboat don't answer
  NTP. This is a live UniFi setting that **ops doesn't model**.
- **Time zone: not as far as anything shows.** The leases have no `TIMEZONE=`, but that's weak
  evidence: networkd only asks for option 101 with `UseTimezone=yes`, and a server sends it only when
  asked. The strong evidence is that `rest/dhcpoption` is empty on all six sites and no network has a
  custom option field.
- **The user recalls 101 being enabled once. Ops didn't remove it.** No commit in `unifi/` has ever
  mentioned `dhcpoption` or option 101, nothing calls that endpoint, and the only network write sends
  the whole live object back with just the boot fields changed (`netbootBody`), so it can't drop a
  field. Whether it ever existed can't be told: `stat/event` and `stat/admin` answer 404 here.
- Golden Pi images use networkd, which takes DHCP's NTP server, so they should use it with no change
  (check on desky's test). desky itself runs NetworkManager on an externally configured interface,
  so it ignores the option and uses `2.debian.pool.ntp.org`.

**What the gateway's APIs offer (read-only GETs, 2026-11-01 evening PST; UXG-Pro 5.1.26.33914,
Network 10.6.109, site `default`).** The ops API key works on both APIs:

| API | Time zone | NTP | Custom DHCP options |
| --- | --- | --- | --- |
| Integration v1, `/proxy/network/integration/v1/`, 44 paths, spec at `/proxy/network/api-docs/integration.json` | None | Per network, `dhcpConfiguration.ntpServerIpAddresses` | None. Only `option43Value`, `pxeConfiguration` |
| Older `/proxy/network/api/s/default/` | **`rest/setting` key `locale`: `timezone = America/Los_Angeles`**, also `stat/sysinfo` | `rest/networkconf` `dhcpd_ntp_enabled`, `dhcpd_ntp_1`. The gateway's own in `rest/setting` key `ntp` | `rest/dhcpoption` answers 200 with 0 items, so the object exists. **How a network attaches one is unknown**: no network has such a field, and the field can't be seen until one is set |

So the site already has a LAN-level time zone, it just isn't handed to clients. `/v2/.../dhcp-options`,
`/v2/.../dhcp/options` and `rest/dhcp_option` don't exist (404, 404, 400).

Ways to get it to BootBob, best first:

1. **DHCP option 101.** Standard, works for anything on the LAN, needs no UniFi knowledge in BootBob.
   Unproven: needs one custom option added on a quiet network (UI or API, needs a yes) and the JSON
   read back. Web sources say UniFi takes custom values through an option code, and one reports hex
   byte values, so string encoding needs checking. Clients only get 101 if they ask, so the doctor's
   probe and networkd (`UseTimezone=yes`) must request it.
2. **Ops-managed config.** A `time_zone` in `bootbob.toml`, with the value in ops. No new DHCP, but
   it's a second copy of the zone rather than one LAN setting.
3. **BootBob reads UniFi's API.** Rejected: it ties BootBob, a public project, to one router.

**Done (user yes for `TSL`, 2026-11-01 evening PST):** option 101 is live on `TSL`.

- `POST rest/dhcpoption` `{"name":"tzdb_timezone","code":"101","type":"text","signed":false}` made the
  site-level definition, `_id` `6ae8030eb6bda5fd0d234084`. That changes no network by itself.
- `PUT rest/networkconf/59e1a496e4b0f74756791b5f`: the live object plus
  `dhcpd_user_option_6ae8030eb6bda5fd0d234084 = America/Los_Angeles`. A diff against a snapshot showed
  that one field and nothing else. The field is named for the definition's **`_id`**:
  `dhcpd_user_option_tzdb_timezone` and `dhcpd_user_option_101` were refused with
  `api.err.InvalidDhcpUserOption`, which changed nothing. Found from the Network UI's own JavaScript
  (`/proxy/network/manage/react/js/`, prefix `dhcpd_user_option_`, codes 7-254, a few disallowed).
- Proved with a DISCOVER from sentinel's `enp12s0` (made-up MAC, never REQUEST) asking for 42, 100 and
  101: the offer from `10.255.0.1` carried `101: America/Los_Angeles` and `42: 10.255.0.9`. It sends
  no option 100, and nothing was defined for it.
- sentinel, steamboat, desky (root rw) and BootBob all answered afterwards.
- To undo: `PUT` the network without that field, then `DELETE rest/dhcpoption/<_id>`.

**In ops master (user yes, 2026-11-02):** `b3bd0c2`, rebased from `0a1b27b`. A `lan:` block
(`time_zone`, `ntp`) in `unifi/config/tomsawyerlabs.yaml`, with `derive-lan.ts` following `netboot:`.
164 tests pass. A push to master runs the real sync (`unifi.yml`, not a dry run), so the rebased
commit got a live dry run first: all sites in sync. It re-reads the network right before writing,
because `netboot:` writes the same object in the same run.

**Built, on a branch (user yes, 2026-11-02): BootBob reads the zone from the network.** BootBob branch
`dhcp-time-zone`, commits `3f40432`, `84d86bd` and `213c7d0` (the Wi-Fi fix, from the Pi test; the first two rebased onto master `9be2b1a` on 2026-11-03,
unchanged, were `552595a`, `b18c180`; master changed nothing under `backend/` since), in the worktree `~/git/Personal Projects/BootBob-rollout`. Not
pushed, and not on master, which would deploy it.

- An empty `time_zone` now means the network's zone, else UTC. A set value still wins.
- BootBob asks at startup and hourly with the same `DISCOVER` the network check sends, from one fixed
  made-up MAC, and the network check asks too and reports it. The last answer is saved, so a restart or
  a quiet DHCP server can't move the window to UTC.
- A zone that doesn't exist, or that two servers dispute, is ignored and the check warns: it would move
  the hour machines reboot.
- Proved on sentinel with a real BootBob in a container, on `enp12s0`, against the real gateway:
  `"network_time_zone":"America/Los_Angeles"` within 20 s, the check said `ok`, and straight after a
  restart it was still there. 99 tests in `bootbob` on Linux and Windows, fmt and clippy clean. The web
  UI typechecks and its tests pass, **but the new setting hasn't been seen in a browser.**
- Once it's deployed, `time_zone` should go back to empty, or the hand-set value keeps winning. A value
  saved from the `7091b0f` UI counts as set, including its default `UTC`.

**Left out on purpose:** `UseTimezone=yes` in golden images, logged in BootBob `ISSUES.md`. Rollouts
don't depend on it, since the window is the host's. networkd would need timedated, probably `polkit`
and `tzdata` too, untested, and the PC image has no networkd at all.

## Open questions for the user

None. (Merge approved 2026-11-04: "merge as you like".)

## Things not to do

- Don't reset or delete an overlay from the rollout, for any reason.
- Don't edit pins, and don't merge to master without a yes: it deploys.
- Don't put a plain-disk image on a track.
- Don't use desky for tests unless idle (`who`, load, recent thread activity), and leave it on image
  `desky`. `desky.img` is the only live copy of its root.
- Don't run VMs on the user's screen. Everything runs in a container on sentinel, or in CI.
