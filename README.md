# watchdogs.d

Small, dependency-free scripts for checking a server's health quickly in an emergency.
Each one prints a readable report and exits with a Nagios-style status code, so it
works both by hand and from cron or monitoring.

| Script | What it checks |
|---|---|
| [`healthcheck`](#healthcheck) | CPU, iDRAC/BMC (inlet/exhaust), disk and GPU temperatures, plus power draw (watts) and PSU health |

Location: `alphadovotica:/home/ubuntu/watchdogs.d/`

Source of truth: `dovoticaansibleplaybooks/servers/alphadovotica/files/watchdogs.d/` in the
ansible-playbooks repo, deployed by `init.yml` (`--tags watchdogs`). Edit it there; edits
made on the host are overwritten on the next run.

---

## healthcheck

Called `temperature_watchdog` until 2026-11-27, renamed once it also checked power and PSUs.

### TL;DR

```bash
~/watchdogs.d/healthcheck          # full report for this machine
~/watchdogs.d/healthcheck -q       # only problems + one RESULT line
```

Look at the last line:

```
RESULT alphadovotica: OK - 24 sensors (0 warn, 0 crit), hottest 37 C (cpu coretemp#0 Package id 0); power 145 W (max 413), 4 power checks (0 warn, 0 crit)
```

`OK` means you can stop worrying. `WARNING` or `CRITICAL` means read the lines marked
`WARN` or `CRIT` above it.

### What it reads

| Source | How | Needs root / sudo? |
|---|---|---|
| CPU cores and packages, NVMe, some GPUs, chipset | kernel sysfs (`/sys/class/hwmon`, fallback `/sys/class/thermal`). No `lm-sensors` needed | no |
| iDRAC / BMC: **inlet**, **exhaust**, CPU | `ipmitool sdr type temperature` | yes |
| iDRAC / BMC: **total power draw** (watts; also min / avg / max) | `ipmitool dcmi power reading`, fallback the `Pwr Consumption` sensor | yes |
| iDRAC / BMC: **each PSU** (state, input current and voltage) and **PSU redundancy** | `ipmitool sdr type "Power Supply"` / `Current` / `Voltage` | yes |
| Disks, including drives **behind the PERC RAID controller** | `smartctl --scan-open` + `smartctl -i -A` (handles `megaraid,N`) | yes |
| NVIDIA GPUs | `nvidia-smi` (skipped if not installed) | no |

Without root, the script uses passwordless `sudo -n`. It never prompts for a password.
If neither root nor `sudo -n` works, it skips the iDRAC and disk checks, prints a `--` line
saying why, and still reports the CPU sensors.

On alphadovotica (Dell PowerEdge R630, PERC H730P Mini, 2 sockets) a full run reads 24
temperature sensors and 4 power checks in about 4 seconds. Each `ipmitool sdr type ...`
call normally re-reads the iDRAC's sensor list (~1.3 s), so when the power checks run the
script dumps that list once to a private temp dir (`ipmitool sdr dump`, then `-S`) and
deletes it on exit, Ctrl-C or SIGTERM. Readings are still live; only the list is cached.

### Options

```
healthcheck [options] [host ...]

  no host            check this machine
  host ...           run on each host over SSH and collect the results

  -q, --quiet        print only sensors that are not OK, plus one RESULT line per host
  -w, --watch SECS   repeat every SECS seconds until Ctrl-C
  -f, --hosts FILE   read hosts from FILE (one per line, # comments allowed)
      --no-ipmi      skip iDRAC/BMC sensors (temperatures and power)
      --no-power     skip iDRAC power draw and PSU checks
      --no-disks     skip SMART disk temps (the slowest part on RAID boxes)
      --no-sudo      never call sudo (only unprivileged sources are read)
  -h, --help         show built-in help
```

### Examples

```bash
# Is anything hot right now?
~/watchdogs.d/healthcheck -q

# Watch it live while you fix a fan or the AC (Ctrl-C to stop)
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
```

### Checking other hosts

Hosts given on the command line are reached with plain `ssh` (`BatchMode=yes`, 10-second
connect timeout). It uses your normal `~/.ssh/config`, so aliases, users and keys work as usual.
The script **sends a copy of itself** to each host, runs it from a temp file, and deletes it,
so **nothing needs to be installed on the remote hosts** except `bash`. Thresholds and options
are passed along to each host.

The remote user needs passwordless `sudo` (or must be root) to read the iDRAC and disks there.
A host that can't be reached is reported as `UNKNOWN` and the other hosts are still checked:

```
RESULT no-such-host.invalid: UNKNOWN - ssh/remote run failed (exit 255)
```

### Thresholds

All values are whole degrees C. Override any of them with an environment variable.

| Kind | Warn | Crit | Variables |
|---|---|---|---|
| CPU | 80 | 90 | `CPU_WARN` `CPU_CRIT` |
| Inlet (front intake air) | 35 | 42 | `INLET_WARN` `INLET_CRIT` |
| Exhaust (rear outlet air) | 60 | 70 | `EXHAUST_WARN` `EXHAUST_CRIT` |
| SATA/SAS disk | 50 | 60 | `DISK_WARN` `DISK_CRIT` |
| NVMe | 70 | 80 | `NVME_WARN` `NVME_CRIT` |
| GPU | 80 | 90 | `GPU_WARN` `GPU_CRIT` |
| Other (chipset, board, DIMMs, ...) | 75 | 90 | `OTHER_WARN` `OTHER_CRIT` |
| **Power** (total draw, watts) | 880 | 1000 | `POWER_WARN` `POWER_CRIT` |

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
| Inlet | ~18 C |
| Exhaust | ~26 C |
| CPU packages | ~36-38 C |
| CPU cores | ~25-31 C |
| SSDs (behind PERC) | ~19-20 C |
| Power draw | ~140-150 W idle, peaks up to ~413 W |

### Power checks

Read from the iDRAC, so they need the same root / `sudo -n` as the other iDRAC readings.
`--no-ipmi` skips them along with the iDRAC temperatures; `--no-power` skips only them.

| Line | What it shows | When it is not OK |
|---|---|---|
| `power bmc DCMI instantaneous` | total draw of the whole server, watts | at or above `POWER_WARN` / `POWER_CRIT` |
| `INFO power bmc DCMI min / avg / max` | the iDRAC's own statistics, for context | never (shown in the full report only, not with `-q`) |
| `psu bmc PS Redundancy` | whether the PSUs can cover for each other | `Redundancy Lost` / `Degraded` -> WARN |
| `psu bmc PSU N [10.N]` | each power supply's state, input current and voltage, and their product (`~W in`) | AC lost, input out of range, predictive failure, config error -> WARN; failure detected -> CRIT |

As with temperatures, if the iDRAC marks one of these sensors `nc` / `cr`, the script reports at
least WARN / CRIT. The `RESULT` line keeps the temperature counts and adds the power
summary after a `;`, so tools that only read the start of the line still work.

The power thresholds assume **one** 1100 W PSU (alphadovotica's PSUs are
`PWR SPLY,1100W,RDNT,DELTA`), because the server has to keep running on one PSU when the
other one fails. WARN at 880 W is 80 % of that and CRIT at 1000 W leaves a margin, since
these PSUs deliver a little less than 1100 W on ~120 V mains. For other hardware, set
`POWER_WARN` / `POWER_CRIT` to match the rating of a single PSU.

The DCMI min / avg / max cover the iDRAC's own sampling window. On the R630 the reported
"Sampling period" (1 second) doesn't match the values, so treat them as "recent", not as an
exact time range.

**Known state (Nov 2026):** PSU 1 on alphadovotica has no AC, so every run currently reports
`WARNING` with `PS Redundancy: Redundancy Lost` and `PSU 1: AC lost`. This is the open
item from 2026-11-09 in the hardware inventory, not a script bug. It clears once PSU 1 is
connected to a live outlet or UPS.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | OK |
| 1 | WARNING: at least one sensor at or above its warn threshold, or a PSU problem (see Power checks) |
| 2 | CRITICAL: at least one sensor at or above its crit threshold |
| 3 | UNKNOWN: no sensors readable, bad option/threshold, or SSH failed |

With several hosts, the script returns the **worst** result, ranked CRITICAL > WARNING > UNKNOWN > OK.

### Reading the output

```
== alphadovotica  2026-11-20 04:17:22 UTC ==
  OK    cpu     coretemp#0 Package id 0              37 C  (warn 80, crit 90)
  OK    inlet   bmc Inlet Temp                       18 C  (warn 35, crit 42)
  OK    exhaust bmc Exhaust Temp                     26 C  (warn 60, crit 70)
  OK    cpu     bmc CPU 1 Temp                       37 C  (warn 80, crit 90)
  OK    power   bmc DCMI instantaneous              145 W  (warn 880, crit 1000)
  INFO  power   bmc DCMI min / avg / max           85 / 169 / 413 W  (BMC sampling window)
  WARN  psu     bmc PS Redundancy                  Redundancy Lost
  WARN  psu     bmc PSU 1 [10.1]                   AC lost
  OK    psu     bmc PSU 2 [10.2]                   present, 1.20 A @ 126 V (~151 W in)
  OK    disk    megaraid,0 SSDSC2BB480G7R            19 C  (warn 50, crit 60)
  --    ipmi: ...                                     <- a source was skipped, and why
RESULT alphadovotica: WARNING - 24 sensors (0 warn, 0 crit), hottest 37 C (...); power 145 W (max 413), 4 power checks (2 warn, 0 crit)
```

- `coretemp#0` / `coretemp#1` are CPU socket 0 and socket 1.
- `bmc ...` readings come from the iDRAC. Dell names each CPU probe just "Temp", so the
  script relabels them `CPU 1 Temp` / `CPU 2 Temp` using the IPMI entity ID (3.1, 3.2).
- `megaraid,N` is physical drive N behind the PERC controller.
- `PSU N [10.N]`: N is the PSU number, taken from IPMI entity 10.N (PSU 1 = `PS1` in the iDRAC).
- In `-q` mode each problem line starts with the hostname, so output from several hosts stays readable.

### Using it from cron

```cron
# every 10 min: append problems to a log (quiet mode prints nothing per sensor when all is OK)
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
| `ssh/remote run failed (exit 255)` | host unreachable, or key auth not set up (`BatchMode` means no password prompts) |
| Run is slow | `--no-disks` (SMART on RAID is the slowest part), or `--no-power`. Each external command has a 30 s timeout |
| `power: BMC reports no power reading` | the BMC has neither DCMI nor a `Pwr Consumption` sensor; PSU lines are still shown if available |
| iDRAC readings only | the iDRAC web UI or `racadm` also shows them, plus fans |

### Requirements

- `bash` 4.4 or newer (alphadovotica has 5.3), plus coreutils (`timeout`) and `awk`
- Optional: `ipmitool`, `smartmontools`, `nvidia-smi`. Each check is skipped cleanly if its tool is missing

### Possible next steps

- Fan speed from the iDRAC (`ipmitool sdr type fan`)
- Read the PSU rating from the FRU (`ipmitool fru`) to set the power thresholds automatically
- `--json` output for dashboards
- More checks in `healthcheck` itself (disk space, RAID health, ...), each as its own
  `check_*` source with a `--no-*` flag, keeping the conventions: readable report,
  `RESULT` line last, Nagios exit codes, safe without root
