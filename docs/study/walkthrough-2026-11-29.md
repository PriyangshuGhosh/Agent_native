# Study notes, 2026-11-29: power-on to answer

Saved from a study session. Companion page: `docs/study/agentos-map.html` (open it in a browser; online copy:
https://claude.ai/artifact/YYZAYdGYhjpWGRWLECrRQw). It has the disk contents, repo → image table, a 10-step boot
stepper with the system state at each step, the dependency tree and a word decoder.

Path followed: the amd64 Debian image (`scripts/build-debian-img.sh`). There is **no GRUB** in this image: amd64 uses
systemd-boot, the Pi 5 uses its EEPROM loader. (Your Ubuntu laptop uses GRUB; the job is the same.)

---

## 1. How to learn the words (the strategy)

For every new word, answer three questions:
1. **What kind of thing is it?** A file (sits on disk), a program (runs), a setting (text a program reads), or a place (folder, socket)?
2. **Where does it live?** Its full path, and which drawer: boot partition, root partition, or only in memory.
3. **Who writes it, who reads it?** Which program/script made it, which program uses it; in our project, which repo file.

Example, `vmlinuz`: (1) a file, the Linux kernel, compressed; (2) `/vmlinuz` on the boot partition, 12 MB;
(3) `update-boot` copies it there, systemd-boot reads it and loads it into memory.

Method:
1. Learn the ~12-folder Linux map first (below).
2. Split names into parts: `agentd` = agent + d(aemon); `initrd` = initial RAM disk; `PARTUUID` = PARTition + Universally Unique ID.
3. Look at the real thing on your own laptop (commands below).
4. One boot stage per sitting.
5. Explain each stage back in your own words; get quizzed.
6. Keep a glossary: *word · plain meaning · where it lives · command to see it*.

Safe, read-only commands for the laptop:

| Command | Shows |
|---|---|
| `lsblk -o NAME,SIZE,FSTYPE,PARTUUID,MOUNTPOINTS` | the disk's drawers, their IDs, where each is opened |
| `ls -l /boot` | your own `vmlinuz-…` and `initrd.img-…` |
| `cat /proc/cmdline` | the options line your bootloader gave the kernel |
| `ls -l /sbin/init` | "init" is a shortcut to systemd |
| `lsinitramfs /boot/initrd.img \| head -30` | what's inside the starter kit |
| `findmnt -t ext4,vfat` | which drawers are mounted where |
| `pstree -p \| head -30` | family tree of running programs; 1 is systemd |
| `systemctl list-dependencies graphical.target \| head -40` | the dependency tree |
| `systemctl cat cron.service` | what a .service file looks like |
| `id` | your uid and groups |

Looking inside our image (read-only):
```sh
sfdisk -l build/debian-img/cua-agentos-amd64.img
MTOOLS_SKIP_CHECK=1 mdir -/ -i build/debian-img/cua-agentos-amd64.img@@1M ::
MTOOLS_SKIP_CHECK=1 mtype -i build/debian-img/cua-agentos-amd64.img@@1M ::/loader/entries/agentos.conf
debugfs -R "ls -l /usr/libexec/agentos" "build/debian-img/cua-agentos-amd64.img?offset=269484032"
debugfs -R "cat /etc/fstab" "build/debian-img/cua-agentos-amd64.img?offset=269484032"
```

## 2. Linux folders

| Folder | Plain meaning | In AgentOS |
|---|---|---|
| `/` | top of everything | the 4.2 GB root partition |
| `/boot` | kernel + starter kit as apt installed them | `vmlinuz-6.12.117+deb13-amd64` |
| `/boot/firmware` | where the boot partition is opened | `vmlinuz`, `loader/` |
| `/etc` | settings | `fstab`, `agentd/gemini.env`, `passwd` |
| `/usr/bin` | programs people run | `agentd` (3.8 MB) |
| `/usr/libexec` | helpers other programs run | `agentd-broker`, `agentos/people` |
| `/usr/lib/systemd/system` | systemd's job descriptions | `agentd.service`, `agentd.socket` |
| `/home` | people's folders | empty until first setup |
| `/var` | growing data: logs, state | `/var/log/agentd-broker/audit.jsonl` |
| `/run` | temporary, in memory | `/run/agentd.sock`, `/run/user/1000` |
| `/dev /proc /sys` | not real files: kernel's live view | `/proc/cmdline` |
| `/bin /sbin` | old names, shortcuts | `/bin → usr/bin` |

## 3. The story (office building)

1. **Power button** → the night guard (**firmware**, in a motherboard chip) checks the hardware and looks in the filing cabinet.
2. **Filing cabinet** = **disk**; drawers = **partitions**; small front drawer = **boot partition**.
3. **Receptionist** = **bootloader** (systemd-boot): reads the instruction card, wakes the manager, hands over the key ring.
4. **Manager** = **kernel**: controls rooms (memory), cabinet (disk), screen, keyboard, internet. Uses the key ring (**initrd**) to open the big drawer.
5. **Supervisor** = **systemd**: opens the departments (**services**) in order and restarts crashed ones.
6. **Front desk** = **login screen** (gdm) checks your password; your office = **desktop** (GNOME).
7. **Phone on your desk** = **console** (Agent app); phone line = **socket**.
8. **Agent department** = **agentd**; the **outside consultant** = **Gemini**, who only writes plans.
9. Work is checked step by step; helpers: your **personal assistant** (app runner, acts as you on your files) and the
   **locked supply-room clerk** (broker, fixed list of system jobs, asks you before risky ones).
10. The report comes back in plain words.

## 4. The recipe card, word by word

`loader/entries/agentos.conf` on the boot partition (written by `scripts/build-debian-img.sh:89-91`):
```
title   CUA-AgentOS
linux   /vmlinuz
initrd  /initrd.img
options root=PARTUUID=6e8c9b2a-1d7f-4c3e-9a51-0b2f7d4e8c11 rw console=ttyS0,115200 console=tty1
```
- `title`: the menu name.
- `linux /vmlinuz`: the kernel is the file `vmlinuz` (vm = virtual memory, linu = Linux, z = compressed) at the top of the boot partition.
- `initrd /initrd.img`: bring the starter kit, a tiny in-memory system with the drivers to open the real disk.
- `options`: instructions for the kernel:
  - `root=PARTUUID=6e8c…`: the real system is in the partition with this ID (drawer 2).
  - `rw`: open it read-write.
  - `console=ttyS0,115200`: print messages on the serial port (text cable) at 115200 speed; the test VM uses it.
  - `console=tty1`: and on the first screen.

One sentence: start Linux from `vmlinuz`, bring `initrd.img`, the real system is in partition `6e8c…`, let it write
there, and show messages on the serial cable and the screen.

## 5. Full walkthrough with code locations

```
 power on
   │ ① firmware (UEFI)            reads the partition table, finds the ESP
   │ ② systemd-boot (BOOTX64.EFI) reads loader/entries/agentos.conf
   │ ③ Linux kernel + initrd      initrd finds root by PARTUUID, mounts it, starts /sbin/init
   │ ④ systemd (PID 1)            mounts, sockets, agentd, broker, NetworkManager, gdm
   │ ⑤ gdm + PAM                  your password → your session → your app runner socket
   │ ⑥ "Agent" in the dock        kgx runs `agentd console`
   │ ⑦ agentd serve               routes: fixed → local model → Gemini
   │ ⑧ workflow                   parse → check → run → verify → (replan ≤3)
   ▼ ⑨ console                    JSON lines → plain words
```

**① Firmware.** UEFI reads the GPT, finds the partition with type GUID `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` (ESP),
and with no NVRAM entry loads the fallback `\EFI\BOOT\BOOTX64.EFI`.
- `scripts/build-debian-img.sh:119-124` partition table; `:115-116` FAT32 `AGENTOS`; `:88` copies systemd-boot to `EFI/BOOT/BOOTX64.EFI`.
- Pi 5: EEPROM loader reads the FAT partition (`:126-131`), `config.txt` (`:93-102`), `cmdline.txt` (`:103`).

**② systemd-boot.** `loader.conf` (`:89`: `default agentos.conf`, `timeout 0`), the entry (`:90-91`).
`rootfs/debian/usr/libexec/agentos/update-boot:20-21` copies the kernel and initrd onto the FAT partition (`.new` then
rename); called at build (`:68`) and by apt after kernel updates. Pi: lines 12-17.

**③ Kernel → initramfs → root.** Debian's `initramfs-tools` (`:32`): `/init` loads drivers (ahci, nvme, virtio_blk,
ext4), finds `root=PARTUUID=…`, mounts it, `switch_root`, execs `/sbin/init` → `/usr/lib/systemd/systemd`
(`systemd-sysv`, `:29`). Compare Module 9: on Alpine, our `agent-init` was PID 1.

