# velo5x0-bsp changelog

## 0.5.2 (2026-11-29)

Tested on hardware: one Edge 520 (ge2, 2026-11-29). In a 10-cycle test, every
link-up downshifted to 100 first, igb retried once, and the port came up at
1000/full each time.

- GE1/GE2: renegotiate once after a downshift to a 1000-capable partner (igb
  patch 202). Seen on a VeloCloud Edge 520 (ge2, 2026-11-29): after a port has
  been without link for 60 s or more, its Marvell 88E1514 downshifts to 100 on
  the first link attempt (in about 2.9 s), although the partner offers
  1000BASE-T full; `ethtool -r` afterwards gives 1000/full. Now, when igb logs
  "Link Speed was downgraded by SmartSpeed" on a GE port and PHY register 10
  bit 11 shows the partner can do 1000 full, igb soft-resets the PHY once
  (autonegotiation restarts; the PHY keeps its settings) and logs
  "vc: downshift with 1000-capable partner; renegotiating once". igb still
  logs "Link is Up 100 Mbps" briefly before the retry, so the carrier does
  come up at 100 for a moment (about 3 s here) before the link returns at
  1000. One retry per link-up: a per-adapter flag is
  set when the retry is issued and cleared only on a real link loss, by an
  interface down/reset, or after 20 s with no link. Downshift stays enabled,
  so a cable with only two working pairs still links at 100, after exactly one
  retry. The fan, the switch and the packaging are unchanged.

## 0.5.1 (2026-11-25)

Tested on hardware: one Edge 540 (Debian 13, kernel 6.12.118+velo5x0dsa1),
2026-11-25, 03:18-04:06 PST. Two drive-demand starts at 60 C, each held for
exactly 600 s at duty 69/255 (about 3900-4000 rpm) while the mSATA fell from
60 C to 43-44 C; it then took about 20 minutes to re-warm. No stall latch, no
fault. CPU demand was not exercised (CPU 23-40 C). Restarting the daemon drops
a hold in progress (documented below).

- Fan: a minimum run time. Each time drive demand turns on (also if the CPU
  already runs the fan), the fan holds at least `drive_min_duty` (69/255) for `drive_min_run_s` seconds (new key in
  `/etc/velo5x0-bsp/fan.conf`, default 600) before drive demand may release it,
  even if the hottest drive falls to the off threshold (55 C) sooner. This
  answers the 0.5.0 observation of 30-second bursts. `drive_min_run_s = 0`
  turns it off. The value must be 0 to 3600; anything else (negative, fractional
  negative, too large, not a number) is a configuration error: CRIT log line,
  ALERT file, fan at verified full duty, exit 3, and no restart loop (3 is now in
  the unit's `RestartPreventExitStatus`). CPU demand, the CPU fail-safes (a
  fail-safe always wins) and the stall latch are unaffected. The hold ends early
  only when no drive reports a temperature any more. The timer is not kept over
  a daemon restart. Each hold start and end is logged, and `state.json` gains
  `drive_hold_active`, `drive_hold_until` and `drive_hold_remaining_s`.
- Upgrading with an edited `fan.conf`: dpkg asks about the conffile, because the
  shipped file gained the key. Keeping your file is fine: a file without
  `drive_min_run_s` uses 600, so every upgraded box gets the 10-minute hold.

## 0.5.0 (2026-11-24)

Tested on hardware: one Edge 540 (Debian 13, kernel 6.12.118+velo5x0dsa1),
2026-11-24, 30-minute run. The mSATA drive temperature was read via drivetemp;
the fan switched on at 60 C at duty 69/255 (about 3900 rpm) and off at 55 C; the
drive peaked at 60.0 C; no stall latch; the CPU fail-safes were unaffected.
Observed: the fan runs in short bursts (about 30 s on, several minutes off)
because the drive warms slowly; a minimum on-time may come in a later release.

Spec v0.5 (VBSP-REQ-14, 14A to 14E, VBSP-DES-9).

- Fan: the duty written is max(CPU demand, drive demand). Drive demand from the
  hottest drive that reports a temperature: at or below 55 C none; from 60 C
  duty 69/255 (27 %); 65 C to 70 C linear 69 to 255; 70 C and above full. Once
  on, it stays at least 69 until the hottest drive is at or below 55 C.
  Thresholds are `drive_*` keys in `/etc/velo5x0-bsp/fan.conf` (defaults as
  above; `drive_min_duty` must exceed `stall_free_duty`).
- Drive temperatures come from the kernel `drivetemp` hwmon driver; the package
  ships a module-load entry (installed to `/etc/modules-load.d/` by postinst) and loads it in postinst.
  `smartctl` is used only when drivetemp exposes no drive and smartmontools is
  installed (bounded timeouts, at most once a minute). Sensors are rediscovered
  every poll, so a drive added later is used with no restart.
- No temperature-reporting drive: the fan behaves as in 0.4.0, with one info
  line "no drive temperature input". A drive read failure or a drive that
  disappears drops that drive, is logged once, and is not a fail-safe trigger.
  CPU sensor error and every other fail-safe are unchanged.
- State file `/run/velo5x0-fan/state.json` gains `drive_temp_c`, `drive_name`,
  `drive_source`, `drive_demand_active`, `drive_demand_on`, `drive_duty`, `drives`.
  `velo5x0-fan probe` shows `drive_source` and `drives_c`.
- Suggests smartmontools.
- Drive reads run on a separate thread (every 10 s), so a slow or hung drive
  never delays the control loop. A drive whose read hangs (no fresh reading for
  30 s, device still present) keeps its last drive demand until a fresh reading
  arrives or the device disappears (logged once); only an error return or the
  device disappearing drops its demand. smartctl is run with a hard bound on
  our wait and the child is killed on timeout. The drive input is evaluated after the CPU sensor-error branch,
  so the full-duty fail-safe write never waits on it.
- A drive that vanishes from the smartctl fallback (for example in standby) is
  logged at info level, not as a warning.
- A `drive_min_duty` not above `stall_free_duty` is raised to just above it with
  a warning, instead of refusing a valid 0.4 configuration.
- `drivetemp` is loaded at boot only on a kernel that has it (the package
  installs `/etc/modules-load.d/velo5x0-drivetemp.conf` in postinst after
  `modinfo drivetemp` succeeds).
- Log lines: "CPU demand off; drive demand holds duty N" when the CPU drops
  to off while a drive holds the fan; a drive that never reported is logged at
  info level; drive fields stay published in the state file during a CPU
  sensor error.

## 0.4.1

First public release (the former 0.4.0 plus a `velo5x0-check` DSA CPU-link
fix and `tests/onbox/`). See the 0.4.1 tag.

## 0.4.0

0.4.0 was not published; 0.4.1 is the first public release.
