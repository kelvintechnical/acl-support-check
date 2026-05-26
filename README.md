# Lab: Check ACL Support — `mount`, `findmnt`, and the `acl` / `noacl` story

- **Series:** linux-ops-mastery — RHCSA Permissions, Special Bits & ACLs
- **Subjects covered:** POSIX ACL prerequisites, how the kernel and VFS expose ACL capability, reading mount options with `mount` and `findmnt`, `acl` vs `noacl` on ext4 and XFS, loopback ext4 for a clean teaching mount, correlating `tune2fs` default mount options with runtime behavior
- **Career arcs covered:** RHCSA (EX200 storage and permissions tasks assume ACL-capable filesystems), RHCE (Ansible `acl` module fails fast when the FS cannot store ACLs), SRE (NFS and shared-storage incidents often trace to `noacl` or stale mount options), DevOps (CI runners on custom images sometimes ship fstab lines that omit `acl` on ext4), AI/MLOps (dataset volumes on ext4 loop devices for training sandboxes need the same checks as production)
- **Prerequisite:** Comfort with `mount`, `umount`, `df`, and basic `fstab` concepts (RHCSA storage fundamentals)
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 baseline inspection · 2–3 interpret root filesystem mount options · 4–5 build a tiny ext4 loop mount with explicit `acl` · 6 capstone checklist plus cleanup

---

## Objective

Before you run `setfacl`, you must know whether the underlying filesystem **accepts** extended ACL entries. On Linux this is not a mystery: the answer is encoded in **mount options** (and, for ext family filesystems, sometimes in **default options** baked into the superblock). By the end of this lab you can answer, in under thirty seconds, *"Is this path on a filesystem that can store POSIX ACLs?"* — using only tools that already exist on a stock RHEL 9 system.

The capstone is an exam-realistic mental checklist: inspect `/`, inspect a lab mount you control, document what you would change in `fstab` if ACLs were disabled, and tear the lab mount down cleanly.

> **Lab safety note:** Tasks that create a loop-backed ext4 use a small sparse file under `/root/acl-lab`. Nothing touches production data. Always `umount` before deleting the backing file.

---

## Concept: ACLs Live *Below* `chmod` — But Only If the Mount Says Yes

Traditional Unix permissions are three triplets (user / group / other) on the inode. **POSIX ACLs** attach *additional* access-control rows (named users, named groups, mask, default rows on directories) in extended attributes space. The kernel refuses to store those rows if the filesystem is mounted in a mode that disables ACL plumbing.

```
   ┌─────────────────────────────────────────────────────────────┐
   │  Pathname (/data/report.txt)                                 │
   ├─────────────────────────────────────────────────────────────┤
   │  VFS layer  —  open(), read(), chmod(), setxattr()          │
   ├─────────────────────────────────────────────────────────────┤
   │  Concrete FS driver (ext4, xfs, btrfs, …)                   │
   │     └── implements "can I persist POSIX ACL xattrs?"        │
   ├─────────────────────────────────────────────────────────────┤
   │  Block device (disk, LV, loop file, NFS export, …)           │
   └─────────────────────────────────────────────────────────────┘

   Mount option axis you care about today:
      ext4:  explicit `acl` in mount options (or defaults from tune2fs)
      xfs:   ACLs on unless `noacl` appears in the mount option string
```

You are not "enabling ACLs in the shell." You are confirming the **mounted instance** of the filesystem exposes the feature.

> **Why this matters:** RHCSA-style tasks assume you can run `getfacl` / `setfacl`. If someone mounted ext4 with `noacl` (or forgot `acl` where their policy requires it), every ACL command *looks* like it should work — until you get I/O errors or silently ineffective entries. Platform engineers catch this in minutes; beginners burn an hour blaming `setfacl`.

---

## 📜 Why ACL Support Checks Exist — The Story

Unix permissions were simple on small machines: one owner, one primary group, everyone else. As workstations joined networks, sites needed **finer sharing** without multiplying Unix groups for every cross-team folder. Research into richer access models fed into POSIX drafts for access control lists; Linux gained practical POSIX ACL support for mainstream filesystems over several kernel generations as extended-attribute infrastructure matured.