**④ systemd.** `/etc/fstab` (`:76`), `set-default graphical.target` (`:72`), enabled units (`:70-71`).

| Unit | File | Job |
|---|---|---|
| `agentd-broker-recover.service` | `agentd/debian/` | finish or roll back half-done broker transactions |
| `agentos-key-import.service` | `rootfs/debian/usr/lib/systemd/system/` | move `gemini.env` from FAT to `/etc/agentd/gemini.env` 0600 (`import-key:17-27`), `Before=agentd.service` |
| `agentd.socket` | `agentd/debian/agentd.socket` | systemd creates `/run/agentd.sock`, 0660, group `agentd-users` |
| `agentd-broker.socket`, `agentd-approve.socket` | `agentd/debian/` | broker's two doors (agentd only / console only) |
| `agentd.service` | `agentd/debian/agentd.service` | `agentd serve` as DynamicUser, key via `EnvironmentFile=` |
| `gdm.service` | Debian | login screen |

Inside agentd: `agentd/src/main.rs:1415` `main()` → `serve()` (`main.rs:1069`): reads `AGENTD_MODEL`/`GEMINI_API_KEY`,
`Router::from_env` (`route.rs`), checks `LISTEN_FDS=1` (socket is fd 3), emits `AGENTD_READY` via `emit()`
(`main.rs:48`, `ts_ms` from `CLOCK_BOOTTIME` `main.rs:42`) to stdout → journald; then waits in `listener.incoming()`.

