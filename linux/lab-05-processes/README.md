# Lab 05: Processes and systemd

**Date:** 2026-12-01
**Commands used:** `ps`, `top`, `htop`, `pgrep`, `pkill`, `kill`, `pstree`, `nice`, `renice`, `systemctl`, `journalctl`, `/proc`

## Objective

Understand how the Linux kernel manages processes: list them, inspect them via `/proc`, send signals, manage priorities, and control long-running work via systemd units and timers.

## Environment

- Ubuntu Server (VirtualBox VM)
- User: `javi`
- Connected via SSH from Windows PowerShell (`ssh -p 2222 javi@127.0.0.1`)

---

## Checkpoint 1 — `ps aux --sort=-%cpu | head -6`

```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
javi        1391  0.7  0.2  18688  7680 ?        S    21:25   0:04 sshd-session: javi@pts/0
root           1  0.6  0.4  25088 16292 ?        Ss   21:25   0:04 /usr/lib/systemd/systemd --switched-root --system --deserialize=55
root          67  0.3  0.0      0     0 ?        I    21:25   0:02 [kworker/1:2-events]
root          84  0.2  0.0      0     0 ?        I    21:25   0:01 [kworker/0:2-events]
root        1016  0.1  1.2 1886392 42176 ?       Ssl  21:25   0:01 /usr/lib/snapd/snapd
```

**What the numbers actually mean:**

- `%CPU` in `ps aux` is the average over the process lifetime, not the instantaneous value.
- PID 1 is `systemd` with `STAT Ss` — `S` = sleeping (waiting for events), `s` = session leader.
- `[kworker/1:2-events]` with brackets and `STAT I` — kernel threads. No userspace, no `cmdline`. `I` = idle kernel thread.
- `snapd`: VSZ 1.8 GB vs RSS 42 MB — virtual address space reserved is not the same as resident memory used.

---

## Checkpoint 2 — `/proc` inspection

### First pass (`/proc/$$/status | head -10`)

```
Name:   bash
Umask:  0002
State:  S (sleeping)
Tgid:   1392
Ngid:   0
Pid:    1392
PPid:   1391
TracerPid:      0
Uid:    1000    1000    1000    1000
Gid:    1000    1000    1000    1000
```

`cat /proc/$$/cmdline` → `-bash` (leading hyphen marks a **login shell**).

`ls -l /proc/$$/fd` →

```
0 -> /dev/pts/0
1 -> /dev/pts/0
2 -> /dev/pts/0
255 -> /dev/pts/0
```

All file descriptors point to the same TTY device.

### Enriched pass

`grep -E '^(Name|State|PPid|Threads|VmRSS|SigQ|SigBlk|CapEff|CapBnd)' /proc/$$/status`

```
Name:   bash
State:  S (sleeping)
PPid:   1391
VmRSS:      6016 kB
Threads:        1
SigQ:   0/5727
SigBlk: 0000000000010000
CapEff: 0000000000000000
CapBnd: 000001ffffffffff
```

**Analysis:**

| Field | Value | Meaning |
|---|---|---|
| `CapEff` | `0000000000000000` | All effective capabilities = 0. No `CAP_SYS_PTRACE` → cannot inspect root-owned processes. |
| `CapBnd` | `000001ffffffffff` | All 41 capabilities allowed in the bounding set (max theoretical). |
| `SigBlk` | `0000000000010000` | Bit 16 → `SIGCHLD` (signal 17) blocked while bash manages children. |
| `Threads` | `1` | Single-threaded shell. |
| `VmRSS` | `6016 kB` | ~6 MB resident memory. |

**Security model in one sentence:** bounding set = the maximum a process could ever gain; effective set = what it has right now. `sudo` temporarily elevates specific capabilities for the duration of a command, then drops them.

This is exactly why `ls /proc/<root-owner-PID>/cwd` fails as user `javi`: it requires `CAP_SYS_PTRACE`, which `CapEff = 0` denies.

---

## Checkpoint 3 — process tree

### `pstree -p | head -40`