The important lesson for operators is historical but practical: ACLs were never a separate "product" bolted onto Linux — they became a **contract between the VFS, the filesystem driver, and mount options**. That is why two servers with "the same" ext4 image can behave differently: one `fstab` line includes `acl`, another omits it. It is also why XFS documentation emphasizes `noacl` as the opt-out switch: the driver assumes modern ACL semantics unless you explicitly disable them.

Enterprise Linux (RHEL and its rebuilds) defaults to filesystem choices where ACLs are expected to work on local disks. The RHCSA candidate still learns the inspection ritual because **NFS**, **container bind mounts**, **rescue environments**, and **hand-rolled fstab** reintroduce variation. The mount table is the source of truth.

> **The point of the story:** ACL troubleshooting starts at the mount, not at the user name. The habit you are building today prevents entire categories of permission tickets.

---

## 👪 The ACL-Prerequisite Family — Who Lives There

### Read-only inspectors

| Tool | What it tells you |
|---|---|
| `findmnt` | Canonical tree view; `-o OPTIONS` prints the option string you must read |
| `mount` | Legacy / quick grep; same kernel data, different formatting |
| `tune2fs -l` (ext family) | **Default mount options** stored in the superblock |
| `xfs_info` / `mkfs.xfs` output | XFS geometry and feature bits at format time (ACL behavior mostly mount-time) |

### Mount-option tokens that matter today

| Token | Typical meaning |
|---|---|
| `acl` | ext4: request POSIX ACL handling (when not implied by defaults) |
| `noacl` | XFS: disable extended ACL evaluation for that mount instance |
| *(absence of `noacl` on xfs)* | ACL-capable mount (modern default) |

### When to escalate beyond this lab

| Signal | Next step |
|---|---|
| NFS export | Check server export options and `nfs4_getfacl` behavior (Lab 54) |
| Immutable / read-only root | You may only *read* options; practice loop mounts |
| SELinux denials | `ausearch -m avc` — orthogonal to POSIX ACL mount state |

> **The point of the family tree:** `findmnt` answers *runtime truth*. `tune2fs` answers *what ext4 will try to apply next mount*. Both belong in your playbook.

---

## 🔬 The Anatomy of `findmnt -o TARGET,OPTIONS` — In One Diagram

```
$ findmnt -n -o TARGET,OPTIONS /
/   rw,seclabel,relatime
│   └───┬────┘ └──┬──────┘
│       │        └─ comma-separated mount flags (what you grep for `noacl`)
│       └─ mountpoint (TARGET)
└─ leading slash is your root filesystem

$ findmnt -n -o TARGET,OPTIONS /mnt/aclloop
/mnt/aclloop   rw,seclabel,relatime,acl,data=ordered
│                           └──┬─┘
│                              └─ explicit `acl` you requested on ext4

Reading rule:
  1. Identify TARGET (the directory users walk through).
  2. Scan OPTIONS left-to-right for `noacl` (bad for ACL work on xfs) or confirm `acl` on ext4 lab mounts.
  3. If unsure, cross-check with `mount | grep TARGET` — same kernel struct, two renderers.
```

> **Reading rule:** Treat `findmnt` like `ss -lntp` for sockets — it is the structured view. `mount` is the wall-of-text view. Learn both because exam stress makes you reach for whichever muscle fires first.

---

## 📚 ACL Support Reference Table

| Task | Command | Notes |
|---|---|---|
| Show mount tree | `findmnt` | Add `-t ext4,xfs` to filter noise |
| Print only options for `/data` | `findmnt -n -o OPTIONS /data` | Machine-friendly |
| Quick grep | `mount \| grep ' /data '` | Mind the spaces — false positives happen |
| ext4 superblock defaults | `tune2fs -l /dev/sdXN \| grep 'Default mount options'` | Predicts next boot unless fstab overrides |
| Create tiny ext4 loop | `truncate`, `mkfs.ext4`, `mount -o acl LOOP /mnt/point` | Safe teaching pattern |
| Confirm effective options after mount | `findmnt -n -o OPTIONS /mnt/point` | Always re-verify |

