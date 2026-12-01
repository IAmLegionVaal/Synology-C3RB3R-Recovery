# Synology DSM C3RB3R recovery runbook

Prepared 2026-12-01. This is an original operational companion to the upstream toolkit in this GitHub fork. Start here; retain the upstream guides for detailed tool behavior.

**Recovery was reported successful by this repository owner. The method, hardware, DSM build, file counts and verification evidence have not been supplied for publication.** See [our case status](OUR-RECOVERY.md). This guide is a reproducible procedure, not a reconstruction of undocumented incident actions.

## 1. Contain damage without discarding volatile evidence

1. Keep a trusted local console or restricted management connection available. Isolate the NAS from the Internet and peer systems at the network boundary, covering IPv4 and IPv6. Pause replication and synchronization that could propagate changes. Record actions and UTC times privately.
2. Verify the encryptor using process identity, executable, command line, start time and observed behavior. A matching name alone is insufficient. Suspend only the verified PID using `sudo kill -STOP VERIFIED_PID`; confirm **every thread** is in state T. State D means an I/O wait and is not confirmation of suspension. Recheck identity to avoid PID reuse. Do not send CONT or terminate the stopped process.
3. Do not reboot, power off, upgrade DSM, reinstall, clear caches, disable swap, repair the pool, run balance/defrag/TRIM, delete snapshots or empty recycle bins while preserving evidence. Do not spend the memory-preservation window on a full inventory.
4. Confirm independent destination media, its actual mount/device, available space and restricted permissions. A second folder or volume in the affected pool is not independent storage. Do not assume /tmp is safe or large enough.

If the NAS is already off, do not boot it to try to retrieve old live RAM. Preserve disks, existing captures and snapshots. If isolation is impossible or encryption continues, an incident responder must decide the containment/evidence trade-off and record it.

## 2. Preserve memory, executable and acquisition records