```
systemd(1)-+-ModemManager(1141)-+-{ModemManager}(1186)
           |                    |-{ModemManager}(1189)
           |                    `-{ModemManager}(1193)
           |-VBoxService(1110)-+-{VBoxService}(1115)
           |                   |-{VBoxService}(1116)
           |-agetty(1068)
           |-apt.systemd.dai(2257)---apt.systemd.dai(2262)---unattended-upgr(2303)-+-unattended-upgr(2859)---unattended-upgr(2950)
           |                                                                       |-{unattended-upgr}(2354)
           |-bash(2238)---sleep(2945)
           |-chronyd-starter(1001)---chronyd(1098)---chronyd(1159)
           |-cron(1002)
           |-dbus-daemon(1003)
           |-multipathd(567)-+-{multipathd}(572)
           |-networkd-dispat(1010)
           |-packagekitd(2979)-+-{packagekitd}(2982)
           |-polkitd(1011)-+-{polkitd}(1114)
           |-rsyslogd(1062)-+-{rsyslogd}(1095)
           |-snapd(1016)-+-{snapd}(1091)
```

**Observations:**

- `{proc}(PID)` inside braces = threads of the parent process. Equivalent to `ps -L` or the `Threads` field in `/proc/PID/status`.
- `apt.systemd.dai(...)---unattended-upgr(...)` — a systemd timer (`apt-daily.timer` / `apt-daily-upgrade.timer`) firing a transient unit. The modern cron.
- `bash(2238)---sleep(2945)` — turned out to be a leak from my own `lab05-dummy.service` unit (see "The leaky unit" below).
- `head -40` cut off the tree before `sshd` (alphabetical order). Lesson: when filtering with `head`, verify you're not truncating what you're looking for.

### `pstree -p | grep -E "sshd|sshd-session"`

```
|-sshd(2990)
|-sshd-session(1268)---sshd-session(1391)---bash(1392)-+-grep(10026)
```

Full genealogy: `sshd(2990)` = socket-activation listener → `sshd-session(1268)` = my login session (accepted password from 10.0.2.2 = VirtualBox NAT) → `sshd-session(1391)` = intermediate → `bash(1392)` = my shell → `grep(10026)` = the grep of the pipe itself, caught mid-execution.

### `systemctl list-timers --all` (19 timers listed)

Key timers and why they matter:

| Timer | Purpose | Why a SRE cares |
|---|---|---|
| `apt-daily.timer` / `apt-daily-upgrade.timer` | Package upgrades | The `apt.systemd.dai` tree in `pstree` |
| `logrotate.timer` | Log rotation | Without it, `/var/log` fills the disk |
| `systemd-tmpfiles-clean.timer` | Clean `/tmp`, `/run` | Cleans stale files like my `/tmp/lab05.log` |
| `sysstat-collect.timer` / `-rotate` / `-summary` | `sar` metrics | Historical observability — pre-Prometheus |
| `fwupd-refresh.timer` | Firmware refresh | — |

`systemctl list-timers --all` is the modern equivalent of `crontab -l` + `systemctl status`. A timer with `LAST = -` and a large `PASSED` value signals broken automation.

---

## Checkpoint 4 — signals

```bash
sleep 300 &
P1=$!
sleep 300 &
P2=$!
ps -o pid,ppid,stat,ni,cmd -p $P1,$P2
```

```
    PID    PPID STAT  NI CMD
   8285    1392 S      0 sleep 300
   8301    1392 S      0 sleep 300
```

**`kill -TERM $P1` (educational termination):**

```
[2]-  Terminated                 sleep 300
    PID STAT CMD
2620 sleep 300
8264 sleep 5
8301 sleep 300
```

`$P1` (8285) is gone. Survivors: `2620` (leak from a previous failed `& &`) and `8264` (the `sleep 5` inside my own service loop).

**`kill -STOP $P2` (pause — not catchable):**

```
    PID STAT CMD
   8301 T    sleep 300
State:  T (stopped)
```

**`kill -CONT $P2` (resume):**

```
    PID STAT CMD
   8301 S    sleep 300
