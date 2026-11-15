# Journal — synology-host-managed-smr

Newest first. Changes and validation for the public guide; private host operations remain
in their owning repositories.

## 2026-11-15 — owner + claude — NAS crash passages removed; status note trimmed

Owner: "update the giude and everything, remove loose ends", then "I would remove info about crashes, it seems not related
to what we do".
Changed:
- NAS kernel crash material removed: README warning and risk item; docs/01 intro note and section 7.1 (7.2-7.9 renumbered
  7.1-7.8, links updated); docs/02 "Known risk" section and two references; one clause each in docs/03, 04, 06, 07;
  docs/05 intro bullet and two cross-references; docs/05 4.5 is now "After an unclean NAS stop" (the 2026-09-24 account
  and the "fix in place rather than restart" step removed, steps renumbered).
- Generic unclean-stop risks stay (docs/01 7.2 item 2, README risk 6).
- README: status note cut to results (setup no longer in service; upstream fixes); "runs" -> "ran".
Why: the crash lines were stale (a further crash on 2026-11-07 did not fit the passthrough pattern), and the owner judged
them unrelated to the guide's subject. Earlier entries and git keep the history. Leak scan: HARD 61 before and after.

## 2026-11-15 — owner + claude — status: dm-zoned v7 merged, 88SM9705 fix upstream, pool retired, cache copy-back after an unclean stop

Owner: "let's update what is needed".
Changed (current-state lines only):
- `patches/upstream/README.md`, `docs/07-prior-art.md`, `docs/09-cache-devices-fixes-results.md`: v7 1/2 + 2/2 merged into
  linux-dm `dm-7.4` on 2026-11-04 (9bb1d148, dab527d8, patchwork series 1200936). Marco Ziliani's libata-pmp SEMB fix is
  6b67cdb463b0, merged for 7.4 and in the 7.3/6.18/6.12 stable review queues on 2026-11-13.
- `docs/02-synology-controller-passthrough.md`: the fix above makes `norst` unnecessary. With it, last drive at 11 s instead of
  197 s on 7.4-rc1, and about 9 s on the as-built guest's patched 7.2.10.
- `README.md`: a status note (drives moved off the DX1222 on 2026-10-23; that pool retired 2026-11-14; now a test lab) and a
  warning that a volume cache comes back all-dirty after an unclean stop.
- `docs/08-caching.md`: new section 7 with the November writethrough results (crash test with 1,740 MiB: ~90 s copy-back; reset
  of 2026-11-06 with 240 GiB: 0.6 MiB/s, 4-7 days; compare-and-copy then empty metadata: 23.5 min). The untested item now
  names write-back mode only.
Sources: bwro-homelab JOURNAL (2026-11-07 ~10:30, 2026-11-14 ~11:00), `docs/n5-volcache-soak-plan-2026-10-31.md`,
`docs/n5-storage-vm-guest-steps-2026-10-26.md`. Leak scan: HARD 61 before and after (all pre-existing).

## 2026-11-02 — claude — status text: libahci in 7.4-rc1, dmzadm merged, Assisted-by gone

Changed: patches/upstream/README.md, docs/07-prior-art.md, docs/09-cache-devices-fixes-results.md (current-state lines only). v7 was posted on 2026-11-03 (23:04 CET); `patches/upstream/dm-zoned-reclaim-v7/` holds the stored copies and the send tooling. Not committed.

## 2026-10-17 — claude — libahci FBS fix: new upstream commit ID

Changed: every reference to libata commit 21d333ab now names 23eab9e8 (7 files); the upstream status row records the re-apply.
Why: Niklas Cassel re-applied the patch to libata for-7.4 on 2026-10-15 to add Damien Le Moal's Reviewed-by. Verified on git.kernel.org:
23eab9e8 is in for-7.4 with the same subject, Fixes tag and Reviewed-by; the code is unchanged.
Also corrected (found by the review of an STH reply, 2026-10-17):
- `block/blk-zoned.c` is NOT byte-identical in 7.1.8 and 7.2: stable v7.1.8 vs v7.2.6 differ in 5 hunks, all in zone write plug
  workqueue setup/teardown (alloc once, WQ_PERCPU, drain instead of destroy), none in the write path. Wording now "barely changed"
  and "an unlikely explanation" in README, docs 01, 03, 05, 06, 07.
- The fixed combined patch was published on 2026-10-15 (e22a5a9; 48b27e3 has no -EBUSY back-off), so the affected-copies cutoff
  is "obtained before October 15", not "earlier on October 13" (README, docs 03, 05, 09).
- README and doc 01 now say both NAS crashes followed a start or reset of the guest carrying the 9235 (the 2026-09-19 one
  coincided with a watchdog reset), matching doc 01's incident detail.
Second review round (Codex 20261017T083907Z-review-6dStWY + three Claude refuters, all fix-first, accepted):
- docs/07 also carried the blk-zoned claim (now fixed there too); README tree label and doc 09 section 4.2a now date the
  public fix to e22a5a9 (2026-10-15 18:37 UTC); cutoff text names that commit; doc 09 gives the grep check for the patch
  file and the srcversion check for the running module.
- libahci: 23eab9e8 is paired with its re-apply date (2026-10-15) in docs 07 and 09; the out-of-tree patch header says
  "queued" instead of "merged into Linux 7.4" / "Not needed on 7.4+".
- Crash wording: "coincided with" instead of "followed" (the 2026-09-19 order is not established).
- Privacy: the five lore.kernel.org search links (the archives show the sender address) are replaced by patchwork links,
  the applied libata commit, or plain subjects.
State: uncommitted, waiting for the owner's OK to commit and push (public repo, no-reply identity).

## 2026-10-15 — codex — correct the dm-zoned idle-loop patch and guide

Changed: combined dm-zoned patch gains the idle no-work guard/backoff; guide updates distinguish patch variants, historical benchmarks, uncertain incidents and applied-then-reverted upstream status. Original lab logs and samplers are preserved with hashes.
Why: the published patch retained the idle CPU loop; its periodic-kick advice could also trigger that loop on stock modules. The October 13 draft had factual and activation gaps identified by review.
State: parent source-equivalence check passes: corrected combined patch and prepared v6 produce byte-identical reclaim source. Local shell syntax, prose whitespace, evidence checksums and changed-page internal links pass. Unified-patch context whitespace and raw log bytes are preserved exactly. Strong Codex publication reviews completed; all findings corrected and a final read-only Codex check found no remaining blockers. No fresh compilation or host testing.
State: final review also found a CPU-sampler formula error (steal counted, IRQ omitted); CPU percentages are withdrawn from the guide table, and raw evidence is retained with this limitation. The 95-second 7.2.6 drain claim is withdrawn because the old sampler logged the wrong zone field. v6's retained evidence shows 18 requests / 30 seconds and fully free random zones by the +90-second sample.
Next: upstream mail remains held until 7.4-rc1, the bugfix/enhancement split and the documented send gates; v6 is prepared, not sent.
Refs: docs/evidence/dm-zoned-idle-2026-10-13/README.md; patches/upstream/README.md. Parent Codex integrated the correction; advisory Codex research and independent source-equivalence review supplied evidence, checked again by parent.