**⑤ Login.** First boot: gnome-initial-setup creates the account → `/etc/passwd` changes → `agentos-people.path` →
`agentos-people.service` → `rootfs/debian/usr/libexec/agentos/people` adds uid 1000-59999 to `agentd-users`.
Every boot: gdm → PAM (`pam_unix` checks `/etc/shadow`) → `pam_systemd` → logind → `user-runtime-dir@1000`
(`/run/user/1000`) → our drop-in `agentd/debian/user-runtime-dir@agentd-apps.conf` wants `agentd-apps@1000.socket`
(`/run/agentd-apps/1000.sock`; runner runs as you, `agentd-apps@.service: User=%i`). GNOME Shell; dock from
`rootfs/debian/etc/dconf/db/local.d/00-agentos`.

**⑥ Agent app.** `rootfs/debian/usr/share/applications/agentos-agent.desktop:5`: `Exec=kgx -- /usr/bin/agentd console`.
`main.rs:1379` `console()`: help, `wifi_prompt`, loop on `> `; `help`/`wifi` local, `status` → `/status`, anything else
connects to `/run/agentd.sock` (allowed by group `agentd-users`) and sends one line.

**⑦ Routing.** In `serve()`:
1. `peer_uid()` (`main.rs:862`, `SO_PEERCRED`) → `APPS_UID`; `runner_sock()` (`main.rs:847`) picks your runner only.
2. Reads ≤4096 bytes (`MAX_REQUEST`), 5 s timeout.
3. `/status` → `AGENTD_STATUS`, no model.
4. `route::fixed()` (`route.rs:237`): whole-request match after stripping filler → plan with no model (`PLANNER_ROUTE tier=deterministic`).
5. `router.plan()` (`route.rs:~80`): local model only classifies (if configured, not a repair, no change verb), else `gemini()` (`main.rs:950`).
6. `gemini()`: `PLANNER_PROMPT` (`main.rs:882`) + `apps_context()` (`main.rs:394`) + history + `planner_schema()` (`main.rs:930`).
   `gemini_req()` (`main.rs:995`): body in `/run/agentd/request.json`, `curl -K -` with the key on stdin, models in order,
   two rounds, `PLANNER_TRY` events, curl exit 6/7/28/60 → plain words, `CLOCK_WAIT` on exit 60 before time sync.

