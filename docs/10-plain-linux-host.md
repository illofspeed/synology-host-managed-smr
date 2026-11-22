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
cache path and competing I/O, and a member rebuild has not been measured on this box.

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
61 times.

## 5. Problems

- **Cooling is marginal with five drives.** The BIOS's own fan control ran the drive fan at about
  1,950 RPM. In an early soak the three HC680 reached 58 °C even at about 2,500 RPM. With the fan
  following the drives they read
  52–55 °C on 2026-11-17. On 2026-11-22, with five drives installed and the fan at full speed
  (about 3,570 RPM), the drives read 55–57 °C idle and the cache SSDs 64–65 °C. After work on the
  box's cooling the same day they read 48–50 °C, and 51–53 °C at the end of the write-back reset
  drill. What that work was is not recorded, so this is not a recipe. The limit used here is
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

- A member rebuild on this box.
- Power at the wall and noise.
- Writes with all five bays busy at once through the one JMB585.
- A real power cut. The reset drills were guest resets; the drives stayed powered.
- A 7.4 kernel without patches.
- Hot-plugging a drive while the controller is passed to the guest.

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