> **Rule one of ACL support:** If the mount options disagree with your policy, fix the mount unit / fstab / Ansible `mount` task — not the user's UID.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | You must never spend ten minutes on `setfacl` when the FS is mounted `noacl`. EX200 rewards fast diagnosis. |
| **RHCE candidate** | The `ansible.posix.acl` module assumes a capable backing FS. Playbooks should assert mount options in the same role. |
| **SRE / Platform** | Major incident retrospectives cite "wrong mount flags on restored volume" — this lab is the preflight. |
| **DevOps** | Golden images and cloud-init `fstab` lines need automated checks (`findmnt` in a systemd oneshot). |
| **AI / MLOps** | Shared read-mostly dataset mounts are often NFS or RO volumes — repeat the same inspection there. |

---

## 🔧 The 6 Tasks

> Six phases that build the **inspect → correlate → prove with loop ext4 → document** habit.

---

### Task 1 — Baseline: inventory local filesystems and their types

**Purpose:** See what is actually mounted on your practice VM before you touch loop devices.

```bash
sudo -i
findmnt -t xfs,ext4 -o TARGET,SOURCE,FSTYPE,OPTIONS
df -hT | egrep 'xfs|ext4'
```

**Human-Readable Breakdown:** Restrict `findmnt` to the two ACL-relevant local types you will see on most RHEL installs, then correlate with `df` for space awareness (not strictly required for ACLs, but mirrors real admin workflow).

**Reading it left to right:** `findmnt` walks `/proc/self/mountinfo`. `-t` filters filesystem types. The OPTIONS column is the ACL preflight field. `df -hT` adds the human-readable size column and filesystem type letter.

**The story:** Senior engineers start every storage ticket with `findmnt`. It is the fastest map of "what world am I in?"

**Expected output:**

```text
TARGET SOURCE    FSTYPE OPTIONS
/      /dev/...  xfs    rw,seclabel,relatime
/boot  /dev/...  xfs    rw,seclabel,relatime
...
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/...       xfs    40G  4.0G   36G  11% /
```

**Switches**

| Token | Meaning |
|---|---|
| `findmnt -t xfs,ext4` | Filter mountinfo rows to those FSTYPES |
| `-o TARGET,SOURCE,FSTYPE,OPTIONS` | Choose columns explicitly |
| `df -hT` | Human sizes + filesystem Type column |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Empty `findmnt` output | Your filters are too tight; run bare `findmnt` once |
| Permission errors | Use `sudo -i` for a root shell throughout the lab |

---

### Task 2 — Read root mount options like a grader

**Purpose:** Practice extracting only the OPTIONS field for `/` — the mount you cannot unmount during the exam.

```bash
findmnt -n -o FSTYPE,OPTIONS /
mount | grep ' on / type'
```

**Human-Readable Breakdown:** Compare structured (`findmnt`) vs classic (`mount`) representations of the same mount.

**Reading it left to right:** `-n` suppresses the header row so scripts can parse output. The `mount` line for `/` is always crowded; learn to recognize `noacl` visually.

**The story:** On xfs root, you usually **will not** see the literal token `acl` — absence of `noacl` is the happy path. Train your eyes for the negative signal.

**Expected output:**

```text
xfs         rw,seclabel,relatime
/dev/mapper/rhel-root on / type xfs (rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,sunit=128,swidth=128,noquota)
```

**Switches**

| Token | Meaning |
|---|---|
| `-n` | No header — script-friendly |
| `grep ' on / type'` | Narrows `mount` output to the root line |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Multiple `mount` lines | Tighten the grep to include ` on / type` |

---

### Task 3 — Correlate ext4 default options (if you have an ext4 mount)

**Purpose:** If `/boot` or another partition is ext4, show how superblock defaults relate to mount options.

```bash
BOOTSRC=$(findmnt -n -o SOURCE /boot 2>/dev/null || true)
if [ -n "$BOOTSRC" ] && findmnt -n -o FSTYPE /boot | grep -q ext4; then
  tune2fs -l "$BOOTSRC" | grep -i 'default mount options'
else
  echo "No ext4 /boot on this VM — skip or use Task 4 loop ext4."
fi
```

**Human-Readable Breakdown:** Only run `tune2fs` when the source device is ext2/3/4. The lab prints a gentle skip message on pure-xfs images.

**Reading it left to right:** `findmnt -n -o SOURCE /boot` resolves the block device backing `/boot`. `tune2fs -l` reads superblock metadata; the **Default mount options** line often includes `acl`.

