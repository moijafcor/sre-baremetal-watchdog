# Changelog

## v0.2.1 - 2026-11-27

- **Fix:** HPE's fan redundancy sensor (`Fans`: "0 percent, Fully Redundant") was
  reported as a stopped fan (CRIT). Redundancy sensors are now judged by their state
  only and show it without the meaningless percent.
- **Fix:** the logged `inodes` reading took the status of its mount (a read-only mount
  logged "3% inodes used" as CRIT). It is now judged on its own thresholds.
- **New:** a mount whose device node is gone (disk dropped off the bus, e.g. a USB disk
  that re-enumerated as another `sdX`) is CRIT with "DEVICE /dev/X GONE".
- README: "Onboarding a host" walkthrough, troubleshooting for board sensors without a
  BMC threshold and for vanished mount devices; DL360 G6 / iLO 2 now tested with ipmitool.

## v0.2.0 - 2026-11-27

- **Readings log:** every run appends one JSON line to
  `/var/log/healthcheck/readings.jsonl` (when that directory exists and is writable):
  host, time, version, verdict, duration, and every reading with status, value, and
  where it applies a number, unit and thresholds (temperatures, watts, fan RPM / %,
  filesystem and inode %, SSD life, kernel error lines, ext4 error counts). Appended
  under `flock`; new files are `0640`. JSON is built in one awk pass (gawk and mawk
  give identical output).
- `--log FILE` / `HEALTHCHECK_LOG`, `--no-log`; multi-host mode passes both on.
- Each healthy fan is logged individually (the report still shows one summary line).

## v0.1.0 - 2026-11-27

First release as its own repository. History before this was in the ansible-playbooks
repo (`dovoticaansibleplaybooks/servers/alphadovotica/files/watchdogs.d/`), kept here.

- **Multi-vendor.** Tested on Dell PowerEdge R630 (iDRAC 8, PERC H730P), HPE ProLiant
  DL360e Gen8 (iLO 4, Smart Array) and HP ProLiant DL360 G6 (iLO 2, Smart Array).
  Wording says BMC, not iDRAC; the RAID-CLI hint names the vendor's tool.
- **HPE Smart Array disks:** physical drives probed as `-d cciss,N` per `hpsa`/`cciss`
  controller (not listed by `smartctl --scan-open`): temperature, SMART health, SAS grown
  defects, fingerprint.
- **cooling section:** fans (RPM or duty %, degraded / failed / stopped) and fan
  redundancy, reading the state text since iLO 4 keeps the status column at `ok`.
- **PSUs:** HPE output watts parsed ("45 Watts, Presence detected").
- **Kernel log:** journal for the last `KLOG_HOURS` (default 24) instead of the whole
  boot (30-100 s on a 4 GB journal); `dmesg` only as fallback (firewall logging can flood it).
- **Cover:** not judged when the BMC has no intrusion sensor (shown as INFO), instead of
  reporting "closed".
- **SEL:** PSU failure, fan fault, memory and CPU errors logged since the baseline are
  reported in their sections; "AC power loss" renamed "PSU AC lost" (it is a hint of a
  full power loss, not proof); WARN at >= 90 % SEL use; the "more events" line carries
  the worst hidden severity.
- **Config file:** `/etc/healthcheck.conf` (`KEY=NUMBER`, thresholds only, never
  executed); environment overrides it; multi-host mode forwards only thresholds the
  caller set.
- `--no-cooling`, `-V/--version`.