**⑧ Chat or task.**
- Chat: `chat_reply()` (`main.rs:1041`): `CHAT_REPLY` to your socket only; journal gets `TASK_COMPLETE` with `reply_chars`; history keeps 20 (`CHAT_MEMORY`).
- Task: `workflow()` (`main.rs:507`) → `parse_response()` (`main.rs:226`) → `check_directive()` (`main.rs:268`) →
  `TASK_START` → `run_step()` (`main.rs:437`) → e.g. `shell_call()` (`main.rs:381`) → `sock_call()` (`main.rs:408`) →
  `/run/agentd-apps/1000.sock` → `apps::runner()` (`apps.rs:1285`) → `apps::shell()` (`apps.rs:1139`, home folder,
  120 s, 16 KiB, logged in `ops.jsonl`) → `run_group()` (`main.rs:651`, own process group, SIGKILL on timeout/SIGUSR1).
  Verify: unpredictable actions need exit 0 + output; others must equal `expected_postcondition.output` → `STEP_VERIFIED`.
  Failure → `REPLAN_TRIGGERED`, up to `REPAIR_BUDGET = 3` (`main.rs:193`); broker refusal or your "no" is final.
  Privileged: `broker_call()` → `/run/agentd-broker.sock` → `agentd/src/bin/agentd-broker.rs`; approval:
  `APPROVAL_REQUIRED` → console `approve()` (`main.rs:1355`) → `/run/agentd-approve.sock` (agentd can't approve).
  End: `TASK_COMPLETE`, plus `WORKFLOW_COMPLETE` on success.

**⑨ Back on screen.** `Tee` (`main.rs:~1052`) writes every event to the journal and your socket. The console's
`describe()` (`main.rs:1187`) turns each JSON line into a sentence (control characters stripped from model text).
Connection drops → back at `> `.

On the AgentOS machine:
```sh
bootctl status                                  # ② which loader/entry booted
cat /proc/cmdline                               # ②→③ what the kernel was given
systemd-analyze critical-chain graphical.target # ④ boot order and timing
systemctl list-sockets | grep agentd            # ④ sockets held for agentd
ls -l /run/agentd.sock /run/agentd-apps/        # ⑤⑥ who may talk
id                                              # ⑤ in agentd-users?
journalctl -u agentd -o cat -f                  # ⑦⑧ raw JSON events
sudo agentd ask disk space                      # ⑦ same path, raw JSON
```

Quick check:
1. Why does the image boot with no NVRAM boot entry? Name the file and line.
2. Which kernel feature tells agentd who sent a request, and where is it read?
3. A chat reply shows on screen but not in the journal: which two variables in `serve()` do that?
4. Gemini returns step `(2, "pipe")` with target `/usr/bin/rm`: which function rejects it, and what does the console show?

Not checked from source: Debian's own parts (initramfs-tools, gdm, PAM, logind). Lines marked `~` are approximate.