**The story:** This is how you answer the interview question *"If fstab omits `acl`, will ext4 still mount with ACLs?"* — sometimes yes, because defaults were set at `mkfs` time.

**Expected output:**

```text
Default mount options:    user_xattr acl
```

or

```text
No ext4 /boot on this VM — skip or use Task 4 loop ext4.
```

**Switches**

| Token | Meaning |
|---|---|
| `tune2fs -l` | List ext superblock parameters |
| `grep -i` | Case-insensitive filter |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `tune2fs: Bad magic number` | Source is not ext — skip this task |
| `findmnt: /boot: not found` | Rare image layout — proceed to Task 4 |

---

### Task 4 — Build a loop ext4 with explicit `acl` and prove it in the mount table

**Purpose:** Guarantee an ext4 instance where you control the mount flags — no guessing about image defaults.

```bash
mkdir -p /root/acl-lab /mnt/aclloop
truncate -s 120M /root/acl-lab/loop.img
mkfs.ext4 -F /root/acl-lab/loop.img
LOOP=$(losetup -f --show /root/acl-lab/loop.img)
mount -o acl "$LOOP" /mnt/aclloop
findmnt -n -o TARGET,OPTIONS /mnt/aclloop
```

**Human-Readable Breakdown:** Sparse file → ext4 → loop device → mount with `-o acl` → verify OPTIONS contains `acl`.

**Reading it left to right:** `truncate` creates the backing store. `mkfs.ext4 -F` formats without interactive prompts. `losetup -f --show` allocates the next free loop device and prints it. `mount -o acl` requests ACL-capable mode explicitly.

**The story:** Loop labs are how you practice destructive mount experiments without risking `/`.

**Expected output:**

```text
Discarding device blocks: done
Creating filesystem with 122880 1k blocks and 30720 inodes
...
/dev/loop0   /mnt/aclloop   ext4   rw,seclabel,relatime,acl,data=ordered
```

**Switches**

| Token | Meaning |
|---|---|
| `truncate -s 120M` | Create sparse backing file |
| `mkfs.ext4 -F` | Force without tty questions |
| `losetup -f --show` | Attach and print loop device path |
| `mount -o acl` | Request ACL semantics on ext4 |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `mount: /mnt/aclloop: mount point does not exist` | `mkdir -p /mnt/aclloop` |
| `losetup: cannot find an unused loop device` | `modprobe loop` or free existing loops |

---

### Task 5 — Negative space: mount the same ext4 *without* `acl` and compare

**Purpose:** See how OPTIONS change when you omit the flag (behavior depends on superblock defaults — the comparison is the lesson).

```bash
umount /mnt/aclloop
mount "$LOOP" /mnt/aclloop
findmnt -n -o OPTIONS /mnt/aclloop
```

**Human-Readable Breakdown:** Unmount, remount without `-o acl`, print OPTIONS again. On many images the string may still show `acl` if defaults include it — note that outcome in your own words on paper.

**Reading it left to right:** Plain `mount DEV DIR` applies driver defaults. The difference (or lack of difference) teaches you to trust `findmnt`, not memory.

**The story:** RHCSA rewards candidates who verify instead of assume.

**Expected output:**

```text
rw,seclabel,relatime,data=ordered
```
*(or still includes `acl` if defaults demand it — your VM decides)*

**Switches**

| Token | Meaning |
|---|---|
| `umount` | Detach filesystem |
| bare `mount` | Apply default option synthesis |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `target is busy` | `cd /root` ; `lsof +f -- /mnt/aclloop` |

---

### Task 6 — Capstone checklist, documentation string, and cleanup

**Purpose:** Write a one-line "ACL capable: yes/no" verdict for `/` and your lab mount, then tear the loop stack down.

```bash
echo "ROOT verdict: FSTYPE=$(findmnt -n -o FSTYPE /); OPTIONS=$(findmnt -n -o OPTIONS /)"
echo "LOOP verdict: $(findmnt -n -o TARGET,FSTYPE,OPTIONS /mnt/aclloop 2>/dev/null || echo 'unmounted')"
umount /mnt/aclloop 2>/dev/null || true
losetup -d "$LOOP" 2>/dev/null || true
rm -f /root/acl-lab/loop.img
rmdir /mnt/aclloop 2>/dev/null || true
findmnt /mnt/aclloop || echo "OK: loop mount gone"
```

