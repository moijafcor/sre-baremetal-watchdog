# sre-baremetal-watchdog

Small, dependency-free health and tamper checks for bare-metal servers, for SRE use in
an emergency and for unattended runs by an agent or monitoring. Each tool prints a
readable report and exits with a Nagios-style status code.

| Tool | What it checks |
|---|---|
| [`healthcheck`](#healthcheck) | Temperatures, power and PSUs, fans, disks / RAID / filesystems, and physical tampering (cover openings, drive swaps, hardware changes) |

It is one `bash` script with no dependencies beyond standard Linux tools; each optional
source (`ipmitool`, `smartmontools`, ...) is skipped cleanly when missing.

## Tested hardware

| Server | BMC | Storage | OS | Result |
|---|---|---|---|---|
| Dell PowerEdge R630 | iDRAC 8 (fw 2.70) | PERC H730P Mini (`megaraid,N`) | Ubuntu 26.04 | all sections |
| HPE ProLiant DL360e Gen8 | iLO 4 | Smart Array Gen8 (`cciss,N`) | Ubuntu 22.04 | all sections; no intrusion sensor (needs HPE's optional kit) |
| HP ProLiant DL360 G6 | iLO 2 | Smart Array G6 (`cciss,N`) | Ubuntu 18.04 | all sections; no intrusion sensor; one board sensor (`Temp 28`, system board) idles at ~90 C with no BMC threshold, see [Troubleshooting](#troubleshooting) |

Other vendors that expose standard IPMI sensors (Supermicro, Lenovo, ...) should work:
the checks key on IPMI sensor types and entity IDs, not vendor names. Untested hardware
may need small parsing fixes; please report the `ipmitool sdr` output that confused it.

## Deploying

The ansible-playbooks repo deploys a **pinned tag** of this repo to each host with the
`sre_baremetal_watchdog` role (`omnibusansibleplaybooks/healthcheck/roles/sre_baremetal_watchdog`):
it installs `ipmitool` and `smartmontools`, puts the script at
`/usr/local/sbin/healthcheck`, writes `/etc/healthcheck.conf`, creates the baseline
directory `/var/lib/healthcheck` and the [readings log](#readings-log), and installs a
systemd timer that runs `healthcheck -q` every 15 minutes. Change the tool here, tag a
release, then bump the pinned version in the playbook.

Without Ansible, copying the one file is enough:

```bash
sudo install -m 0755 healthcheck /usr/local/sbin/healthcheck
sudo install -d -m 0750 -o "$USER" /var/lib/healthcheck     # for --accept
```

Or run it on hosts where it is not installed at all; it ships itself over SSH:

```bash
./healthcheck -q host1 host2
```

### Onboarding a host

Do this once per server, in order. Steps 2-4 need someone who knows the machine.

1. **Deploy** with the role (or copy the file). Confirm it runs on its own:
   ```bash
   healthcheck -V                                   # pinned version
   systemctl list-timers healthcheck.timer          # next run is scheduled
   tail -1 /var/log/healthcheck/readings.jsonl      # the timer's first line
   ```
2. **Read the full report:** `healthcheck`. Every `WARN`/`CRIT` is either a real
   problem (fix it, or ticket it) or a known quirk of that hardware (set a threshold for
   that host in `/etc/healthcheck.conf`, through the role's `sre_baremetal_watchdog_thresholds`).
   The `baseline none` warning is expected at this point.
3. **Review the hardware history:** the `sel` lines of the report (or
   `sudo ipmitool sel elist`). Cover openings, drive insertions and PSU events already
   in the SEL predate the baseline; confirm they were your own onboarding work.
4. **Record the baseline** once the hardware is known-good:
   ```bash
   healthcheck --accept
   ```
   It lists what it records (`ACPT` lines: board serial, DIMMs, PCI devices, NICs,
   disks, the SEL position) and writes `/var/lib/healthcheck/baseline`. From now on any
   difference, and any new SEL tamper event, is a `WARN`/`CRIT`.
5. **Check again:** `healthcheck -q` should show only the real, still-open problems
   from step 2, and no `hw` lines.

After **planned** hardware work (a disk swap, a DIMM, opening the cover), run
`healthcheck`, check that the changes listed are exactly the work you did, then run
`healthcheck --accept` again. Unplanned changes are what this tool exists to catch:
investigate them before accepting.

---

## healthcheck

Five sections: **temps**, **power**, **cooling**, **storage**, **security**. "BMC" below
means the server's management controller (Dell iDRAC, HPE iLO, ...), read locally over IPMI.

### TL;DR

```bash
healthcheck            # full report for this machine
healthcheck -q         # only problems + one RESULT line
healthcheck --accept   # after PLANNED hardware work: record the new baseline
```

Look at the last line:

```
RESULT host1: OK - 24 sensors (0 warn, 0 crit), hottest 43 C (cpu bmc CPU 1 Temp); power 144 W (max 413), 4 checks (0 warn, 0 crit); cooling 2 checks (0 warn, 0 crit); storage 10 checks (0 warn, 0 crit); security 13 checks (0 warn, 0 crit)
```

`OK` means you can stop worrying. `WARNING` or `CRITICAL` means read the lines marked
`WARN` or `CRIT` above it. The first part (temperatures) is always there; each other
section adds its own `; name N checks (W warn, C crit)` part when it ran.

### What it reads

| Section | Source | How | Needs root / sudo? |
|---|---|---|---|
| temps | CPU cores and packages, NVMe, some GPUs, chipset | kernel sysfs (`/sys/class/hwmon`, fallback `/sys/class/thermal`) | no |
| temps | BMC: **inlet**, **exhaust**, CPU, board, PSU zones | `ipmitool sdr type temperature` | yes |
| temps | physical disks, incl. **behind Dell PERC and HPE Smart Array** | `smartctl -H -i -A` (`megaraid,N`, `cciss,N`) | yes |
| temps | NVIDIA GPUs | `nvidia-smi` (skipped if not installed) | no |
| power | BMC: **total draw** (watts; also min / avg / max) | `ipmitool dcmi power reading`, fallback a `Watts` sensor | yes |
| power | BMC: **each PSU** (state, current, voltage or output watts) and **PSU redundancy** | `ipmitool sdr type "Power Supply"` / `Current` / `Voltage` | yes |
| cooling | BMC: **fans** (RPM or duty %, degraded / failed / stopped) and **fan redundancy** | `ipmitool sdr type Fan` | yes |
| storage | **SMART health and wear** of every physical disk | same `smartctl` call as the temperature | yes |
| storage | RAID logical disks as the OS sees them (PERC virtual disk, HPE `LOGICAL VOLUME`) | `lsblk` | no |
| storage | BMC **drive-bay sensors** and the chassis **drive fault** flag | `ipmitool sdr type "Drive Slot / Bay"`, `ipmitool chassis status` | yes |
| storage | disk / RAID / filesystem **errors in the kernel log**, last `KLOG_HOURS` | `journalctl -k --since`, fallback `dmesg` | no if in `adm` / `systemd-journal` |
| storage | filesystem **space, inodes, read-only** mounts, **ext4 error counters** | `df`, `findmnt`, `/etc/fstab`, `/sys/fs/ext4/*/errors_count` | no |
| security | **chassis cover** open right now (where an intrusion sensor is fitted) | BMC `Intrusion` sensor, `chassis status` | yes |
| security | **new SEL events** since the baseline | `ipmitool sel elist` | yes |
| security | **hardware fingerprint** vs the baseline | `dmidecode`, `ipmitool fru` / `mc info`, `smartctl`, `lspci -n`, `ethtool -P`, `lsusb` | mostly yes |

Without root, the script uses passwordless `sudo -n`. It never prompts for a password.
If neither works, it skips what needs it, prints a `--` line saying why, and still
reports the rest.

A full run takes 2-16 s on the tested servers (the iLO 4 is the slowest BMC). Each
`ipmitool sdr ...` / `sel elist` call normally re-reads the BMC's sensor list (1-2.5 s),
so the script dumps that list once to a private temp dir (`ipmitool sdr dump`, then
`-S`) and deletes it on exit, Ctrl-C or SIGTERM. Readings are still live.

### Options

```
healthcheck [options] [host ...]

  no host             check this machine
  host ...            run on each host over SSH and collect the results

  -q, --quiet         print only checks that are not OK, plus one RESULT line per host
  -w, --watch SECS    repeat every SECS seconds until Ctrl-C
  -f, --hosts FILE    read hosts from FILE (one per line, # comments allowed)
      --accept        after planned hardware work: show what changed, then record the
                      current hardware fingerprint and SEL position as the baseline
      --state-dir DIR where the baseline is kept (default /var/lib/healthcheck,
                      or $HEALTHCHECK_STATE)
      --no-ipmi       skip all BMC sources
      --no-power      skip power draw and PSU checks
      --no-cooling    skip fan checks
      --no-disks      skip smartctl (disk temps, SMART health, disk fingerprint)
      --no-storage    skip storage health checks
      --no-security   skip intrusion, SEL and hardware-fingerprint checks
      --no-sudo       never call sudo (only unprivileged sources are read)
      --log FILE      append this run's readings to FILE as one JSON line (default
                      /var/log/healthcheck/readings.jsonl, or $HEALTHCHECK_LOG)
      --no-log        do not log this run
  -V, --version       print the version
  -h, --help          show built-in help
```

### Examples

```bash
# Is anything wrong right now?
healthcheck -q

# Watch it live while you fix a fan, the AC or a disk (Ctrl-C to stop)
healthcheck -q -w 30

# Check several servers from one place (the script ships itself over SSH)
./healthcheck -q host1 host2 10.10.0.50
./healthcheck -q -f hosts.txt              # one host per line, # comments allowed

# Stricter inlet alert just for this run
INLET_WARN=28 INLET_CRIT=32 healthcheck -q

# Only the tampering checks
healthcheck --no-power --no-cooling --no-storage
```

### Checking other hosts

Hosts given on the command line are reached with plain `ssh` (`BatchMode=yes`, 10-second
connect timeout), using your `~/.ssh/config`. The script **sends a copy of itself** to
each host, runs it from a temp file, and deletes it, so **nothing needs to be installed
on the remote hosts** except `bash`. Thresholds and options (including `--accept` and
`HEALTHCHECK_STATE`) are passed along; each host keeps its own baseline.

The remote user needs passwordless `sudo` (or must be root) for the BMC and disks.
A host that can't be reached is reported as `UNKNOWN` and the other hosts are still checked:

```
RESULT no-such-host.invalid: UNKNOWN - ssh/remote run failed (exit 255)
```

### Thresholds

Whole numbers. Set them per host in **`/etc/healthcheck.conf`** (or the file named by
`$HEALTHCHECK_CONF`): one `KEY=NUMBER` per line, `#` comments allowed. Only the names
below are read and nothing is executed. An environment variable overrides the file, and
in multi-host mode only the variables you set yourself are passed to the remote hosts,
so each host's own file still applies.

```
# /etc/healthcheck.conf (the Ansible role writes it from sre_baremetal_watchdog_thresholds)
POWER_WARN=380
POWER_CRIT=420
```

| Kind | Warn | Crit | Variables |
|---|---|---|---|
| CPU (degrees C) | 80 | 90 | `CPU_WARN` `CPU_CRIT` |
| Inlet (front intake air) | 35 | 42 | `INLET_WARN` `INLET_CRIT` |
| Exhaust (rear outlet air) | 60 | 70 | `EXHAUST_WARN` `EXHAUST_CRIT` |
| SATA/SAS disk | 50 | 60 | `DISK_WARN` `DISK_CRIT` |
| NVMe | 70 | 80 | `NVME_WARN` `NVME_CRIT` |
| GPU | 80 | 90 | `GPU_WARN` `GPU_CRIT` |
| Other (chipset, board, DIMMs, PSU zones, ...) | 75 | 90 | `OTHER_WARN` `OTHER_CRIT` |
| **Power** (total draw, watts) | 880 | 1000 | `POWER_WARN` `POWER_CRIT` |
| **Filesystem** space or inodes used (%) | 85 | 95 | `FS_WARN` `FS_CRIT` |
| **SSD life remaining** (%, lower is worse) | 20 | 10 | `SSD_LIFE_WARN` `SSD_LIFE_CRIT` |
| Kernel log window searched for errors (hours) | 24 | | `KLOG_HOURS` |

- If a kernel sensor reports its own lower `max`/`crit` limit, that limit wins.
- If the BMC itself marks a sensor `nc` (non-critical) or `cr` (critical), the script
  reports at least WARN or CRIT, whatever the numbers say.
- The inlet and exhaust defaults are conservative guesses, **not vendor limits**.
- **Power defaults are sized for one 1100 W PSU** (the Dell R630 tested), so they still
  hold when redundancy is lost. Set `POWER_WARN` / `POWER_CRIT` per host to ~80 % / ~90 %
  of a single PSU's rating in `/etc/healthcheck.conf`.

### Power and cooling checks

| Line | What it shows | When it is not OK |
|---|---|---|
| `power bmc DCMI instantaneous` | total draw of the whole server, watts | at or above `POWER_WARN` / `POWER_CRIT` |
| `INFO power bmc DCMI min / avg / max` | the BMC's own statistics, for context | never (full report only) |
| `psu bmc PS Redundancy` | whether the PSUs can cover for each other | `Redundancy Lost` / `Degraded` -> WARN |
| `psu bmc PSU N [10.N]` | each PSU's state, input current and voltage (Dell) or output watts (HPE) | AC lost, out of range, predictive failure, config error -> WARN; failure detected -> CRIT |
| `fan bmc <fan>` | a fan that is not OK | degraded -> WARN; failed / non-recoverable / 0 RPM -> CRIT |
| `fan bmc Fan Redundancy` | whether the fans can cover for each other | `Redundancy Lost` -> WARN |
| `fan bmc fans OK` | one summary line for all healthy fans | |

Some BMCs (HPE iLO 4) keep the IPMI status column at `ok` while the reading says
`Transition to Degraded` or `Redundancy Lost`; the script reads the text as well.

### Storage checks

| Line | What it shows | When it is not OK |
|---|---|---|
| `smart <disk>` | SMART verdict, life remaining, power-on hours, bad-sector / error counters | health not PASSED/OK, an attribute failing now, NVMe critical warning, life <= `SSD_LIFE_CRIT` -> CRIT; reallocated / pending / uncorrectable sectors, CRC or media errors, **SAS grown defects**, an attribute that failed in the past, life <= `SSD_LIFE_WARN` -> WARN |
| `raid <dev> <model>` | a RAID logical disk as the OS sees it | not `running`, or read-only -> CRIT |
| `bay bmc <bay>` | the BMC's drive-bay sensor | drive fault / in failed array -> CRIT; predictive failure / in critical (degraded) array / rebuild -> WARN |
| `bay bmc chassis drive fault` | the BMC's overall drive-fault flag | `true` -> CRIT |
| `kernel disk/RAID errors, last 24 h` | matching kernel log lines: RAID degraded/offline/failed/fault/predictive/rebuild, I/O and medium errors, ext4/XFS/btrfs errors, remount read-only | any -> WARN (count and last line) |
| `fs <mount>` | space and inodes used | at or above `FS_WARN` / `FS_CRIT`; **read-only although `/` or `/etc/fstab` says read-write** -> CRIT; **the mount's device node is gone** (the disk dropped off the bus, often a USB drive that came back under another name) -> CRIT |
| `inodes <mount>` (log only) | inodes used, judged on its own | at or above `FS_WARN` / `FS_CRIT` |
| `fs ext4 error counters` | errors ext4 recorded in each superblock | any -> WARN (they persist until `fsck` clears them) |

Disks are found with `smartctl --scan-open` (which covers drives behind a Dell PERC as
`megaraid,N`) plus, for each HPE Smart Array controller (`hpsa`/`cciss` driver), a probe
of `-d cciss,0..N` that stops after two indices in a row that are not disks.

**RAID state limit:** hardware RAID controllers hide the array from the OS. Without the
vendor CLI (Dell `perccli64`, HPE `ssacli`, Broadcom `storcli64`) nothing on the OS side
says optimal, degraded or rebuilding. A failed member still shows up through the BMC
drive sensors, SEL drive events, that disk's SMART health, and the disk missing from the
hardware baseline. A `--` line says this, naming the CLI for the detected vendor.

The kernel log is read from the journal for the last `KLOG_HOURS` (fast even on a 4 GB
journal; a whole-boot read took 30-100 s on the iLO 4 test host). `dmesg` is only the
fallback, because firewall logging can flood the ring buffer down to the last few minutes.

Only `/`, mounts listed in `/etc/fstab`, and other writable mounts are checked for space;
read-only images not in fstab (snaps, WSL mounts) are full by design and skipped.

### Security checks (tampering)

These answer "has anyone been inside this box or changed its hardware since we last
looked?". They compare against a **baseline** recorded with `--accept`, kept in
`/var/lib/healthcheck/baseline`.

| Line | What it shows | When it is not OK |
|---|---|---|
| `chassis bmc chassis cover` | the cover, right now | open -> CRIT; `INFO ... not monitored` when the BMC has no intrusion sensor |
| `sel cover opened` | each cover opening the BMC logged since the baseline | CRIT |
| `sel drive removed` / `drive inserted` | drive pulled from / pushed into a bay | CRIT |
| `sel memory added/removed`, `component removed` | DIMM changes; a PSU or CPU no longer present | CRIT |
| `sel SEL cleared`, `SEL cleared or rewritten` | the event log was wiped since the baseline | CRIT |
| `sel PSU AC lost` | a PSU lost AC power | WARN: if **all** PSUs lost AC, the BMC was off and **could not log a cover opening**, so check the fingerprint lines |
| `sel SEL capacity` | the event log is >= 90 % full or overflowing | WARN: new events (incl. openings) will be dropped |
| `hw <category>` | hardware fingerprint vs the baseline, one line per category | item added, removed or changed: CRIT for `system`, `cpu`, `dimm`, `fru`, `disk`, `pci`, `nic`; WARN for `usb` and `firmware.*` |
| `hw baseline` | no baseline recorded yet | WARN (the SEL history is then only summarised, not judged) |

The SEL also reports faults logged since the baseline in their own sections: PSU
failure (power), fan degraded / failed (cooling), drive failed / RAID degraded (storage),
memory and CPU errors (a `hardware` section).

| Fingerprint category | Items | What a change means |
|---|---|---|
| `system` | service tag, board and chassis serials, product name | different motherboard / chassis |
| `cpu` | model and CPUID per socket | CPU swapped |
| `dimm` | size and serial per slot, or `empty` | DIMM swapped, added or removed |
| `fru` | BMC FRU serials: PSUs, RAID controller, NIC card, backplane, board | part swapped |
| `disk` | model and serial per physical disk (`megaraid,N` / `cciss,N`) | disk swapped, moved or missing (a missing array member also means a degraded RAID) |
| `pci` | vendor:device per PCI slot | card added, removed or replaced |
| `nic` | permanent MAC per physical port | NIC replaced |
| `usb` | USB devices by vendor:product, with count | a keyboard, stick or other device plugged in or removed |
| `firmware.bios` / `.bmc` / `.disk` | BIOS, BMC and disk firmware versions | firmware flashed (expected after an update, otherwise suspicious) |

**After planned hardware work** (replacing a disk, adding RAM, flashing firmware,
opening the cover), check the report, then run `healthcheck --accept`. It prints each
change it is accepting as an `ACPT` line, writes the new baseline, and moves the SEL
position to the newest record. Changes that were *not* planned are the point of these
checks: investigate before accepting.

What it cannot do:
- It is not tamper-proof against someone with root on the host: they can rewrite the
  baseline. The SEL lives in the BMC, though, and clearing it is itself reported.
- Cover openings are only logged where an intrusion switch is fitted and while the BMC
  has standby power.
- A part swapped for one with the same serial (or one that reports none) is not seen.
- It only looks when it runs.

### Readings log

Every run appends **one JSON line** to `/var/log/healthcheck/readings.jsonl`: when, which
host, the verdict, and every reading with its status, value and, where there is one, a
number, unit and thresholds. That is the host's own history of temperatures, watts, fan
speeds, disk use, SSD life, error counts, and every WARN/CRIT it has seen.

- The default log is written only when `/var/log/healthcheck` exists and is writable;
  the Ansible role creates it (owned by the operator user, `0750`), pre-creates the file
  (`0640`) and rotates it with logrotate. Hosts without it are not logged, silently.
- `--log FILE` (or `HEALTHCHECK_LOG`) picks another file and reports when it cannot
  write it; `--no-log` skips one run. Every run logs, whoever starts it: an operator,
  the agent, the role's systemd timer, or a multi-host run (it logs on each remote host).
- Lines are appended under `flock`, so concurrent runs do not interleave.
- Size: about 5-12 KB per run on the tested servers (~1 MB a day at one run per 15 min).

One line, shortened:

```json
{"ts":"2026-11-27T19:02:11Z","host":"host1","version":"0.2.0","status":"WARNING","exit":1,"seconds":15,"vendor":"HP",
 "checks":[
  {"group":"temps","status":"OK","kind":"inlet","name":"bmc 01-Inlet Ambient","value":"14 C","num":14,"unit":"C","warn":35,"crit":42},
  {"group":"power","status":"OK","kind":"power","name":"bmc DCMI instantaneous","value":" 109 W  (warn 880, crit 1000)","num":109,"unit":"W","warn":880,"crit":1000},
  {"group":"cooling","status":"WARN","kind":"fan","name":"bmc Fan 1","value":"19%, Degraded","num":18.82,"unit":"%"},
  {"group":"storage","status":"WARN","kind":"smart","name":"cciss,0 HITACHI HCBRE0900GBAS1","value":"OK: grown 565"},
  {"group":"storage","status":"OK","kind":"fs","name":"/","value":" 73% used, 217 GiB free, inodes 1%  (warn 85, crit 95)","num":73,"unit":"%","warn":85,"crit":95}],
 "notes":["raid: the OS cannot see a logical disk's RAID state ..."]}
```

| Field | Meaning |
|---|---|
| `ts`, `host`, `version`, `vendor` | when (UTC), where, which healthcheck release, hardware vendor |
| `status`, `exit` | the run's verdict and exit code |
| `seconds` | how long the run took |
| `checks[].group` | `temps`, `power`, `cooling`, `storage`, `security`, `hardware`, or `info` (context, never judged) |
| `checks[].status` | `OK`, `WARN`, `CRIT` or `INFO` |
| `checks[].kind`, `.name`, `.value` | as in the report |
| `checks[].num`, `.unit`, `.warn`, `.crit` | the reading as a number, and the thresholds it was judged against, where they apply |
| `notes` | the `--` lines: sources skipped and why |

`name` is stable from run to run, so a sensor's history is `(host, group, kind, name)`:

```bash
# inlet temperature over time
jq -r 'select(.checks) | .ts as $t | .checks[] | select(.kind=="inlet") | "\($t) \(.num)"' /var/log/healthcheck/readings.jsonl

# every run that was not OK, and why
jq -c 'select(.status!="OK") | {ts, status, bad: [.checks[] | select(.status=="WARN" or .status=="CRIT") | .name]}' /var/log/healthcheck/readings.jsonl
```

### Running it from an agent or monitoring

- **Exit code** is the verdict: 0 OK, 1 WARNING, 2 CRITICAL, 3 UNKNOWN (also SSH failure
  in multi-host mode). With several hosts it returns the worst.
- **`-q`** prints only the lines that are not OK, each prefixed with the hostname, then
  one `RESULT host: STATUS - ...` line per host. That is stable to parse; the full
  report's layout is for people. For structured data, read the run's line in the
  readings log.
- **Do not let the agent run `--accept`.** Accepting hardware changes is a human
  decision; an agent that can accept could approve tampering. Run the installed
  `/usr/local/sbin/healthcheck` through a sudoers rule that allows exactly that command
  with `-q` and nothing else, rather than giving the agent's user passwordless
  `ipmitool` (which can also power the server off or clear the SEL).
- The script only reads, except `--accept` (writes the baseline) and its own temp files.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | OK |
| 1 | WARNING: at least one check at or above its warn level |
| 2 | CRITICAL: at least one check at or above its crit level |
| 3 | UNKNOWN: no temperature sensors readable, bad option/threshold, or SSH failed |

### Reading the output

```
== host1  2026-11-27 18:48:09 UTC ==
  OK    inlet   bmc 01-Inlet Ambient                 14 C  (warn 35, crit 42)
  OK    power   bmc DCMI instantaneous              116 W  (warn 880, crit 1000)
  OK    psu     bmc PSU 1 [10.1]                   present, 45 W
  WARN  fan     bmc Fan 1                          19%, Degraded
  WARN  fan     bmc Fans                           Redundancy Lost
  OK    disk    cciss,0 HITACHI HCBRE0900GBAS1       30 C  (warn 50, crit 60)
  WARN  smart   cciss,0 HITACHI HCBRE0900GBAS1     OK: grown 565
  OK    raid    sda LOGICAL VOLUME                 state running, read-write
  OK    kernel  disk/RAID errors, last 24 h        none
  INFO  chassis bmc chassis cover                  not monitored: the BMC has no intrusion sensor
  OK    hw      disk                               4 items match the baseline
  OK    sel     new SEL events                     none since 05/13/2026 18:50:46 (#35)
  --    raid: ...                                     <- a source was skipped or limited, and why
RESULT host1: WARNING - 52 sensors (...); power 116 W (max 169), 4 checks (...); cooling 3 checks (2 warn, 0 crit); ...
```

- `coretemp#0` / `coretemp#1` are CPU socket 0 and socket 1.
- `bmc ...` readings come from the BMC. Dell names each CPU probe just "Temp", so the
  script relabels them `CPU 1 Temp` / `CPU 2 Temp` using the IPMI entity ID (3.1, 3.2).
- `megaraid,N` / `cciss,N` is physical drive N behind the PERC / Smart Array controller.
- `PSU N [10.N]`: N is the PSU number, taken from IPMI entity 10.N.
- SEL lines show the event time as the BMC logged it and its record number (`#15`);
  `sudo ipmitool sel elist` shows the whole log.
- `INFO` lines are context and never change the result. `ACPT` lines appear only with
  `--accept`: changes being accepted into the new baseline.

### Troubleshooting

| Symptom | Fix |
|---|---|
| `ipmi: cannot read BMC, needs root or passwordless sudo` | run as root, or via sudo |
| `ipmi: no local BMC device` | no BMC, or kernel modules missing: `sudo modprobe ipmi_si ipmi_devintf` |
| `ipmi: ipmitool not installed` | `sudo apt install ipmitool` |
| `disk: smartctl not installed` | `sudo apt install smartmontools` |
| `disk: smartctl --scan-open failed` | needs root / passwordless sudo |
| `hw baseline: none in /var/lib/healthcheck` | run `healthcheck --accept` once the hardware is known-good |
| `baseline: accept: cannot write ...` | `sudo install -d -o $USER -m 0750 /var/lib/healthcheck` |
| `security: 'X' not readable this run` | that source needs sudo; it is skipped, not reported as missing |
| `storage: kernel log not readable` | add the user to the `adm` group, or run with sudo |
| `ssh/remote run failed (exit 255)` | host unreachable, or key auth not set up (`BatchMode` means no password prompts) |
| `CRIT other bmc Temp N` on a sensor the BMC says is `ok` | the BMC has no threshold for that sensor, so the generic `OTHER_*` limits apply. Check its normal value in the BMC's web UI or the vendor's docs; if it is normal for that board, raise `OTHER_WARN`/`OTHER_CRIT` for that host only (HP DL360 G6 `Temp 28` idles at ~90 C) |
| `fs <mount>: DEVICE /dev/X GONE` | the disk disappeared and the kernel still holds the dead mount (writes fail, ext4 errors pile up). Stop what writes there, `umount`, find the disk's new name (`lsblk`, `/dev/disk/by-id`), `fsck` it, remount; mount by `UUID=` in fstab so a rename cannot break it again |
| `fs ext4 errors on X` keeps growing | the filesystem is still failing: see the line above, or the disk itself (`smart` lines) |
| Run is slow | `--no-disks`, `--no-security` or `--no-power`. Each external command has a 30 s timeout |

### Requirements

- `bash` 4.4 or newer, coreutils (`timeout`), `awk`, util-linux (`lsblk`, `findmnt`)
- Optional: `ipmitool`, `smartmontools`, `dmidecode`, `pciutils`, `usbutils`, `ethtool`,
  `nvidia-smi`. Each check is skipped cleanly if its tool is missing

### Roadmap

- `--json` on stdout (the readings log already holds the same JSON per run)
- Detect full power losses from the OS boot history and the BMC's "Last Power Event"
  (today only PSU AC-lost events in the SEL hint at them)
- RAID virtual-disk state through `perccli64` / `ssacli` / `storcli64` when installed
- HPE IML (iLO's own log) via `ilorest`/Redfish, where the IPMI SEL is incomplete
- Use the BMC's own sensor thresholds (`ipmitool sensor`) instead of the generic
  `OTHER_*` defaults
- Read the PSU rating from the FRU to set the power thresholds automatically