```

**`kill -9 $P2` (brutal):**

```
[3]+  Killed                     sleep 300
```

**Key distinction:**

- `S` = interruptible sleep (waiting, can be woken by signals)
- `T` = stopped by `SIGSTOP` or `SIGTSTP` (not catchable, not delivered until `SIGCONT`)

**Golden rule:** `SIGTERM` first, wait, `SIGKILL` only if it doesn't die. `kill -9` leaves stale locks, half-written files, dangling connections.

---

## Checkpoint 5 — systemd unit + journal

### Unit file (versioned at `systemd/lab05-dummy.service`)

```ini
[Unit]
Description=Lab05 dummy service
After=network.target

[Service]
Type=simple
ExecStart=/bin/bash -c 'while true; do echo "tick $(date)" >> /tmp/lab05.log; sleep 5; done'
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### `systemctl status lab05-dummy`

```
● lab05-dummy.service - Lab05 dummy service
     Loaded: loaded (/etc/systemd/system/lab05-dummy.service; disabled; preset: enabled)
     Active: active (running) since Tue 2026-12-01 21:43:22 UTC; 28ms ago
 Invocation: 7a15ebb0ec424dcab705ea3d486955fc
   Main PID: 2071 (bash)
      Tasks: 2 (limit: 1718)
     Memory: 864K (peak: 2M)
        CPU: 19ms
     CGroup: /system.slice/lab05-dummy.service
             ├─2071 /bin/bash -c "while true; do echo \"tick \$(date)\" >> /tmp/lab05.log; sleep 5; done"
             └─2079 date
```

### `journalctl -u lab05-dummy -n 5 --no-pager`

```
dic 01 21:43:22 devops-lab systemd[1]: Started lab05-dummy.service - Lab05 dummy service.
dic 01 21:43:50 devops-lab systemd[1]: Stopping lab05-dummy.service - Lab05 dummy service...
dic 01 21:43:50 devops-lab systemd[1]: lab05-dummy.service: Deactivated successfully.
dic 01 21:43:50 devops-lab systemd[1]: Stopped lab05-dummy.service - Lab05 dummy service.
dic 01 21:43:51 devops-lab systemd[1]: Started lab05-dummy.service - Lab05 dummy service.
```

`Restart=on-failure` mirrors Kubernetes' `restartPolicy` — automatic recovery is the SRE default for any long-running service.

---

## Bonus — nice and renice

```bash
nice -n 10 sleep 300 &
PID=$!
ps -o pid,ni,cmd -p $PID
sudo renice -n 5 -p $PID
ps -o pid,ni,cmd -p $PID
kill $PID
```

```
    PID  NI CMD
   9875  10 sleep 300
9875 (process ID) old priority 10, new priority 5
    PID  NI CMD
   9875   5 sleep 300
```

`nice` ranges from -20 (maximum priority, needs root) to +19 (minimum). Lowering `nice` requires `CAP_SYS_NICE`, hence `sudo`.

---

## Bonus — socket activation of sshd

`systemctl status ssh` shows a non-obvious pattern:

```
Loaded: loaded (/usr/lib/systemd/system/ssh.service; disabled; preset: enabled)
Active: active (running) since Tue 2026-12-01 21:25:35 UTC
TriggeredBy: ● ssh.socket
```

**`disabled` yet `active`.** How? Socket activation. `ssh.socket` listens on port 22; when a connection arrives, systemd starts `ssh.service` on demand. The unit doesn't need to be enabled at boot because the socket is. Modern systemd pattern — same idea as `inetd`, done right.

**Consequence:** `systemctl stop ssh` would kill the current session but the socket would restart it on the next connection attempt. Never run it on the machine you're SSH'd into.

---

## The leaky unit (bug found, fix planned for Lab 06)

`pstree` revealed `bash(2238)---sleep(2945)` that was not my shell (1392). Investigation:

```bash
ps -p 2238 -o pid,ppid,user,lstart,cmd
```

```
    PID    PPID USER                      STARTED CMD
   2238       1 root     mar dic  1 21:43:50 2026 /bin/bash -c while true; do echo "tick $(date)" >> /tmp/lab05.log; sleep 5; done
```

**Diagnosis:** PID 2238 was the `ExecStart` shell of `lab05-dummy.service`, orphaned (`PPID=1`, adopted by systemd) and still writing `tick` to `/tmp/lab05.log` at 21:51:52 — long after the service was stopped.

