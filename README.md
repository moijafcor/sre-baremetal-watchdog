# watchdogs.d

Small, dependency-free scripts for checking a server's health quickly in an emergency.
Each one prints a readable report and exits with a Nagios-style status code, so it
works both by hand and from cron or monitoring.

| Script | What it checks |
|---|---|
| [`healthcheck`](#healthcheck) | Temperatures, power and PSUs, disks/RAID/filesystems, and physical tampering (cover openings, drive swaps, hardware changes) |

Location: `alphadovotica:/home/ubuntu/watchdogs.d/`

Source of truth: `dovoticaansibleplaybooks/servers/alphadovotica/files/watchdogs.d/` in the
ansible-playbooks repo, deployed by `init.yml` (`--tags watchdogs`). Edit it there; edits
made on the host are overwritten on the next run.

---

## healthcheck

Called `temperature_watchdog` until 2026-11-27, renamed once it checked more than
temperatures. Four sections: **temps**, **power**, **storage**, **security**.

### TL;DR

```bash
~/watchdogs.d/healthcheck            # full report for this machine
~/watchdogs.d/healthcheck -q         # only problems + one RESULT line
~/watchdogs.d/healthcheck --accept   # after PLANNED hardware work: record the new baseline
```

Look at the last line:

```
RESULT alphadovotica: OK - 24 sensors (0 warn, 0 crit), hottest 43 C (cpu bmc CPU 1 Temp); power 144 W (max 413), 4 checks (0 warn, 0 crit); storage 10 checks (0 warn, 0 crit); security 13 checks (0 warn, 0 crit)
```

`OK` means you can stop worrying. `WARNING` or `CRITICAL` means read the lines marked
`WARN` or `CRIT` above it. The first part (temperatures) is unchanged from earlier
versions; each section adds its own `; name N checks (W warn, C crit)` part.

### What it reads

| Section | Source | How | Needs root / sudo? |
|---|---|---|---|
| temps | CPU cores and packages, NVMe, some GPUs, chipset | kernel sysfs (`/sys/class/hwmon`, fallback `/sys/class/thermal`) | no |
| temps | iDRAC: **inlet**, **exhaust**, CPU | `ipmitool sdr type temperature` | yes |
| temps | disks, including drives **behind the PERC** | `smartctl -H -i -A` (handles `megaraid,N`) | yes |
| temps | NVIDIA GPUs | `nvidia-smi` (skipped if not installed) | no |
| power | iDRAC: **total draw** (watts; also min / avg / max) | `ipmitool dcmi power reading`, fallback `Pwr Consumption` sensor | yes |
| power | iDRAC: **each PSU** (state, current, voltage) and **PSU redundancy** | `ipmitool sdr type "Power Supply"` / `Current` / `Voltage` | yes |
| storage | **SMART health and wear** of every physical disk | same `smartctl` call as the temperature | yes |
| storage | RAID logical disks as the OS sees them (`sda` = PERC virtual disk) | `lsblk` | no |
| storage | iDRAC **drive-bay sensors** and the chassis **drive fault** flag | `ipmitool sdr type "Drive Slot / Bay"`, `ipmitool chassis status` | yes |
| storage | disk / RAID / filesystem **errors in the kernel log** since boot | `journalctl -k -b` | no (`adm` group) |
| storage | filesystem **space, inodes, read-only** mounts, **ext4 error counters** | `df`, `findmnt`, `/etc/fstab`, `/sys/fs/ext4/*/errors_count` | no |
| security | **chassis cover** open right now | iDRAC `Intrusion` sensor, `chassis status` | yes |
| security | **new SEL events** since the baseline: cover opened, drive pulled/inserted, PSU/DIMM removed, full power loss, SEL cleared | `ipmitool sel elist` | yes |
| security | **hardware fingerprint** vs the baseline | `dmidecode`, `ipmitool fru` / `mc info`, `smartctl`, `lspci -n`, `ethtool -P`, `lsusb` | mostly yes |

Without root, the script uses passwordless `sudo -n`. It never prompts for a password.
If neither works, it skips what needs it, prints a `--` line saying why, and still
reports the rest.

On alphadovotica (Dell PowerEdge R630, PERC H730P Mini, 2 sockets) a full run takes
about 4-5 seconds. Each `ipmitool sdr ...` / `sel elist` call normally re-reads the
iDRAC's sensor list (~1.3 s), so the script dumps that list once to a private temp dir
(`ipmitool sdr dump`, then `-S`) and deletes it on exit, Ctrl-C or SIGTERM. Readings are
still live; only the list is cached.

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
      --no-ipmi       skip all iDRAC/BMC sources
      --no-power      skip power draw and PSU checks
      --no-disks      skip smartctl (disk temps, SMART health, disk fingerprint)
      --no-storage    skip storage health checks
      --no-security   skip intrusion, SEL and hardware-fingerprint checks
      --no-sudo       never call sudo (only unprivileged sources are read)
  -h, --help          show built-in help
```

### Examples

```bash
# Is anything wrong right now?
~/watchdogs.d/healthcheck -q

# Watch it live while you fix a fan, the AC or a disk (Ctrl-C to stop)
~/watchdogs.d/healthcheck -q -w 30

# Check several servers from one place
~/watchdogs.d/healthcheck -q alphadovotica otherhost 10.10.0.50

# Check a list of servers
cat > ~/watchdogs.d/hosts.txt <<'EOF'
alphadovotica
# otherhost      <- commented out
EOF
~/watchdogs.d/healthcheck -q -f ~/watchdogs.d/hosts.txt

# Stricter inlet alert just for this run
INLET_WARN=28 INLET_CRIT=32 ~/watchdogs.d/healthcheck -q

# Only the tampering checks
~/watchdogs.d/healthcheck --no-power --no-storage
```

### Checking other hosts

Hosts given on the command line are reached with plain `ssh` (`BatchMode=yes`, 10-second
connect timeout). It uses your normal `~/.ssh/config`, so aliases, users and keys work as usual.
The script **sends a copy of itself** to each host, runs it from a temp file, and deletes it,
so **nothing needs to be installed on the remote hosts** except `bash`. Thresholds and options
(including `--accept` and `HEALTHCHECK_STATE`) are passed along to each host; each host
keeps its own baseline.

The remote user needs passwordless `sudo` (or must be root) to read the iDRAC and disks there.
A host that can't be reached is reported as `UNKNOWN` and the other hosts are still checked:

```
RESULT no-such-host.invalid: UNKNOWN - ssh/remote run failed (exit 255)
```

### Thresholds

Whole numbers. Override any of them with an environment variable.

| Kind | Warn | Crit | Variables |
|---|---|---|---|
| CPU (degrees C) | 80 | 90 | `CPU_WARN` `CPU_CRIT` |
| Inlet (front intake air) | 35 | 42 | `INLET_WARN` `INLET_CRIT` |
| Exhaust (rear outlet air) | 60 | 70 | `EXHAUST_WARN` `EXHAUST_CRIT` |
| SATA/SAS disk | 50 | 60 | `DISK_WARN` `DISK_CRIT` |
| NVMe | 70 | 80 | `NVME_WARN` `NVME_CRIT` |
| GPU | 80 | 90 | `GPU_WARN` `GPU_CRIT` |
| Other (chipset, board, DIMMs, ...) | 75 | 90 | `OTHER_WARN` `OTHER_CRIT` |
| **Power** (total draw, watts) | 880 | 1000 | `POWER_WARN` `POWER_CRIT` |
| **Filesystem** space or inodes used (%) | 85 | 95 | `FS_WARN` `FS_CRIT` |
| **SSD life remaining** (%, lower is worse) | 20 | 10 | `SSD_LIFE_WARN` `SSD_LIFE_CRIT` |

Extra rules:
- If a kernel sensor reports its own lower `max`/`crit` limit, that limit wins.
  For example, coretemp's `high = 80` keeps CPU warn at 80.
- If the iDRAC itself marks a sensor `nc` (non-critical) or `cr` (critical), the script
  reports at least WARN or CRIT, whatever the numbers say.
- The inlet and exhaust defaults are conservative guesses, **not Dell's official limits**.
  Tune them to match your iDRAC settings if they turn out too strict or too loose.

Normal readings on alphadovotica at idle (Nov 2026), for comparison:

| Sensor | Normal |
|---|---|
| Inlet | ~18-22 C |
| Exhaust | ~26-30 C |
| CPU packages | ~36-44 C |
| CPU cores | ~25-35 C |
| SSDs (behind PERC) | ~19-24 C |
| Power draw | ~140-150 W idle, peaks up to ~413 W |
| SSD life remaining | 96% on both (Nov 2026; 70,418 and 52,734 power-on hours) |

### Power checks

| Line | What it shows | When it is not OK |
|---|---|---|
| `power bmc DCMI instantaneous` | total draw of the whole server, watts | at or above `POWER_WARN` / `POWER_CRIT` |
| `INFO power bmc DCMI min / avg / max` | the iDRAC's own statistics, for context | never (full report only, not with `-q`) |
| `psu bmc PS Redundancy` | whether the PSUs can cover for each other | `Redundancy Lost` / `Degraded` -> WARN |
| `psu bmc PSU N [10.N]` | each PSU's state, input current and voltage, and their product (`~W in`) | AC lost, input out of range, predictive failure, config error -> WARN; failure detected -> CRIT |

The power thresholds assume **one** 1100 W PSU (alphadovotica's PSUs are
`PWR SPLY,1100W,RDNT,DELTA`), because the server has to keep running on one PSU when the
other one fails. WARN at 880 W is 80 % of that and CRIT at 1000 W leaves a margin, since
these PSUs deliver a little less than 1100 W on ~120 V mains. For other hardware, set
`POWER_WARN` / `POWER_CRIT` to match the rating of a single PSU.

The DCMI min / avg / max cover the iDRAC's own sampling window. On the R630 the reported
"Sampling period" (1 second) doesn't match the values, so treat them as "recent".

### Storage checks

| Line | What it shows | When it is not OK |
|---|---|---|
| `smart <disk>` | SMART verdict, life remaining, power-on hours, bad-sector/error counters | health not PASSED/OK, an attribute failing now, NVMe critical warning, life <= `SSD_LIFE_CRIT` -> CRIT; reallocated / pending / uncorrectable sectors, CRC or media errors, grown defects, an attribute that failed in the past, life <= `SSD_LIFE_WARN` -> WARN |
| `raid sda PERC ...` | the RAID virtual disk as the OS sees it | not `running`, or read-only -> CRIT |
| `bay bmc Drive N` | the iDRAC's drive-bay sensor | drive fault / in failed array -> CRIT; predictive failure / in critical (degraded) array / rebuild -> WARN |
| `bay bmc chassis drive fault` | the iDRAC's overall drive-fault flag | `true` -> CRIT |
| `sel drive failed` / `sel RAID degraded/rebuild` | the same drive states logged in the SEL since the baseline | CRIT / WARN |
| `kernel disk/RAID errors this boot` | matching kernel log lines since boot: PERC degraded/offline/failed/fault/predictive/rebuild, I/O and medium errors, ext4/XFS/btrfs errors, remount read-only | any -> WARN (shows the count and the last line) |
| `fs <mount>` | space and inodes used | at or above `FS_WARN` / `FS_CRIT`; **read-only** although `/` or `/etc/fstab` says read-write -> CRIT |
| `fs ext4 error counters` | errors the ext4 driver recorded in each superblock | any -> WARN (they persist until `fsck` clears them) |

**RAID state limit:** the PERC hides its RAID from the OS. `sda` is one virtual disk, and
without Dell's `perccli64` (or Broadcom's `storcli64`) nothing on the OS side reports it as
optimal, degraded or rebuilding. When a mirror member fails, the script still notices it
through the iDRAC drive-bay sensor and drive-fault flag, the SEL drive events, that disk's
SMART health, and the disk missing from the hardware baseline. A `--` line in the full
report says this. Installing `perccli64` would add the virtual-disk state directly.

Only `/`, mounts listed in `/etc/fstab`, and other writable mounts are checked for space;
read-only images not in fstab (snaps, WSL driver/header mounts) are full by design and skipped.

### Security checks (tampering)

These answer "has anyone been inside this box or changed its hardware since we last
looked?". They compare against a **baseline** recorded with `--accept`, kept in
`/var/lib/healthcheck/baseline` (the playbook creates the directory, owned by `ubuntu`).

| Line | What it shows | When it is not OK |
|---|---|---|
| `chassis bmc chassis cover` | the cover, right now | open -> CRIT |
| `sel cover opened` | each cover opening the iDRAC logged since the baseline | CRIT |
| `sel drive removed` / `drive inserted` | drive pulled from / pushed into a bay | CRIT |
| `sel memory added/removed`, `component removed` | DIMM changes; a PSU or CPU no longer present | CRIT |
| `sel SEL cleared`, `SEL cleared or rewritten` | the event log was wiped since the baseline (covering tracks?) | CRIT |
| `sel AC power loss` | the iDRAC restarted after the server lost **all** AC power | WARN: while fully unplugged the iDRAC is off and **cannot log a cover opening**, so check the fingerprint lines |
| `hw <category>` | hardware fingerprint vs the baseline, one line per category | any item added, removed or changed: CRIT for `system`, `cpu`, `dimm`, `fru`, `disk`, `pci`, `nic`; WARN for `usb` and `firmware.*` |
| `hw baseline` | no baseline recorded yet | WARN (the SEL history is then only summarised, not judged) |

Fingerprint categories (alphadovotica, Nov 2026: 200 items):

| Category | Items | What a change means |
|---|---|---|
| `system` | service tag, board and chassis serials, product name | different motherboard / chassis |
| `cpu` | model and CPUID per socket | CPU swapped |
| `dimm` | size and serial per slot, or `empty` | DIMM swapped, added or removed |
| `fru` | iDRAC FRU serials: PSUs, PERC, NIC daughter card, backplane, board | PSU, controller, NIC or backplane swapped |
| `disk` | model and serial per physical disk (`megaraid,N`) | disk swapped, moved or missing (a missing mirror member also means a degraded RAID) |
| `pci` | vendor:device per PCI slot | card added, removed or replaced |
| `nic` | permanent MAC per physical port | NIC replaced |
| `usb` | USB devices by vendor:product, with count | a keyboard, stick or other device plugged in or removed |
| `firmware.bios` / `.bmc` / `.disk` | BIOS, iDRAC and disk firmware versions | firmware flashed (expected after an update, otherwise suspicious) |

**After planned hardware work** (replacing a disk, adding RAM, flashing firmware, opening
the cover), check the report, then run `healthcheck --accept`. It prints each change it
is accepting as an `ACPT` line, writes the new baseline, and moves the SEL position to the
newest record. Changes that were *not* planned are the point of these checks: investigate
before accepting.

What it cannot do:
- It is not tamper-proof against someone with root on the host: they can rewrite the
  baseline. The SEL lives in the iDRAC, though; clearing it is itself reported.
- Cover openings are only logged while the server has standby power (see `AC power loss`).
- A part swapped for one with the same serial (or a device that reports none) is not seen.
- It only looks when it runs. Nothing schedules it yet (see Possible next steps).

**Current state (Nov 2026)** on alphadovotica, so these are not mistaken for new problems:
- PSU 1 has no AC: every run reports `WARNING` with `PS Redundancy: Redundancy Lost` and
  `PSU 1: AC lost` (the open 2026-11-09 hardware inventory item). Each full power loss also
  re-logs PSU 1's "AC lost" in the SEL, which is how `AC power loss` is detected.
- `/` is 87 % full (57 GiB free): `WARN` at the default `FS_WARN=85`.
- The SEL already holds 5 cover openings (Oct 9, Oct 11 twice, Oct 30, Nov 1), a reseat of
  both drives (Oct 30) and 15 full power losses, from onboarding and the outages in the
  hardware inventory. The first `--accept` acknowledges them.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | OK |
| 1 | WARNING: at least one check at or above its warn level |
| 2 | CRITICAL: at least one check at or above its crit level |
| 3 | UNKNOWN: no temperature sensors readable, bad option/threshold, or SSH failed |

With several hosts, the script returns the **worst** result, ranked CRITICAL > WARNING > UNKNOWN > OK.

### Reading the output

```
== alphadovotica  2026-11-27 18:13:27 UTC ==
  OK    cpu     coretemp#0 Package id 0              42 C  (warn 80, crit 90)
  OK    inlet   bmc Inlet Temp                       22 C  (warn 35, crit 42)
  OK    exhaust bmc Exhaust Temp                     30 C  (warn 60, crit 70)
  OK    cpu     bmc CPU 1 Temp                       43 C  (warn 80, crit 90)
  OK    power   bmc DCMI instantaneous              143 W  (warn 880, crit 1000)
  INFO  power   bmc DCMI min / avg / max           85 / 169 / 413 W  (BMC sampling window)
  WARN  psu     bmc PS Redundancy                  Redundancy Lost
  WARN  psu     bmc PSU 1 [10.1]                   AC lost
  OK    psu     bmc PSU 2 [10.2]                   present, 1.20 A @ 126 V (~151 W in)
  OK    disk    megaraid,0 SSDSC2BB480G7R            23 C  (warn 50, crit 60)
  OK    smart   megaraid,0 SSDSC2BB480G7R          PASSED, life 96%, 70418 h, no bad sectors/errors
  OK    raid    sda PERC H730P Mini                state running, read-write
  OK    bay     bmc Drive 0                        Drive Present
  OK    bay     bmc chassis drive fault            false
  OK    kernel  disk/RAID errors this boot         none in kernel log
  WARN  fs      /                                   87% used, 57 GiB free, inodes 57%  (warn 85, crit 95)
  OK    fs      ext4 error counters                0 on dm-0, sda2
  OK    chassis bmc chassis cover                  closed (iDRAC intrusion sensor)
  OK    hw      dimm                               4 items match the baseline
  CRIT  hw      disk megaraid,1                    REMOVED: was SSDSC2BB480G7R BTDV...
  OK    sel     new SEL security events            none since 11/17/26 02:17:33 UTC (#2c)
  --    raid: ...                                     <- a source was skipped or limited, and why
RESULT alphadovotica: CRITICAL - 24 sensors (...); power 143 W (max 413), 4 checks (...); storage 10 checks (...); security 13 checks (...)
```

- `coretemp#0` / `coretemp#1` are CPU socket 0 and socket 1.
- `bmc ...` readings come from the iDRAC. Dell names each CPU probe just "Temp", so the
  script relabels them `CPU 1 Temp` / `CPU 2 Temp` using the IPMI entity ID (3.1, 3.2).
- `megaraid,N` is physical drive N behind the PERC controller.
- `PSU N [10.N]`: N is the PSU number, taken from IPMI entity 10.N (PSU 1 = `PS1` in the iDRAC).
- SEL lines show the event time as the iDRAC logged it and its record number (`#15`);
  `sudo ipmitool sel elist` shows the whole log.
- `INFO` lines are context and never change the result. `ACPT` lines appear only with
  `--accept`: changes being accepted into the new baseline.
- In `-q` mode each problem line starts with the hostname, so output from several hosts stays readable.

### Using it from cron

```cron
# every 10 min: append problems to a log (quiet mode prints nothing per check when all is OK)
*/10 * * * * /home/ubuntu/watchdogs.d/healthcheck -q >> /home/ubuntu/watchdogs.d/healthcheck.log 2>&1
```

To alert only on failure, use the exit code:

```bash
~/watchdogs.d/healthcheck -q > /tmp/healthcheck.txt || mail -s "HEALTH: $(hostname)" you@example.com < /tmp/healthcheck.txt
```

### Troubleshooting

| Symptom | Fix |
|---|---|
| `ipmi: cannot read BMC, needs root or passwordless sudo` | run as root, or give the user NOPASSWD sudo for `ipmitool` |
| `ipmi: no local BMC device` | no BMC, or kernel modules missing: `sudo modprobe ipmi_si ipmi_devintf` |
| `ipmi: ipmitool not installed` | `sudo apt install ipmitool` |
| `disk: smartctl not installed` | `sudo apt install smartmontools` |
| `disk: no devices from smartctl --scan-open` | needs root / passwordless sudo |
| `hw baseline: none in /var/lib/healthcheck` | run `healthcheck --accept` once the hardware is known-good |
| `baseline: accept: cannot write ...` | create the directory: `sudo install -d -o ubuntu -m 0750 /var/lib/healthcheck` (the playbook does this) |
| `security: 'X' not readable this run` | that source needs sudo; it is skipped, not reported as missing |
| `storage: kernel log not readable` | add the user to the `adm` group, or run with sudo |
| `ssh/remote run failed (exit 255)` | host unreachable, or key auth not set up (`BatchMode` means no password prompts) |
| Run is slow | `--no-disks` (SMART on RAID is the slowest part), `--no-security` or `--no-power`. Each external command has a 30 s timeout |
| `power: BMC reports no power reading` | the BMC has neither DCMI nor a `Pwr Consumption` sensor; PSU lines are still shown if available |

### Requirements

- `bash` 4.4 or newer (alphadovotica has 5.3), plus coreutils (`timeout`), `awk`, util-linux
  (`lsblk`, `findmnt`)
- Optional: `ipmitool`, `smartmontools`, `dmidecode`, `pciutils`, `usbutils`, `ethtool`,
  `nvidia-smi`. Each check is skipped cleanly if its tool is missing

### Possible next steps

- Schedule it (cron or a systemd timer) and alert on the exit code, or expose the RESULT
  through the Zabbix agent like the SSL VPN watchdog
- `perccli64` for the RAID virtual-disk state (optimal / degraded / rebuild)
- Fan speeds and fan redundancy from the iDRAC (`ipmitool sdr type fan`)
- Read the PSU rating from the FRU (`ipmitool fru`) to set the power thresholds automatically
- `--json` output for dashboards
