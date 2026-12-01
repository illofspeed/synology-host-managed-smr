# Host-managed SMR drives with a Synology NAS

Synology DSM cannot use host-managed SMR (zoned) drives at all: every DSM
kernel for Synology's own hardware is built without `CONFIG_BLK_DEV_ZONED`.
This repository documents how the author ran three such drives with a
Synology anyway. The drives sit in an expansion unit behind a SATA controller
that DSM does not use for its own disks. A watcher on the NAS hands that
**whole controller** to a Debian 13 / OpenMediaVault 8 guest in DSM's Virtual
Machine Manager (VMM). The guest builds **dm-zoned → md RAID5 → LUKS2 → XFS**
on the drives and serves the pool back to DSM over the network, as a Hyper
Backup rsync target and an NFS remote folder. It is an as-built report of one
system with the scripts, units, configs and monitoring it uses, the
measurements taken on it, and the failures found on the way.

> [!NOTE]
> **Status (as of 2026-11-15): this setup is no longer in service.** The guide stays as its
> as-built record. Upstream fixes that came out of it: the dm-zoned fixes are in mainline for Linux 7.4
> (pulled 2026-11-15), the libahci FBS fix is in 7.4-rc1 and on its way into the stable series back
> to 5.10, and the 88SM9705 port multiplier fix is in the same stable review rounds
> ([patches/upstream](patches/upstream/README.md)).
> Added 2026-11-22: hard-reset drills with a full volume cache, on the same drives in a lab
> ([08, section 7.1](docs/08-caching.md#71-reset-drills-with-a-full-cache-2026-11-22)).
> Added 2026-12-01: a member rebuild measured on the plain Linux box (about 9.5 days projected without a cache device,
> 40.7 hours with one and a larger md stripe cache), a known issue with an md RAID1 under a dm-zoned cache device, and three reset drills with a
> small cache ([10, section 7](docs/10-plain-linux-host.md#7-update-2026-12-01-member-rebuild-a-raid1-limit-and-a-drill-with-a-small-cache)).

> [!IMPORTANT]
> **Tested hardware: exactly one Synology setup.** (The same drives later ran in a plain Linux box;
> that is recorded separately in [10](docs/10-plain-linux-host.md) and is not covered by pages 01–07.)
>
> - **NAS:** Synology **DS3622xs+** (Intel Xeon D-1531, DSM 7.4, Linux 4.4.302)
> - **Expansion unit:** Synology **DX1222**, holding only the zoned drives
> - **Drives:** 3 × **WD Ultrastar DC HC680** 27 TB host-managed SMR
>   (`WSH722870AL…`, 24.6 TiB, 256 MiB zones)
>
> Every other Synology model, expansion unit, controller, drive and DSM version
> is **untested**.
>
> **Hard requirement: the zoned drives must be on a controller that DSM does
> not use for any of its own disks, and that controller must be alone in its
> own IOMMU group.** Passthrough works per controller: whatever sits behind it
> leaves DSM at the moment it is unbound. On the DS3622xs+ this is the Marvell
> 88SE9235 behind the expansion connector the DX1222 is plugged into. DSM's 12
> internal bays run on a different controller (Marvell 88SE1475, Synology's
> `mv14xx` driver), which is never touched. You also need an x86 Synology with
> VMM and working VT-d/IOMMU (`/sys/kernel/iommu_groups` must not be empty).
>
> **Counter-example: a DS1821+ in this layout will not work.** There the zoned
> drives would share the controller DSM boots and runs from, and passing it to
> a guest would take DSM's own disks with it. The same applies to any model or
> layout where the zoned drives would sit on one of DSM's controllers. Check
> your NAS with the read-only steps in
> [01, section 5](docs/01-requirements-and-risks.md#5-check-your-nas-before-you-build-anything-read-only)
> before you buy drives.

## Architecture

```text
Synology DS3622xs+  (DSM 7.4, Linux 4.4.302)
│
├── Marvell 88SE1475 (mv14xx) ── 12 internal bays ── DSM's own volumes     NEVER TOUCHED
│
├── Marvell 88SE9235 (own IOMMU group) ── DX1222 (88SM9705 port multipliers) ── 3 × HC680
│        │
│        │  watcher: synology-zoned-attach.sh, started by an rc.d boot hook, polls every 15 s
│        │   - model census: exactly 3 zoned drives and no DSM drive behind the controller
│        │   - refuses DSM's controller address; binds by PCI address, never by ID
│        │   - unbind from ahci -> bind to vfio-pci -> virsh attach-device --live
│        │   - repeats after every guest start (VMM regenerates the domain on power-on)
│        ▼
└── VMM guest: Debian 13 / OpenMediaVault 8, Q35, 4 vCPU, kernel 7.2.10-zonenas rev 2 (since 2026-10-13)
         │
         │  HC680      HC680      HC680      host-managed; appear 1-3 min after the attach
         │    │          │          │
         │   dz1        dz2        dz3       dm-zoned per drive (dmzadm --format),
         │    │          │          │        ~250 GiB conventional-zone buffer each
         │    └──────────┼──────────┘
         │             md127                 md RAID5, 3 members, 512K chunk, 49.1 TiB
         │               │
         │          hc680crypt               LUKS2 aes-xts-plain64, 512-bit key, 4096-byte
         │               │                   sectors, argon2id; keyfile unlock at boot
         │           /srv/hc680              XFS -d su=512k,sw=2
         │               │
         │   late boot chain: zonedpool-dmzassemble -> zonedpool-mdassemble
         │                    -> zonedpool-cryptopen -> srv-hc680.mount (nofail)
         │
         ├── rsync daemon :873 ── module hc680-backup ◄── DSM Hyper Backup task
         ├── rsync daemon :873 ── module hc680-media  ◄── rsync push from the DSM shell
         ├── NFS v4 /media (bind of /srv/hc680/media) ◄── DSM File Station remote folder
         │                                                 └── media server (Plex) reads it
         └── SMB [media]                              ◄── other clients

DSM never sees the drives. It reaches the pool only over the network.
```

## Measured results

All numbers are from the one tested system, on the finished encrypted pool
unless noted. Details and caveats are in
[05](docs/05-operations-monitoring-performance.md).

**The guest kernel matters most.** Same stack, same guest, same two 60-second
tests: one `O_DIRECT` writer with 1 MiB blocks, and four buffered writers
including the final sync.

| Guest kernel | 1 writer, O_DIRECT 1 MiB | 4 writers, buffered |
|---|---:|---:|
| Debian 13 `6.12.107` | 24.6 MiB/s | not measured |
| Debian backports `7.1.8` | 24.7 MiB/s | 34.4 MiB/s |
| Ubuntu mainline `7.2.6-070206-generic` | **165.4 MiB/s** | **261.4 MiB/s** |
| Zabbly `7.2.7` | 58–69 MiB/s (3 runs) | 210.7 MiB/s |

md RAID5 hands dm-zoned 4 KiB writes on every one of these kernels. **Why 7.2
is faster is unknown.** `block/blk-zoned.c` barely changed between 7.1.8 and 7.2.6
(only setting up and tearing down the zone write plug workqueue),
so zone write plugging is an unlikely explanation. These are historical measurements. Since 2026-10-13 the
reference guest runs a self-built kernel.org 7.2.10 (`7.2.10-zonenas` rev 2),
with the dm-zoned fixes in-tree. That build has not been compared using this exact kernel table.

**Behaviour under sustained load** (kernel 7.2.6, stress test on 2026-09-26: a
Hyper Backup seed, a ~3 TB rsync push and an md parity repair at the same time):

| Phase | Writes into the pool | dm-zoned buffer | Drives |
|---|---|---|---|
| Buffer filling | 116–143 MB/s (the NAS side was the limit) | fills at ~13–17 zones/min per drive | 81–97 % busy once reclaim started copying, ~3 min in |
| Buffer full, from ~45 min in | **38–69 MB/s** | 998/998 on one drive, 986–992 on the others | 86–99 % busy; reclaim reading 28–44 MB/s per drive |

The saturated state held for more than an hour with no hang and no errors. The
md repair backed off to its 10 MB/s floor with 0 mismatches. The buffer drains
only while the pool is idle, and on 7.2.6 the idle drain may need a kick
([05, 1.2.1](docs/05-operations-monitoring-performance.md#121-the-idle-drain-can-stall-kernel-726-install-the-reclaim-kick)).

**Result of the first real load (2026-09-26 to 09-28):** 3.19 TB of media (667
files) copied in over about 20 hours at 45–55 MB/s, byte- and file-exact
against the source, while a Hyper Backup seed and the mandatory md repair ran
at the same time. The repair finished after 40.5 hours with **0
mismatches**. No kernel errors on the pool, no stuck reclaim worker, SMART clean
on all three drives.

**Independent reproduction (2026-09-28):** another agent rebuilt the guest side from
nothing, following only these docs, on three emulated host-managed drives (file-backed
ZBC with conventional and sequential zones, 32 GiB each). The whole chain came up
unattended after reboots, the repair ended at 0 mismatches, the buffer filled and
drained after a reclaim kick, and NFS and rsync worked from another host. Its findings
(a missing OMV install step, a duplicate fstab entry, two recovery commands that did
nothing, a watcher fallback that could skip the census, metric names failing
`promtool` lint) are fixed in this version. The emulation does not cover the NAS side,
real SATA drives or their timing.

**Drive replacement and caching (2026-09-28/29).** One healthy member was pulled hot while
reads ran, put back into another bay, re-formatted and rebuilt
([05, 3.7](docs/05-operations-monitoring-performance.md#37-replacing-a-drive-tested-2026-09-28)).
- Degraded reads stayed byte-identical.
- The hot-plug froze every drive on that port multiplier for 12 s (pull) and 25 s (insert),
  with 0 errors on the others.
- **The rebuild is the weak spot:** every rebuilt chunk goes through the new member's own
  buffer and reclaim, so it ran at 26-30 MB/s, **about 10 days**.
- A cache device for that member (a NAS virtual disk behind DSM's NVMe cache) brought it to
  73-178 MB/s, **2-3 days**.
- A dm-cache volume cache between the RAID and LUKS made random I/O 20-40 times faster
  (4 KiB random read 303 → 9,804-12,859 IOPS) and stays warm across reboots.

Both caches make the pool depend on the cache device. Everything is in
[08 — Caching](docs/08-caching.md).

**Recommended setup (October 2026).** Do not keep dm-zoned cache devices on the members permanently:
a member's cache device holds its mapping metadata, so it stays a dependency of the pool for as long as it
is attached, and the cached layout needs the patched dm-zoned module
([09, 4.1](docs/09-cache-devices-fixes-results.md#41-dm-zoned-idle-reclaim-loops-random--random-on-a-cache-device-target-patchesdm-zoned-reclaimpatch)).
Run the members plain and give a member a cache device only while it is being rebuilt: format the replacement
drive with one ([08, 3.3](docs/08-caching.md#33-how-to-set-it-up)) and detach it once the rebuild is done
([09, 2](docs/09-cache-devices-fixes-results.md#2-attaching-and-detaching-a-cache-device-without-a-rebuild)).
In September that cut a rebuild from ~10 days to 2–3, with DSM's SSD-cache sequential threshold at 0; a rebuild
at the default threshold is untested. On the plain Linux box a rebuild with a 240 GiB local NVMe cache device
took 40.7 hours (about 186 MB/s while rebuilding) against a projected 9.5 days without one (32.8 MB/s measured over
the first 56 %); a larger md stripe cache was a second change in that run, so not all of the gain is the cache device's
([10, section 7.1](docs/10-plain-linux-host.md#71-member-rebuild-plain-and-with-a-cache-device)). On the kernels tested there
(7.2.10, 7.3.6, 7.4-rc5) a mirrored cache device has to be an LVM RAID1 (or another device whose `chunk_sectors` is 0),
not an md RAID1 ([10, section 7.2](docs/10-plain-linux-host.md#72-known-issue-an-md-raid1-cannot-be-the-regular-device-of-a-dm-zoned-cache-device-kernels-7210-736-74-rc5)). A member being rebuilt adds no redundancy until it is in sync, so losing its
cache device during the rebuild only means starting that rebuild again; the detach afterwards keeps md degraded for
a few minutes.
A dm-cache volume cache on top of the plain RAID is fine to keep. In write-back mode it holds data that has
not reached the drives yet, so put it on a device that is itself redundant. **After an unclean stop it comes
back with every cached block marked dirty, even in writethrough mode, and copies them all back to the RAID;
on dm-zoned members that ran at about 0.6 MiB/s in November 2026, which means 4 to 7 days for a full
240 GiB cache (it was stopped and recovered another way)**
([08, section 7](docs/08-caching.md#7-after-an-unclean-stop-the-whole-cache-is-copied-back)). Comparing the cache with
the RAID at boot instead brought a full cache back in 12 minutes (writethrough) and 22 minutes (write-back) in two
guest-reset drills, one run each; the automation for that step is not published here, and stock dm-cache or
the scripts in this guide will not give those times ([08, section 7.1](docs/08-caching.md#71-reset-drills-with-a-full-cache-2026-11-22)). The all-members-cached runs
below were an experiment.

**Cache devices without a rebuild, and an all-members-cached experiment (October 2026).**
- New tools attach or detach a member's dm-zoned cache device in **~3 minutes**, without reformatting
  and without a rebuild; md takes the member back with a **5-second** bitmap resync. Eight conversions
  on the real 27 TB members.
- 1.5 TiB of fresh writes: plain members **201 MB/s for ~500 GiB, then 45 MB/s (~7 h)**; every member
  cached, NAS SSD-cache threshold at DSM's default: **155 MB/s, then 75–117 MB/s (5.1 h)**, drives writing
  each byte about once instead of almost three times.
- Three patch files fix dm-zoned reclaim, `dmzadm --check` and libahci FBS problems;
  a separate drill showed how `dmzadm --repair` can destroy a damaged member.
  [Submission history](patches/upstream/README.md#status): the libahci fix is in 7.4-rc1; the two
  dm-zoned bugfixes (v7) were pulled into mainline for 7.4 on 2026-11-15, after v4 had been applied and
  reverted on 2026-10-13.
  An additional dm-zoned fix, originally patch 4 of v5, stops an idle busy loop.
  **Replace and activate any module lacking that idle-loop fix, including copies
  of `patches/dm-zoned-reclaim.patch` obtained before commit e22a5a9 (2026-10-15, 18:37 UTC).** A rebuild alone does not replace a loaded module
  ([09, 4.2a](docs/09-cache-devices-fixes-results.md#42a-dm-zoned-idle-busy-loop-when-no-zone-needs-reclaim-same-patch-since-2026-10-13)).
- Everything is in [09 — Cache devices without a rebuild, fixes, results](docs/09-cache-devices-fixes-results.md).

| Other measurements | Result |
|---|---|
| Hyper Backup alone, kernel 7.2.6 | ~68 MB/s into the pool, drives ~22 % busy |
| Buffer drain while idle (measured before LUKS was added) | ~7 zones/min per drive, ~2 h from full to empty |
| Buffer drain after a reclaim kick, with LUKS | ~8 zones/min per drive, ~1.5 h |
| md repair or resync on an idle pool | 173–205 MB/s; a full pass takes ~33–40 h |
| LUKS2 aes-xts 512-bit, `cryptsetup benchmark`, one thread | ~950 MiB/s encrypt, ~1020 MiB/s decrypt |
| Pool mounted after a reboot inside the guest | ~90–100 s into boot (with cache layers: shutdown ~5 min, mount ~2.5 min after kernel start) |
| Member rebuild (24.6 TiB), Synology | ~26–30 MB/s, ~10 days; with a cache device 73–178 MB/s, 2–3 days |
| Member rebuild (24.6 TiB), plain Linux box | 32.8 MB/s over the first 56 % (stopped; ~9.5 days projected); with a 240 GiB NVMe cache device and a larger md stripe cache 40.7 h, ~186 MB/s while rebuilding ([10, section 7.1](docs/10-plain-linux-host.md#71-member-rebuild-plain-and-with-a-cache-device)) |
| After a VMM power cycle of the guest | add ~2.5 min for re-attach and drive enumeration |
| DSM itself on the drives: DSM 7.4 (SA6400, RR loader, "Kernel: custom") in a VM with **2 vCPU**, inside a Proxmox VE guest that owns the controller | Tested, and it works: a normal DSM RAID5 pool on the three drives. md resync 177–197 MB/s per disk with 2 vCPU, 111–117 MB/s with 4. The author decided to stay with OpenMediaVault. Recipe and caveats in [06, section 4](docs/06-alternatives-and-lessons.md#4-dsm-on-the-drives-through-a-nested-dsm-vm-tested-works) |

## Known risks, in brief

1. **Not supported by Synology.** VMM has no PCI passthrough; the controller is
   attached with `virsh` as root, outside VMM. Any DSM update may change what
   this depends on.
2. **Two historical D-state incidents remain undiagnosed.** Both occurred on 7.2.6
   after reassembly following a NAS power event. Incident 1 partly fits the later
   reproduced idle CPU loop; incident 2 lacks the buffer/activity evidence needed
   to establish that link. Neither has captured stacks. The corrected dm-zoned
   patch fixes that loop and the stalled idle poll, but is not a proven fix for
   either incident. Keep monitoring and evidence capture
   ([05, 2](docs/05-operations-monitoring-performance.md#2-monitoring)).
   Prefer the corrected module to the old reclaim-kick timer: a kick on stock
   dm-zoned can start the CPU loop when reclaim runs out of work.
3. **It goes against published advice.** Western Digital's zoned storage
   documentation does not recommend dm-zoned, and nobody else was found
   running md RAID on top of it ([07](docs/07-prior-art.md)).
4. **Throughput is uneven.** It drops to roughly 40–70 MB/s once the dm-zoned
   buffer is full, and it depends heavily on the guest kernel.
5. **The reference kernel is maintained manually**, with no automatic security
   updates. The earlier fast-kernel measurements used Ubuntu mainline 7.2.6. The
   current kernel.org 7.2.10 build includes later stable fixes. Kernels 7.2.0–7.2.6 have a SLUB freelist race that 7.2.7
   fixes (rated low risk: the only known trigger is a deliberate exploit).
6. **Ways to lose data:** detaching the wrong controller; an unclean NAS stop
   during writes; two failed members (RAID5 survives one); skipping the full `repair`
   after `mdadm --create --assume-clean` (an earlier build had 752 parity
   mismatches); losing the LUKS keyfile and every passphrase. RAID5 is not a
   backup.
7. **DSM loses the expansion unit.** With the controller passed through, DSM
   no longer sees the DX1222, so its fan-speed setting no longer applies to it
   and nothing reports the unit's own fans or sensors. Only the drives' SMART
   temperatures remain, and the monitoring alerts on those
   ([01, 7.5](docs/01-requirements-and-risks.md#75-dsm-loses-the-expansion-unit-fans-included)).
8. **A member rebuild takes about 10 days** without a cache device, with no redundancy
   meanwhile. The original September array had no write-intent bitmap (mdadm skips it with `--run`; the later
   cache-conversion tests used an internal bitmap), and
   `mdadm-last-resort` can start it without a slow member at boot. Either turns a short
   hiccup into a full rebuild; both are covered in
   [03, Step 5](docs/03-guest-storage-stack.md#step-5---create-the-raid5)
   ([01, 7.6](docs/01-requirements-and-risks.md#76-a-member-rebuild-takes-about-10-days)).
9. **Optional cache layers tie the pool to the cache device.** With cache devices on the
    NAS's own volume, losing that volume loses the pool too
    ([01, 7.8](docs/01-requirements-and-risks.md#78-cache-devices-make-the-pool-depend-on-them)).
    The recommended setup keeps only a volume cache permanently and gives a member a cache device
    only while it is being rebuilt (see [Measured results](#measured-results)).
10. **The published scripts are adapted, not the exact as-built files.** The
   NAS watcher, its boot hook and the metrics script were made configurable
   and gained extra checks. The watcher and hook were exercised against a
   simulated sysfs tree, not on a Synology, and the published metrics script
   was not run on the reference system. Each file lists its differences from
   the as-built version.

The full list, with what to do about each, is in
[01, section 7](docs/01-requirements-and-risks.md#7-risks).

## Start here

Read in this order:

1. [01 — Requirements and risks](docs/01-requirements-and-risks.md): what was
   tested, why DSM cannot use the drives, the hard requirements, a read-only
   go/no-go check for your NAS, and the risks.
2. [02 — Synology controller passthrough](docs/02-synology-controller-passthrough.md):
   finding the controller, creating the VMM guest, installing the watcher and
   its boot hook, verifying the attach, moving the controller between guests.
3. [03 — Guest storage stack](docs/03-guest-storage-stack.md): kernel choice,
   dm-zoned, md RAID5, LUKS2, XFS, and the late boot chain (with the reboot
   test that must pass before you store data).
4. [04 — OpenMediaVault and Synology integration](docs/04-openmediavault-and-synology-integration.md):
   the OMV mount entry, shares, NFS, SMB, rsync modules, the Hyper Backup task,
   the NFS remote folder in DSM, and bulk copies from DSM.
5. [05 — Operations, monitoring, performance](docs/05-operations-monitoring-performance.md):
   what normal looks like, metrics and alerts, maintenance, drive replacement
   (tested once, 2026-09-28) and a recovery playbook.
6. [06 — Alternatives and lessons](docs/06-alternatives-and-lessons.md): zoned
   btrfs + mergerfs + SnapRAID (abandoned after silent data loss), DSM on the
   drives through a nested DSM VM on a Proxmox VE guest with 2 vCPU (tested, it
   works, but the author stayed with OpenMediaVault), layers that fail directly on
   host-managed drives, and the kernel comparison.
7. [07 — Prior art](docs/07-prior-art.md): what already exists, the published
   advice against this design, and what this repository adds.
8. [08 — Caching](docs/08-caching.md) (optional): why a rebuild takes 10 days, a cache
   device per dm-zoned member, a dm-cache volume cache between the RAID and LUKS, and how to
   make DSM's SSD cache take their I/O.
9. [09 — Cache devices without a rebuild, fixes, results](docs/09-cache-devices-fixes-results.md)
   (optional): attach/detach tools, plain vs cached benchmarks, three patches, the
   `dmzadm --repair` trap, `mdadm --replace`, crash test.
10. [10 — The same stack on a plain Linux box](docs/10-plain-linux-host.md) (separate hardware):
    the three drives in a Minisforum N5 Air without any Synology, what that box needed, what was
    measured there (including a member rebuild), and its problems and known issues.

## Repository layout

```text
.
├── README.md
├── LICENSE                                GNU GPL v3
├── docs/                                  01-10, see "Start here"
├── scripts/
│   ├── nas/                               runs on DSM, as root
│   │   ├── synology-zoned-attach.sh       watcher: model census, vfio-pci bind, live attach;
│   │   │                                  modes census | status | once | watch
│   │   ├── attach.conf.example            its config (read once, at start: restart after edits)
│   │   ├── S99zoned-attach.sh             /usr/local/etc/rc.d boot hook: start|stop|restart|status
│   │   └── flashcache-seq-skip.sh         optional: set DSM's SSD-cache sequential threshold (08, 09)
│   └── guest/                             runs in the Linux guest, as root
│       ├── zonedpool-dmzassemble          creates the dm-zoned mappers from by-id at boot
│       │                                  (optionally with a cache device per member, 08)
│       ├── zonedpool-volcache             optional dm-cache volume cache between md and LUKS (08)
│       ├── zonedpool-reclaim-kick         keeps dm-zoned's idle buffer drain going (7.2.6)
│       ├── zonedpool-encache-member       attach a cache device to a live member, no rebuild (09)
│       ├── zonedpool-uncache-member       detach it again (09)
│       └── zoned-pool-metrics             node_exporter textfile metrics + hang evidence capture
├── tools/                                 offline dm-zoned metadata tools (09)
│   ├── dmz-encache.py                     single-device → cache-device layout, data stays in place
│   ├── dmz-uncache.py                     cache-device → single-device layout
│   ├── dmz-metaset.py                     inspect / copy dm-zoned metadata sets (instead of dmzadm --repair)
│   └── dmz-cache-layout-SPEC.md           on-disk layout and the source references behind the tools
├── repro/                                 reproducers on a RAM-backed scsi_debug zoned disk (09, 4.5)
├── patches/                               kernel 7.2 / dm-zoned-tools 2.2.2 out-of-tree copies (09, section 4)
│   ├── dm-zoned-reclaim.patch             no random→random loop, reclaim worker keeps polling, no idle busy loop (since 2026-10-15, e22a5a9)
│   ├── dmzadm-check-conv-zones.patch      no segfault checking two-device sets
│   ├── libahci-fbs-reenable.patch         FBS back on after port-multiplier error handling (in Linux 7.4-rc1 as 23eab9e8; verify inclusion in the running kernel; this copy keeps one extra info print)
│   └── upstream/                          submissions through v7 (v6 unsent), status table, prepare and reply scripts
├── systemd/                               the late boot chain in the guest, plus the kick timer
│   ├── zonedpool-dmzassemble.service
│   ├── zonedpool-mdassemble.service
│   ├── zonedpool-cryptopen.service
│   ├── zonedpool-cryptopen.service.d/volcache.conf   with the volume cache: LUKS only on it (08)
│   ├── zonedpool-volcache.service         optional volume cache (08)
│   └── zonedpool-reclaim-kick.{service,timer}
├── examples/                              guest config files, with placeholders
│   ├── dmzoned.conf.example               /etc/zonedpool/dmzoned.conf
│   ├── mdadm.conf.example                 /etc/mdadm/mdadm.conf
│   ├── crypttab.example                   /etc/crypttab (the entry must be noauto)
│   └── fstab.example                      /etc/fstab, as OMV generates it
└── monitoring/
    └── prometheus-rules.yml               ten Hc680* alert rules for Prometheus
```

Placeholders such as `<GUEST_IP>`, `<GUEST_DOMAIN_UUID>`, `<SERIAL>` and
`<XFS_UUID>` stand for values from your own system. PCI addresses shown in the
docs are the author's and are specific to one machine: never copy them.

## Search terms

The exact names and messages this guide is about, for people searching for them: WD Ultrastar DC HC680 27 TB
(`WSH722870ALE604`), host-managed SMR, HM-SMR, zoned block device, `CONFIG_BLK_DEV_ZONED`,
Synology DS3622xs+, DX1222 expansion unit, DSM 7.4, Virtual Machine Manager (VMM), `virsh attach-device`,
`vfio-pci`, Marvell 88SE9235 and 88SE1475 (`mv14xx`), 88SM9705 port multiplier, `Direct-Access-ZBC`
(`/dev/sg` only, no `/dev/sd`), dm-zoned, `dmzadm --format` / `--check` / `--repair`, dm-zoned cache device,
md RAID5 on zoned drives, LUKS2, XFS, OpenMediaVault 8, kernel 7.2.10-zonenas rev 2 since 2026-10-13 (earlier benchmarks on `7.2.6-070206-generic`), Hyper Backup
rsync target, `skip_seq_thresh_kb` (DSM SSD-cache sequential skip), `FBS is disabled`,
`softreset failed (device not ready)`, zoned btrfs ENOSPC data loss, zonefs, tcmu-runner and `scsi_debug zbc=managed`
emulation.

## License

This repository is licensed under the GNU General Public License v3.0. See
[LICENSE](LICENSE).

**No warranty.** As the license states, the scripts and instructions are
provided "as is", without warranty of any kind. Several steps destroy data, and
passing a controller away from DSM can take a NAS's own volumes offline if you
get it wrong. You run all of it at your own risk, on your own hardware, with
your own backups.

**Not affiliated.** This project is not affiliated with, endorsed by or
supported by Synology Inc. or Western Digital Corporation. Synology, DSM,
Virtual Machine Manager and Hyper Backup are trademarks of Synology Inc.;
Western Digital and Ultrastar are trademarks of Western Digital Corporation or
its affiliates. Other names are trademarks of their respective owners.