**Root cause:** `Type=simple` + `ExecStart=/bin/bash -c 'while ...'` — systemd sends `SIGTERM` to the main bash PID; that bash dies, but the inner shell executing the `while` is reparented to PID 1 and keeps running.

**Fix (to apply in Lab 06):**

- Move the loop to an external script `/usr/local/bin/lab05-tick.sh`
- Add `KillMode=control-group` to the unit
- Then systemd kills the whole cgroup on stop, no orphan survives

---

## `/proc` permissions and `CAP_SYS_PTRACE` — the smoking gun

```bash
cat /proc/2238/cmdline          # succeeded
ls /proc/2238/cwd               # Permission denied
ls /proc/2238/fd                # Permission denied
```

`/proc/PID/cmdline` is mode 444 (world-readable). But reading the targets of `cwd` and `fd` symlinks requires `ptrace` access — same UID or `CAP_SYS_PTRACE`. My user `javi` has `CapEff = 0000000000000000` (no capabilities) so root processes are opaque to `cwd`/`fd` inspection.

This is why `ps` shows everyone's `cmdline` but `lsof -p <root-PID>` needs `sudo`. Without this restriction, any user could read the full environment of any process, including secrets passed via env vars.

---

## Cleanup log

```
sudo kill -TERM 2238               # "No such process" (already dead from earlier attempt)
sudo systemctl stop lab05-dummy    # ok
sudo systemctl disable lab05-dummy # "Removed '/etc/systemd/system/multi-user.target.wants/lab05-dummy.service'"
kill 2620                          # silent (the `nice` leak)
```

Verification:

```
pgrep -af lab05    # empty
pgrep -a sleep     # empty
sudo tail -3 /tmp/lab05.log
# tick mar 01 dic 2026 21:51:42 UTC
# tick mar 01 dic 2026 21:51:47 UTC
# tick mar 01 dic 2026 21:51:52 UTC
```

Last `tick` at 21:51:52 confirms the orphan stopped writing. Clean state.

---

## Errors found (honest list)

1. `kill -TERM <PID_primero>` → `syntax error near unexpected token 'newline'`. Placeholders in `<...>` are documentation, not literals. Substitute the actual PID or use `$!` to capture the last background PID automatically.

2. `nice -n 10 sleep 300 & &` — double ampersand. The first `&` launched the process; the second caused a syntax error. But the process survived (PID 2620, detected later via `pgrep -a sleep`). Lesson: after any shell error, always `pgrep` to check for orphan processes.

3. `[Service] ... ExecStart=...` pasted into the shell → `[Service]: command not found`. Unit files are configuration files, not shell scripts. They belong inside `nano`/`vim`, never in the terminal.

4. `ps aux --sort=-%cpu | head` — first interpretation was shallow ("the top process is me"). Missed three findings: `%CPU` is average, PID 1 is session leader, brackets denote kernel threads, VSZ ≠ RSS.

5. `pstree -p | head -40` — cut off `sshd` because the tree is alphabetical. Lesson: verify filters with `grep` to confirm what you're looking for isn't past the cutoff.

---

## Conclusions

- `ps aux` and `top` answer different questions: `ps` gives a snapshot with lifetime-averaged CPU; `top` gives instantaneous values. Knowing which is which changes how you debug.
- `/proc` is not magic — it's a filesystem, and it's restricted by capabilities. `CapEff = 0` explains in one line why `ls /proc/<root-PID>/cwd` fails and why `sudo lsof -p <root-PID>` works. That's the model to keep in mind forever.
- Systemd is the source of truth for long-running work. A service is not "running" or "stopped" — it's `active`, `failed`, `activating`, or `inactive` with sub-states. Timers are the modern cron; socket activation changes how services boot. This is not optional knowledge for SRE.
- The `Type=simple` + `bash -c 'while ...'` pattern is leaky. A well-designed unit uses `KillMode=control-group` and an external script. Fix scheduled for Lab 06.
- The best lesson came from a bug I found by accident. A simple `pstree` exposed a real orphan; chasing it taught `ps -o lstart,user`, `/proc` permissions, and `CAP_SYS_PTRACE` — three things no tutorial gives you in one sitting.
README_END
