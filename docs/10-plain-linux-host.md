# 10 — The same stack on a plain Linux box

October and November 2026. On 2026-10-23 the three HC680 moved from the DX1222 into a small
x86 NAS box that runs Linux directly: a Minisforum N5 Air. No Synology is involved there. This
page records what that box needed, what was simpler, and what was measured on it. It is one box
and one set of drives, like the rest of this guide.

The stack is the one from [03](03-guest-storage-stack.md) and [08](08-caching.md): dm-zoned per
drive → md RAID5 → dm-cache volume cache → LUKS2 → XFS. Skip page 02 and the DSM-specific parts
of page 04; page 04's mount management and its NFS, SMB and rsync-server instructions still apply
if you use OpenMediaVault. Pages 03, 05 and 08 describe the same storage layers. The author's
automation for assembling the pool and recovering the cache is not included here.

## Contents

1. [The box and how the drives are attached](#1-the-box-and-how-the-drives-are-attached)
2. [What was simpler than on the Synology](#2-what-was-simpler-than-on-the-synology)
3. [Kernel: what this box needs](#3-kernel-what-this-box-needs)
4. [Measured on this box](#4-measured-on-this-box)
5. [Problems](#5-problems)
6. [Not measured](#6-not-measured)
7. [Update 2026-12-01: member rebuild, a RAID1 limit, and a drill with a small cache](#7-update-2026-12-01-member-rebuild-a-raid1-limit-and-a-drill-with-a-small-cache)

## 1. The box and how the drives are attached

| Part | What it is here |
|---|---|
| Box | Minisforum N5 Air, Ryzen 7 255, BIOS 1.03, five 3.5" bays |
| SATA | One JMicron JMB585 (PCIe Gen3 x2) for all five bays. **No port multiplier**: each drive has its own 6 Gb/s link |
| Memory | 64 GB DDR5 (2 × 32 GB, non-ECC) since 2026-11-05; 32 GB during the first storage tests |
| System disk | A 64 GB NVMe in this unit |
| Cache SSDs | 2 × Micron 7450 PRO 960 GB NVMe; a 258 GiB partition of each forms the RAID1 under the volume cache |
| Zoned drives | 3 × WD Ultrastar DC HC680 27 TB, host-managed. The first 1,006 zones (251.5 GiB) of each are conventional |

Two ways of running it were used, in this order:

- **Directly on the host** (2026-10-23 to 2026-10-26). The drives were hot-inserted into the
  running box, the pool was assembled from the existing members, and it came back by itself
  after a reboot (72 s from the reboot command to the pool mounted).
- **In a VM** (since 2026-10-26), with Proxmox VE 9.2 on the box. The whole JMB585 is passed to a
  Debian 13 guest with vfio-pci; the host never sees the drives. The JMB585 sits alone in its
  IOMMU group. The two cache partitions are passed to the guest by stable device paths as raw
  disks without host caching, and the guest assembles their RAID1. **The host must be kept from
  touching them:** exclude the partitions from the host's LVM scanning and the mirror's UUID from
  the host's md auto-assembly, in the host's initramfs too, and check both after a host reboot. This is the layout the reset drills in
  [08, section 7.1](08-caching.md#71-reset-drills-with-a-full-cache-2026-11-22) ran on.

The VM is not needed for the stack. It was chosen so that the storage guest can be reset, rebuilt
and tested without touching the host.

**A trap with the passthrough:** the JMB585's PCI address changed twice when a card was added to
or removed from the PCIe slot, and once the old address belonged to the host's system SSD
afterwards. A VM that starts automatically would then be handed the wrong device. Before such
work, disable the storage VM's autostart. After the boot, find the controller by its device ID
(`197b:0585`), check its IOMMU group and that vfio-pci has it, correct the address in the VM
definition, and only then start the guest and restore autostart.

## 2. What was simpler than on the Synology

- **No port multiplier.** Behind the DX1222 all drives of one multiplier shared about 300 MB/s of
  writes ([09, section 5.3](09-cache-devices-fixes-results.md#53-one-dx1222-port-multiplier-carries-300-mbs-of-writes)).
  Here three drives read at 208–221 MiB/s each at the same time. Parallel writes to all bays were
  not measured separately.
- **No controller hand-over at every boot.** There is no DSM that owns the controller first, so
  the boot hook, the libvirt attach and the 1–3 minute wait of [02](02-synology-controller-passthrough.md)
  are gone.
- **The cache devices do not depend on another system.** On the Synology they were virtual disks
  on the NAS volume. Here the volume cache is a mirror of two local NVMe SSDs.
- **The fan can follow the drives.** DSM set the DX1222's fan level once at boot. Here a custom
  service sets the drive fan from the drives' and the SSDs' temperatures, through a modified
  driver for the board's embedded controller; neither is supplied by this guide. It runs the fan
  at full speed and raises an alert when the readings stop arriving. In the VM layout the drive
  temperatures have to reach the host from the guest.
- **A stock distribution, updated normally,** apart from the kernel (next section).

What did not get simpler: moving the drives does not remove dm-zoned's buffering in the
conventional zones or its reclaim work. A rebuild's duration also depends on the controller, the
cache path and competing I/O. A member rebuild was measured on this box in November 2026
([section 7.1](#71-member-rebuild-plain-and-with-a-cache-device)): about 9.5 days projected without a cache
device, 40.7 hours with one (with a larger md stripe cache as a second change).

## 3. Kernel: what this box needs

- **The host kernel must contain `x86/PCI: Disable enhanced atomics on AMD NBIO 7.7 and 7.11`.**
  On this platform the BIOS enables PCIe "enhanced atomics", which corrupts 64-bit DMA for devices
  without that feature; the JMB585 and NVMe are affected. The fix is in stable 6.12.112, 6.18.55
  and 7.2.9. Those versions carry the DMA fix; they were not tested with this stack. The host here
  runs 7.2.10. Check the boot log for `enhanced atomics disabled` before putting data on such a
  box. Proxmox's own 7.0 kernel did not have the fix and was never used with the drives here.
- **The dm-zoned changes from this guide** ([patches/upstream](../patches/upstream/README.md#status))
  belong in whichever kernel owns the drives: the guest in the VM layout. Host and guest both run
  a self-built 7.2.10 with them. The two dm-zoned bug fixes are merged for 7.4. The idle-polling
  change is separate and intended for 7.5, so 7.4 alone is not the tested kernel; an unpatched
  7.4 was not tested on this box.
- The tested build also has the libahci FBS fix, but that fix and the 88SM9705 fix are for port
  multipliers and are not needed for these directly attached bays.
- The JMB585 runs with 32-bit DMA on this kernel (the driver's own quirk), and SATA link power
  management could not be enabled on it.

## 4. Measured on this box

All on the three HC680. MB/s = 10^6 bytes per second, GiB = 2^30 bytes.

| What | Result | When |
|---|---|---|
| Raw read, first 96 GiB of each drive, three in parallel | 208–221 MiB/s each, hashes identical in two passes | 2026-10-23 |
| Full md RAID5 check (24.6 TiB per member) | about 40.5 h including two pauses for temperature, 0 mismatches | ended 2026-11-04 |
| Resync of the 258 GiB cache mirror | about 22 min at 200 MB/s | 2026-10-27 |
| Full stack, 4 × 20 GiB sequential write | 153 MB/s; the drives wrote 3.68 × the data and kept writing for about 30 min afterwards | 2026-11-07 |
| Full stack, 64 KiB random writes for 10 min | 23 MB/s (about 350 IOPS) | 2026-11-07 |
| Full stack, 4 × 20 GiB sequential read | 421 MB/s | 2026-11-07 |
| One drive, dm-zoned + XFS, 200 GiB sequential write | 153 MB/s; the drive wrote 2.04 × the data and reclaimed for about 103 min afterwards | 2026-11-14/15 |
| One drive, dm-zoned + XFS, 200 GiB read | 189 MB/s | 2026-11-14/15 |
| 302 GiB of test files onto the full stack | 52 min | 2026-11-15 |
| Reading those 302 GiB back with sha256, cache warm | 504 s, about 640 MB/s (not a separate benchmark) | 2026-11-22 |
| Hard reset, cache in writethrough: reset to pool mounted | 11 min 37 s | 2026-11-22 |
| Hard reset, cache in write-back: reset to pool mounted | 22 min 18 s | 2026-11-22 |

"Full stack" is dm-zoned → RAID5 → 240 GiB writethrough volume cache → LUKS2 → XFS. The rows of
2026-11-07 are from the pool that held real data then; the rows from 2026-11-15 on are from a
freshly rebuilt test pool on the same drives.

**The two reset times include an automatic compare-and-copy step at boot that is not published
here** ([08, section 7.1](08-caching.md#71-reset-drills-with-a-full-cache-2026-11-22)). They are
not what the scripts in this guide or stock dm-cache will give you: without that step a reset with
a full cache means a copy-back of days.

The 3.68 counts the writes of all three drives for that sequential run. RAID5 parity accounts for
1.5 of it, and dm-zoned writes data to the conventional zones first and copies it to sequential
zones later; the rest was not measured separately. The workload matters a great deal: one
incremental-backup run wrote 3.2 GiB into the stack and caused 191.8 GiB of drive writes, about
60 times.

## 5. Problems

- **Cooling is marginal with five drives.** The BIOS's own fan control ran the drive fan at about
  1,950 RPM. In an early soak the three HC680 reached 58 °C even at about 2,500 RPM. With the fan
  following the drives they read
  52–55 °C on 2026-11-17. On 2026-11-22, with five drives installed and the fan at full speed
  (about 3,570 RPM), the drives read 55–57 °C idle and the cache SSDs 64–65 °C. After work on the
  box's cooling the same day they read 48–50 °C, and 51–53 °C at the end of the write-back reset
  drill. During the later rebuilds and drills ([section 7](#7-update-2026-12-01-member-rebuild-a-raid1-limit-and-a-drill-with-a-small-cache))
  the hottest HC680 read 54 °C (plain rebuild), 52 °C (rebuild with a cache device) and 48 °C (drills), with no pause for
  temperature in any rebuild. What that work was is not recorded, so this is not a recipe. The limit used here is
  58 °C: load is stopped there. Plan the airflow before filling all five bays.
- **A hard reset with a full volume cache is expensive without a recovery step.** On 2026-11-06 a
  held power button left all 491,519 cache blocks dirty and a copy-back of days
  ([08, section 7](08-caching.md#7-after-an-unclean-stop-the-whole-cache-is-copied-back)). The box
  was in fact still reachable over Wi-Fi. Check every way in before cutting power.
- **The box stayed off after a mains interruption.** BIOS 1.03 has Advanced → AMD CBS → FCH Common
  Options → Ac Power Loss Options → Ac Loss Control, with the firmware default Always Off. Always
  On is the setting to try; that the box then starts by itself has not been verified on this unit.
- **The 64 GB system SSD is small.** It also holds the storage guest's system disk. Pool data and
  the volume cache are on other devices.

## 6. Not measured

- A completed rebuild without a cache device (the plain run was stopped at 56 %, [section 7.1](#71-member-rebuild-plain-and-with-a-cache-device)),
  and a consistency check of the rebuilt member (none was run).
- Power at the wall and noise.
- Writes with all five bays busy at once through the one JMB585.
- A real power cut. The reset drills (including those in [section 7.3](#73-reset-drills-with-a-16-gib-cache-2026-12-01)) were guest
  resets; the drives stayed powered.
- A 7.4 kernel without patches.
- Hot-plugging a drive while the controller is passed to the guest.

## 7. Update 2026-12-01: member rebuild, a RAID1 limit, and a drill with a small cache

Measured on the same box between 2026-11-22 and 2026-12-01, in the storage VM, on a self-built
kernel 7.2.10 with the dm-zoned changes of this guide. Times are CET. The pool was the usual
dm-zoned (one per drive) → md RAID5 with a 512 KiB chunk. Every number in 7.1 is from the author's
notes written while the runs were going; the raw sample logs stayed inside the VM and are not
included here.

### 7.1 Member rebuild, plain and with a cache device

The same member was rebuilt three times. "Plain" is the layout this guide recommends for
running; "with a cache device" is the one it recommends only for a rebuild
([08, section 3.3](08-caching.md#33-how-to-set-it-up), [09, section 2](09-cache-devices-fixes-results.md#2-attaching-and-detaching-a-cache-device-without-a-rebuild)).
The cache device here was **240 GiB on the box's own NVMe SSDs**, not a NAS virtual disk as in September.

| Run | What | Result |
|---|---|---|
| T3a | Plain member; only the first 2 TiB rebuilt (`sync_max`) | 64,437 s (17.9 h), **34 MB/s** average |
| T3b | Plain member, full rebuild, started 2026-11-24 02:26 | Last sample after 127.1 h: 55.8 % (15.06 of 26.99 TB), **32.8 MB/s** average; stopped shortly afterwards at about 56 %. Projected: about 9.5 days |
| T3c | Same member re-formatted with a 240 GiB cache device, started 2026-11-29 09:59 | **Finished 2026-12-01 02:41**: 146,484 s (40.7 h) wall, including a 15-minute manual pause for an unrelated test, so about 40.4 h of rebuilding; **about 186 MB/s** average over the rebuilding time (about 184 MB/s over the wall time) |

- **The plain rebuild is about as slow as on the Synology.** It started at 184 MB/s (the start of the drive had been rewritten in
  T3a) and fell to about 32 MB/s. The daily averages stayed between 31.8 and 33.8 MB/s and were flat over the
  first 56 % of the drive. The survivors stayed in sync throughout. The 9.5 days is a projection from 56 %; the run was
  stopped to start T3c. A full member of about 27 TB at T3a's 34 MB/s would take about 9 days.
- **A larger md stripe cache helped a little.** Raising `stripe_cache_size` from 256 to 4096 (on 2026-11-29, at about 09:30)
  moved the rebuild from 28 to 35–36 MB/s, about 25–29 %. T3c ran with the 4096 setting from the start, while most of T3b ran with 256. The drives' write load did not change: roughly twice
  the rebuilt bytes were written, plus reads back from the member being rebuilt (the new member read about 31 MB/s while it
  wrote 63–72). The 9.5 days does not include this gain.
- **With the cache device the drive was no longer the bottleneck at first.** It started at 200 MB/s while the cache
  filled. In the first 15 and 45 minutes the new member's drive read 0 MB/s and wrote 191–193 MB/s, against 198–201 MB/s
  of rebuild progress: no read-back, about one drive byte per rebuilt byte. These are early samples only, not a
  measurement of the whole run.
- **It slowed down towards the end of the drive.** The rebuild ran at about 203 MB/s for its first 26 hours or so, until about
  2026-11-30 12:00 (by arithmetic about the first 70 % of the drive; the position was not recorded). From that afternoon the cache was full (0 of 952 zones free) and the drive's own sequential write
  set the pace: 184, 175, 157, 144, 131 and 117 MB/s at the inner end. The drive read 0 MB/s throughout. The cache holds
  only about one hundredth of the member, so the author's reading is that the slowdown is the drive's inner-zone speed,
  which the cache no longer hid once it was full. The plain run showed no such slope up to 56 %, but it never reached
  the inner part either. The cause was not tested.
- **Result: about 9.5 days projected → 40.7 hours measured, about 5.6 times faster** (the ratio of the average rates,
  186 to 32.8 MB/s, is 5.7). Read this with care: the comparison is the finished T3c against the stopped T3b's
  projection, it is one drive, one run each, and **the cache device was not the only change**: T3c also ran with
  `stripe_cache_size` 4096, which was worth about 25–29 % in T3b. The two changes were not separated. It points the same way as the September Synology result (2–3 days against about 10) and does not replace it: the
  cache here is local and the Synology's was behind DSM.
- **The rebuilt member was not checked.** `mismatch_cnt` read 18,344 afterwards. The author's note calls it a leftover
  counter (a recovery does not compare), but no check pass was run to confirm it (it would take about 37 h), so the
  rebuilt member is **not** verified clean here.
- **The write load on the cache SSDs was sampled only at the start**: in the 15- and 45-minute samples one SSD read
  163–339 MB/s and wrote 201–209 MB/s, and those figures include the LVM mirror's own initial sync, which ran until
  about 10:20 on 2026-11-29. Nothing was recorded for the rest of the run.
- **The cache mirror was built by hand for this test.** The md RAID1 on the two 258 GiB cache partitions of
  [section 1](#1-the-box-and-how-the-drives-are-attached) held nothing at the time; it was taken apart and an LVM RAID1
  was built on the same two partitions instead (the rest of each SSD was not touched); see 7.2 for why. That layout is
  therefore not the production one, and the author's automation did not know about this cache device.

### 7.2 Known issue: an md RAID1 cannot be the regular device of a dm-zoned cache device (kernels 7.2.10, 7.3.6, 7.4-rc5)

- **Symptom.** `dmzadm --format <cache device> <zoned drive>` succeeds, but creating the target fails:
  `device-mapper: table: ...: zone sectors is not consistent across all zoned devices`, then
  `Cannot calculate initial queue limits`.
- **Cause.** The device-mapper core stacks the limits of all underlying devices and takes the zone size from the
  gcd of their `chunk_sectors` before dm-zoned's own limits hook runs (`drivers/md/dm-table.c` in 7.2). An md RAID1
  sets `chunk_sectors` to 131,072 sectors (64 MiB) in `raid1_set_limits()` (`drivers/md/raid1.c`), whatever the
  bitmap: removing the bitmap and restarting changed nothing. On this box the RAID1's `chunk_sectors` was 131,072, its
  member SSDs 0 and the host-managed HC680 524,288 (256 MiB zones), so the zone size became 131,072 and the HC680
  "did not match".
- **Scope.** Seen on this box on a self-built 7.2.10 with real drives. Later reproduced in a test VM with
  memory-backed emulated devices (a zoned null_blk with 256 MiB zones and loop devices) on vanilla 7.3.6 and
  7.4-rc5; there an md RAID0 (512 KiB chunk) and a dm-linear over an md RAID1 failed the same way, and an LVM RAID1 or a
  bare loop device worked. The same test passed on Debian's 6.12.118 kernel, where the md RAID1 and RAID0 reported
  `chunk_sectors` 0. Other kernels, and the release in which the RAID1 limit appeared, were **not checked**. It affects an md RAID1 used as the regular (cache) device of a dm-zoned target; the
  dm-cache volume cache on an md RAID1, which this guide uses, worked on the same box and is not affected.
- **Workaround used (lab, empty cache).** In the lab the two SSD partitions were taken out of md while the mirror held nothing, an
  LVM RAID1 was built on them (`lvcreate --type raid1 -m1 ...`; its `chunk_sectors` read 0 here), and `dmzadm --format` was
  run on that logical volume with a normal `zoned` table. That is what the rebuild in 7.1 ran on. **Do not repeat this
  on a cache device that holds data**: with write-back caching it can hold the only copy of recent writes. Detach and
  flush it first ([09, section 2](09-cache-devices-fixes-results.md#2-attaching-and-detaching-a-cache-device-without-a-rebuild),
  [08, section 3.2](08-caching.md#32-attaching-and-removing-a-cache-device)). Both an LVM RAID1 and a plain partition take their limits
  from the disks under them, so check the `chunk_sectors` of the device you give `dmzadm` (`/sys/block/dm-N/queue/chunk_sectors`
  for an LV; a partition has its disk's value): it must read 0 (or a multiple of the zone size). A plain partition should then avoid the problem as well, but without
  redundancy; it was not tried. An LVM RAID1 was not compared with an md RAID1 for behaviour after a crash.
- **What this means for the recommendation.** The advice to give a replacement drive a cache device for its rebuild
  stands, but on these kernels a mirrored cache device needs one of the above, or a fix in the device-mapper core
  or dm-zoned.
- **Fix proposed upstream (2026-12-01).** The defect is in the device-mapper core, not in md: it takes the zone size
  from a value that only means "zone size" when every device of the target is zoned. md RAID0/RAID10 and dm-stripe
  report that value since 6.17, md RAID1 since 7.3 and 7.2.y. An RFC patch, "dm-table: take the zone size from the zoned
  devices of a target", was sent to dm-devel with the report:
  <https://lore.kernel.org/all/20261201121037.366367-1-illofspeed@gmail.com/>. Not merged as of 2026-12-01.

### 7.3 Reset drills with a 16 GiB cache (2026-12-01)

Three guest resets (`echo b > /proc/sysrq-trigger`, 3 s after a state record, while a 120-second writer ran), one per
case (two were writethrough, one was write-back). The pool: md RAID5 over the three dm-zoned drives, LUKS2, **btrfs** (the drills of
[08, section 7.1](08-caching.md#71-reset-drills-with-a-full-cache-2026-11-22) used XFS), and a **16 GiB** dm-cache
volume cache (32,768 blocks of 512 KiB) on an md RAID1 of two 20 GiB partitions. A 22.6 GiB set of files was
checked against checksum manifests after each reset. Recovery was the author's automatic compare-and-copy step at boot,
which is not published here, as before.

| Case | Reset to pool online | Cache blocks mapped (at recovery) | Differed from the RAID and copied | Files checked |
|---|---|---|---|---|
| Cache never cleanly shut down | 1 min 41 s | 2,202 | 0 | 1,009 + 1,003, 0 bad |
| Writethrough | 1 min 39 s | 3,270 | 0 | + 1,002, 0 bad |
| Write-back (a sample just before the reset showed 5,131 mapped, 1,219 of them dirty) | 2 min 08 s | 5,141 | 1,219 (a second compare: 0) | + 1,004, 0 bad |

- **Do not read these times as an improvement on the 11 min 37 s and 22 min 18 s of section 4.** Those drills had a
  full 240 GiB cache (about 491,500 blocks mapped); these had a 16 GiB cache with 2,202 to 5,141 of 32,768 blocks mapped,
  and the time presumably depends mostly on the mapped blocks (boot, assembly and copying also count; this was not
  separated). They show that the recovery step also works with btrfs on top: every file in the manifests verified, and
  in write-back mode a second compare found no mapped block that still differed; nothing more.
- All three recoveries ran by themselves: the automatic step started at boot (reason: unclean cache superblock),
  compared and copied, and the pool then mounted. The cache mappings were kept and marked clean (the cache stayed warm).
- No kernel oops, and no repeat of the 2026-11-15 failure in which the cache's metadata hints were missing. The
  drives stayed at or below 48 °C.
- These were again guest resets with powered drives, and one run per case; the build of the recovery tool used is
  not published either.

## Other pages

[01 — Requirements and risks](01-requirements-and-risks.md) ·
[02 — Synology controller passthrough](02-synology-controller-passthrough.md) ·
[03 — Guest storage stack](03-guest-storage-stack.md) ·
[04 — OpenMediaVault and Synology integration](04-openmediavault-and-synology-integration.md) ·
[05 — Operations, monitoring, performance](05-operations-monitoring-performance.md) ·
[06 — Alternatives and lessons](06-alternatives-and-lessons.md) ·
[07 — Prior art](07-prior-art.md) ·
[08 — Caching](08-caching.md) ·
[09 — Cache devices without a rebuild, fixes, results](09-cache-devices-fixes-results.md)