Use the [pinned physical-memory guide](https://github.com/soimy/c3rb3r-rescue/blob/ef18b9980cccfe8326b16557c6b48933a80e0c99/skills/dsm-ransomware-rescue/references/physical-memory.md). Bring reviewed tools from a clean system; do not install an analysis environment on the affected pool.

1. Record UTC time, model, DSM build, architecture/kernel, uptime/reboot history, process identity, memory maps, mounts, /proc/iomem and actual swap use. Keep hostnames, addresses and paths private.
2. For a surviving stopped process, inspect and then capture to a new directory on independent evidence media. The collector checks executable hash, process start ticks, stopped threads, memory mappings and destination device. Preserve the executable without running it.
3. Use the collector's inspected values for the following placeholders. These are templates, not commands ready to paste:

```sh
sudo python3 /opt/ir/capture_process_memory.py inspect --pid VERIFIED_PID
sudo python3 /opt/ir/capture_process_memory.py capture \
  --pid VERIFIED_PID --expected-start-ticks VERIFIED_START_TICKS \
  --expected-exe-sha256 VERIFIED_EXE_SHA256 \
  --expected-output-device VERIFIED_DEVICE_NUMBER \
  --output /mnt/independent-evidence/NEW_CASE/process-new
```

4. Preserve all capture receipts, excluded mappings, holes, stderr and interrupted output. In the pinned collector, exit 2 can mean missing pages or unaddressable mappings; partial evidence may still be useful. Zero-filled holes are not acquired zero-valued RAM. Issue #14's high-address vsyscall problem is handled by explicit exclusions in the pinned revision.
5. Hash evidence and verify transferred copies on a clean host. Keep originals immutable and record who collected/transferred each item, times, tool versions, hashes and any failures. Live acquisition changes some system state; document this limitation.
6. Assess whole-system RAM and used swap after the quickest viable process capture. AVML, LiME, QEMU guest RAM and process mappings are different formats. A zero exit code does not prove coverage. Preserve address mappings and check coverage against the saved RAM map. Do not force-load a kernel module, weaken protection or reboot to enable capture. The QEMU-specific extractor is not a generic LiME/physical-RAM parser.

## 3. Validate the exact variant and session

The suffix .L0CK3D and ransom-note name read-me3.txt are triage indicators, not proof of compatibility.

1. Privately hash the preserved executable. The upstream analyzed sample is SHA-256 `802ac85d19dc6db2b1849bb3499877280544d04a0ae94d4c408b6c321669903d`. This is a **public upstream indicator**, not a claim about our incident. A different hash requires separate analysis; do not apply sample-specific addresses blindly.
2. On independent ciphertext copies, use the pinned footer inspector:

```sh
python3 skills/dsm-ransomware-rescue/scripts/inspect_footer.py \
  --input-copy /analysis/copies/example.L0CK3D
```

3. Check the 588-byte EOF footer, stored original length, supported mode, partial parameter, marker and encrypted ranges. Reject truncation, appended data and unexplained layout differences. Keep unsupported files intact.
4. Group sessions separately. The four-byte marker can vary by session, as issue #14 demonstrated, and a matching marker does not prove the same key. Set an explicit expected marker only after validating the layout; never disable checks to force a result.
5. For a compatible process capture, use the upstream recover_process_key.py with the matching sample profile. It produces candidate 48-byte IV/key material. Keep it outside Git and validate on files before accepting it. Different binaries, relocation or memory formats need separate work.
6. Do not assume someone else's published key applies. The existence of a candidate or successful footer parsing is not proof of decryption.

## 4. Recover only independent copies

1. Preserve source evidence; create working ciphertext copies and a separate new output directory, all outside the affected pool. Never decrypt in place. A reflink/snapshot on the same pool is not independent preservation.
2. On a clean isolated analysis host, review the pinned source and dependencies. Use Python 3.11+ for analysis; upstream notes Python 3.8+ suffices for several standard-library capture/inspection tools. Run upstream tests in the clean environment before relying on the tools.
3. Keep IV/key material in a private file, not arguments, issue reports or this repository. After confirming the format/session, pilot several representative files:

```sh
.venv/bin/python skills/dsm-ransomware-rescue/scripts/decrypt_copy.py \
  --copy-root /analysis/copies \
  --input-copy /analysis/copies/example.L0CK3D \
  --master-file /analysis/private/master.bin \
  --expected-marker REVIEWED_8_HEX_DIGITS \
  --output /analysis/recovered/example \
  --expected-sha256 KNOWN_SAME_VERSION_ORIGINAL_SHA256
```

4. If no trusted original digest exists, omit that last option and mark the output a candidate until other checks finish. Retain no-overwrite, path, size, mode and key-record checks. Do not trim or edit evidence to silence errors.
5. Wrong IV material can produce corrupt content even when a key-record check passes. Test full files across modes, sizes and sessions before expanding. Keep per-file outcomes, failures and verification levels in a private manifest.

## 5. Btrfs fallback when no usable key survives

Prefer intact independent backups or pre-incident snapshots after validating their version and integrity. Preserve snapshots before copying out. Failure to find a key does not establish that all files are lost.

The fallback is filesystem reconstruction, not cryptographic decryption. Review [crt106/c3rb3r-btrfs-recovery at the pinned revision](https://github.com/crt106/c3rb3r-btrfs-recovery/tree/15798509b61b112704636154ba8132d60ff76599) and the [upstream integration cautions](https://github.com/soimy/c3rb3r-rescue/blob/ef18b9980cccfe8326b16557c6b48933a80e0c99/skills/dsm-ransomware-rescue/references/btrfs-recovery.md). No fallback code is vendored here.

1. After volatile preservation, acquire suitable disk/filesystem images with qualified assistance. A copied encrypted file lacks old extents and filesystem history. Preserve disk order and RAID/LVM/cache/encryption metadata. Do not detach a live array or apply generic assembly commands to originals.
2. Analyze independent images/clones with the correct storage layers and a reviewed read-only/no-log-replay approach. A read-only file descriptor does not freeze a writable mount; a plain read-only Btrfs mount can still have log-replay implications.
3. Record filesystem and device IDs, subvolumes, data profile, sector size, compression, checksums and actual per-file flags. Do not infer the full layout from a DSM checkbox or assume every SHR array maps identically.
4. Read compatibility notes and review the tool before privileged use. On the clone, begin with one representative file and the tool's preflight, then inspect env/gens/survey/plan output. Require relevant mapping checks to be present and passing: a printed summary or exit 0 alone is insufficient.
5. Establish old-extent provenance and compare mapped current bytes against the current file. Validate generation boundaries and device/stripe mappings. Stop on mapping mismatches; do not guess by physical adjacency.
6. Extract a small pilot to independent output storage. Validate checksum self-tests and covered blocks, known originals and full format decoding before scaling. Keep mapping plans and distinguish mapped, inferred, partial and unavailable ranges.

**Limits:** freed/reused/discarded extents may be unavailable; full encryption often leaves fewer references. NoCOW does not by itself prove loss because historical sharing/snapshots can matter. Compressed/inline extents, striped/multidevice layouts, repeated encryption and unsupported range formulas need specialist handling. Missing checksum coverage is not a pass; checksums do not prove that an inferred block belongs to the desired historical file. This Btrfs method does not apply to ext4 or ZFS. The upstream integration review refers to an older fallback revision; re-review its cautions against the newer pin rather than assuming fixes.

## 6. Verify and report accurately

| Evidence | Permitted conclusion |
| --- | --- |
| Full SHA-256 and/or byte comparison against an independent same-version original | Exact recovery for that file |
| Complete archive test, decoder pass or isolated application restore | Passed that specific validation; historical byte identity remains unproven |
| Valid extent mapping and matching checksum-covered blocks | Integrity of the checked ranges under documented mapping assumptions |
| File opens, recognizable header or thumbnail only | Candidate; insufficient for complete recovery |
| Partial output, errors, unchecked ranges or unsupported mode | Partial/unverified/failed, recorded separately |

Hash originals/copies/outputs separately: a copy hash proves transfer consistency, not that a decrypted result is correct. Test archives completely and restore databases/applications in an isolated environment. Do not enable document macros or execute recovered binaries. Preserve manifests privately, including denominator, duplicates, failures and verification scope; report counts only when measured.

## 7. Protect evidence and rebuild safely

Keep dumps, keys, malware, ciphertext, recovered files, credentials, logs, private paths and identifying metadata in an access-controlled encrypted evidence store **outside the repository**, including outside Git history, issues, Actions artifacts and releases. Do not upload samples to public scanning services. Hashes of private business files can also be sensitive.

This public fork includes upstream-authored historical material, including its explicitly published recovery candidate; none of it is this owner's incident evidence or authorization to publish new keys. The fork preserves that public history. A .gitignore or publishing checker cannot make sensitive material safe after it is committed. Review only explicitly staged changes and all publication metadata.

After evidence preservation and acceptance testing, rebuild the NAS from trusted sources, patch the verified exposure, remove unnecessary external access, rotate credentials and sessions from clean systems, restore validated data, test offline/immutable backups and monitor for reinfection. Recovery does not establish that the NAS is trustworthy or that no data was exfiltrated.

## Review status

This addition was checked against pinned upstream documentation, issue #14 and the fallback repository's license/compatibility notes. It does not claim a fresh code audit, real-device test or replay of this owner's recovery. Follow [ATTRIBUTION.md](ATTRIBUTION.md) for source and licensing decisions.