**Human-Readable Breakdown:** Emit machine-friendly verdict lines, then bottom-up teardown: umount → detach loop → delete sparse file → remove empty dirs.

**Reading it left to right:** `echo` interpolates `findmnt` command substitution. Error redirection on teardown steps prevents noise if a previous attempt partially cleaned.

**The story:** The capstone is not a trick — it is the **ticket comment** you would leave in Jira after a preflight.

**Expected output:**

```text
ROOT verdict: FSTYPE=xfs; OPTIONS=rw,seclabel,relatime
LOOP verdict: /mnt/aclloop ext4 rw,seclabel,relatime,data=ordered
OK: loop mount gone
```

**Cleanup**

```bash
umount /mnt/aclloop 2>/dev/null || true
losetup -D 2>/dev/null || true
rm -rf /root/acl-lab
rmdir /mnt/aclloop 2>/dev/null || true
exit
```

**Switches**

| Token | Meaning |
|---|---|
| `losetup -D` | Detach all loop devices (use carefully — lab VM only) |
| `rm -rf /root/acl-lab` | Remove backing directory |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Cannot delete `loop.img` | Ensure umount succeeded |
| `losetup -D` detaches unrelated loops | Prefer explicit `losetup -d $LOOP` in production |

---

## 🔍 ACL Support Decision Guide

```
Need POSIX ACLs on this path?
  │
  ├── Local xfs
  │     ├── OPTIONS contains `noacl`
  │     │     └── ❌ Remount without `noacl` or fix unit/fstab
  │     └── else
  │           └── ✅ Proceed to setfacl/getfacl labs
  │
  ├── Local ext4
  │     ├── OPTIONS contains `acl` OR defaults from tune2fs include `acl`
  │     │     └── ✅ Proceed
  │     └── else
  │           └── ⚠️ Add `acl` to mount options, remount, re-verify
  │
  ├── NFSv4
  │     └── ➜ Lab 54 (nfs4_getfacl semantics differ)
  │
  └── Unknown type
        └── Read `man fs` for that driver — do not guess
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Baseline `findmnt` + `df` for xfs/ext4 inventory
- [ ] 02 Extract FSTYPE and OPTIONS for `/` only
- [ ] 03 Optional `tune2fs` default mount options when `/boot` is ext4
- [ ] 04 Create loop ext4, mount with `-o acl`, verify OPTIONS
- [ ] 05 Remount without explicit `acl`, compare OPTIONS
- [ ] 06 Emit verdict echo lines, tear down loop stack, remove `/root/acl-lab`

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Looking for literal `acl` on xfs root | False panic | Absence of `noacl` is usually success |
| Using `mount` without grep | Wall of text | Prefer `findmnt -o OPTIONS` |
| Skipping `umount` before `rm` | `rm: cannot remove: Device or resource busy` | Always umount first |
| Running `tune2fs` on xfs | Bad magic number error | Restrict to ext devices |
| Assuming NFS == POSIX | Wrong tool mental model | Switch to nfs4 tools (Lab 54) |
| `losetup` missing | command not found | Install `util-linux` (always present on RHEL) |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize: `findmnt -n -o OPTIONS <path>` first, `setfacl` second. Ten seconds of mount inspection saves ten minutes of permission voodoo.

**RHCE candidate**
- Ansible roles should pair `ansible.posix.mount` (options) with `ansible.posix.acl` (entries). Interviewers love that ordering.

**SRE / Platform interview**
- Be ready to explain xfs `noacl` vs ext4 explicit `acl`, without hand-waving about "SELinux did it."

**DevOps**
- Encode today's checks in a CI smoke test after Packer builds complete.

**AI / MLOps**
- When you bind-mount dataset shards into containers, repeat the same inspection *inside* the container mount namespace.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 48 — Viewing ACLs (`getfacl`) | Next step after confirming support |
| Lab 49 — Modifying ACLs (`setfacl -m`) | Grants entries once FS is capable |
| Lab 51 — Default Directory ACLs | Inheritance rules on capable mounts |
| Lab 54 — NFSv4 ACLs | Different tool chain, same preflight instinct |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
