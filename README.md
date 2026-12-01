# Synology C3RB3R Ransomware Recovery

An operator-first recovery manual and toolkit for the Synology DSM C3RB3R / .L0CK3D ransomware family. This is an attributed fork of [soimy/c3rb3r-rescue](https://github.com/soimy/c3rb3r-rescue); the original implementation, tests and historical documentation are preserved. The owner reports a successful recovery, but the exact method, system specifications and measured results have not been provided for publication. See [case status](OUR-RECOVERY.md) and [attribution](ATTRIBUTION.md).

> **EMERGENCY: do not reboot, power off, upgrade DSM, kill the encryptor, run filesystem repairs, delete snapshots, or write recovered files to the affected storage pool.** Isolate the NAS while retaining a restricted management channel. If the verified encryptor is still running, stop it without terminating it and preserve its memory immediately. This is not a universal CERBER decryptor.

## Contents

1. [Choose the recovery route](#1-choose-the-recovery-route)
2. [Prerequisites and safe setup](#2-prerequisites-and-safe-setup)
3. [Connect and identify the NAS](#3-connect-and-identify-the-nas)
4. [Identify and suspend encryption](#4-identify-and-suspend-encryption)
5. [Capture the process memory](#5-capture-the-process-memory)
6. [Transfer and preserve evidence](#6-transfer-and-preserve-evidence)
7. [Set up the analysis workstation](#7-set-up-the-analysis-workstation)
8. [Extract the session key](#8-extract-the-session-key)
9. [Inspect encrypted file copies](#9-inspect-encrypted-file-copies)
10. [Decrypt a sample copy](#10-decrypt-a-sample-copy)
11. [Scale and verify recovery](#11-scale-and-verify-recovery)
12. [Alternative recovery routes](#12-alternative-recovery-routes)
13. [Troubleshooting and stop conditions](#13-troubleshooting-and-stop-conditions)
14. [Rebuild and secure the NAS](#14-rebuild-and-secure-the-nas)
15. [File reference and attribution](#15-file-reference-and-attribution)

## 1. Choose the recovery route

| Current state | Route |
| --- | --- |
| Physical DSM, original encryptor alive | Steps 2–11: suspend, capture process mappings, extract matching session material, decrypt copies. |
| Virtual DSM on Proxmox, guest still running | Preserve memory from the trusted hypervisor; see step 12. |
| Process exited, NAS not rebooted | Promptly preserve available RAM and actual swap; assess snapshots and Btrfs. |
| Already rebooted or powered off | Previous live process memory cannot be recovered by booting again. Preserve disks, existing dumps, snapshots and backups. |
| Intact pre-incident backup or snapshot | Prefer validated original copies; preserve volatile evidence if applicable. |
| No usable key, Btrfs volume | Assess old extents on a properly acquired clone; step 12. |
| ext4 or ZFS | The Btrfs fallback does not apply; use a qualified filesystem-specific recovery route. |

The supported sample uses session-specific material. Matching ransom notes or file extensions alone do not establish compatibility. [Issue #14](https://github.com/soimy/c3rb3r-rescue/issues/14) reports a physical DS920+ recovery; two files matched known originals and a third was a readable PDF. This is independent community reporting, not a guarantee for another NAS.

## 2. Prerequisites and safe setup

| Required | Purpose |
| --- | --- |
| Authorized incident responder and restricted local console/SSH | Identify and contain the affected NAS without exposing it. |
| Independent protected evidence storage | Process maps, executable, receipts, disk images and copied ciphertext. Not a different directory or volume on the affected pool. |
| Clean Linux analysis workstation or isolated VM | Python 3.11+, Git, dependency installation, key extraction and decryption. Linux is recommended for the process collector's POSIX file protections. |
| Reviewed collector and matching sample profile | Capture on DSM with compatible Python 3.8+; extract offline. |
| Known same-version originals, where available | Full-file hash comparison. |
| Enough capacity | Capture space based on readable virtual mappings (not just RSS), plus ciphertext copies and separate recovered output. |

Use the upstream source pin documented in [ATTRIBUTION.md](ATTRIBUTION.md). On a clean workstation, obtain and review the tool before bringing the minimal collector to the affected machine. Do not clone, install dependencies or create a venv on the NAS storage pool. Do not delay a viable volatile capture to finish the analysis environment.

**Command conventions:** commands are separated by execution host. Replace example paths, account names, addresses, and values beginning VERIFIED_/REVIEWED_/KNOWN_ with actual reviewed values. Commands are not an unattended script; stop at each validation gate. Use a secure terminal and never paste passwords, private keys, dumps or client data into GitHub or an AI service.

## 3. Connect and identify the NAS

**Management workstation:** if a trusted local console is unavailable and SSH is already authorized, use an isolated management network. Verify the SSH host fingerprint against a trusted record; do not accept an unexpected key.

~~~sh
ssh admin@NAS_MANAGEMENT_ADDRESS
~~~

**NAS — read-only triage:**

~~~sh
date -u
uname -a
uptime
cat /etc.defaults/VERSION
cat /proc/sys/kernel/syno_hw_version
cat /proc/meminfo
cat /proc/mounts
cat /proc/swaps
df -h
~~~

Record the output privately. A missing DSM-specific path or a denied read must be recorded, not silently ignored. Determine model, DSM build, architecture, reboot history, filesystem, storage layers and available memory. Use an independently verified evidence mount; no output has been redirected to the NAS in these examples.

Contain at the network boundary: restrict both IPv4 and IPv6, stop propagation through replication/sync, and preserve your restricted management connection. Do not disconnect the only console path or change settings that could cause a reboot.

**Gate:** if the NAS has been powered off or rebooted since encryption, do not attempt to recreate the old process by starting the ransomware. Go to step 12 unless a historical capture exists.

## 4. Identify and suspend encryption

**NAS — inspect before acting:**

~~~sh
ps -ef
~~~

Look for suspicious executable paths, unexpected arguments, deleted executable links and behavior consistent with the incident. Do not assume any name is malicious by itself. After identifying a candidate, set the actual numeric PID:

~~~sh
PID=VERIFIED_PID
sudo ls -l "/proc/$PID/exe"
sudo cat "/proc/$PID/status"
sudo sha256sum "/proc/$PID/exe"
~~~

Compare the executable digest, identity/start time and observed behavior. The upstream reviewed packed sample SHA-256 is:

~~~text
802ac85d19dc6db2b1849bb3499877280544d04a0ae94d4c408b6c321669903d
~~~

A different executable requires separate analysis; never suspend an unrelated service solely because of a process name or a similar hash indicator.

Only once malicious identity and the PID are verified, suspend rather than terminate:

~~~sh
sudo kill -STOP "$PID"
sudo sh -c 'for f in /proc/"$1"/task/*/status; do printf "%s: " "$f"; grep "^State:" "$f"; done' sh "$PID"
~~~

**Expected:** every thread is T (stopped). D means an I/O wait, not confirmation of suspension. Recheck PID identity and start time. If the process is not fully stopped, identity changes, or threads remain D, do not assume the capture is consistent; escalate and record the containment/evidence trade-off. Do not send CONT or KILL.

## 5. Capture the process memory

**NAS:** this is time-sensitive. Bring the reviewed collector from the clean workstation to a trusted, verified independent tool location. The examples assume it is available at /opt/ir/capture_process_memory.py; substitute the actual trusted path. Do not install it on the affected data pool.

Verify the destination with the storage inventory and physical mapping; checking available space or a device number alone does not prove it is independent.

~~~sh
df -h /mnt/ir-evidence
stat -c '%d' /mnt/ir-evidence
cat /proc/mounts
~~~

Only after confirming the mount and independent storage, create a new private case directory. Stop if it already exists or creation fails.

~~~sh
sudo mkdir -m 700 /mnt/ir-evidence/CASE
sudo python3 /opt/ir/capture_process_memory.py inspect --pid VERIFIED_PID
sudo stat -c '%d' /mnt/ir-evidence/CASE
sudo df -h /mnt/ir-evidence/CASE
~~~

Inspect provides the executable hash, process identity including start ticks, readable bytes and excluded unaddressable mappings. Use the observed start ticks, hash and destination device number, not values from another incident.

~~~sh
sudo python3 /opt/ir/capture_process_memory.py capture \
  --pid VERIFIED_PID \
  --expected-start-ticks VERIFIED_START_TICKS \
  --expected-exe-sha256 VERIFIED_EXECUTABLE_SHA256 \
  --expected-output-device VERIFIED_DEVICE_NUMBER \
  --output /mnt/ir-evidence/CASE/process-new
printf 'CAPTURE_EXIT=%s\n' "$?"
~~~

**Expected output:** a new process-new directory containing capture.json, regions.jsonl, mapped region binaries and receipts. Review complete, selected_mappings_complete, excluded_unaddressable, holes and SHA-256 fields. Exit 2 can represent missing or excluded mappings; preserve partial evidence and never label it complete. An interruption may leave failure.json instead of a complete manifest. Retry only to a new path with reverified process identity. The collector does not send STOP/CONT or bypass ptrace policy.

The executable and whole-system context must also be preserved. If the verified PID still exists, copy the executable without executing it, to a **new** private evidence file; use a unique case directory and stop if that output already exists.

~~~sh
sudo sh -c 'umask 077; set -C; cat /proc/"$1"/exe > "$2" && chmod 400 "$2" && sha256sum "$2"' sh VERIFIED_PID /mnt/ir-evidence/CASE/encryptor.bin
~~~

Record the acquisition time, device, tool version, original executable identity and digest. Preserve /proc/iomem, actual swap information, mounts and acquisition receipts on independent evidence media. A live capture can alter memory state and can lack swapped, inaccessible or unmapped pages.

**Gate:** if root/ptrace access is denied, do not change kernel security settings or reboot. See the [physical capture guide](skills/dsm-ransomware-rescue/references/physical-memory.md) for other compatible acquisition options. Preserve the stopped process and existing evidence.

## 6. Transfer and preserve evidence

Use an approved secure transfer from independent evidence media to the isolated analysis workstation. Keep the original evidence separate and immutable. Do not publish it or put it under the Git checkout. If using removable media, coordinate safe handover without interrupting the live scene or detaching the NAS array. For remote transfer use an authenticated, restricted channel and verify the receiving storage.

**Clean Linux workstation:** example assumes evidence media has been safely acquired and mounted at /mnt/ir-evidence in an appropriate read-only manner. Confirm the mount and independent destination before copying.

~~~sh
umask 077
mkdir -p /analysis/copies /analysis/private /analysis/recovered
test ! -e /analysis/process-copy &&
  sudo cp -a /mnt/ir-evidence/CASE/process-new /analysis/process-copy
~~~

The authorized analyst needs read access to the working copy, not expanded permissions on original evidence. Compare every region with the recorded digests in capture.json and retain the original receipts; the extractor also validates digests of required regions. Generate independent SHA-256 manifests for source and working copy, for example:

~~~sh
sudo bash -o pipefail -c 'cd /mnt/ir-evidence/CASE/process-new && find . -type f -exec sha256sum {} + | LC_ALL=C sort' > /analysis/private/source.sha256
sudo bash -o pipefail -c 'cd /analysis/process-copy && find . -type f -exec sha256sum {} + | LC_ALL=C sort' > /analysis/private/copy.sha256
diff -u /analysis/private/source.sha256 /analysis/private/copy.sha256
~~~

Expected: both manifest commands succeed, and diff exits 0 with no differences. Review permission or read errors separately. Hash equivalence verifies transfer, not completeness of RAM acquisition. Record UTC times, identities, hashes and transfer method privately. If the copy is root-owned, and it is a verified dedicated working directory containing only the expected regular collector files/directories, grant the designated analyst ownership of the working copy only (not the original evidence):

~~~sh
sudo chown -hR "$(id -u):$(id -g)" /analysis/process-copy
~~~

Keep restrictive existing modes; do not make the evidence world-readable.

## 7. Set up the analysis workstation

**Clean Linux workstation only:** clone this fork into a working directory outside the evidence store. The reviewed upstream implementation is pinned below; the fork's current README and runbook remain on main. Review any later revision before use.

~~~sh
git clone https://github.com/IAmLegionVaal/Synology-C3RB3R-Recovery.git
cd Synology-C3RB3R-Recovery
git rev-parse HEAD
git switch --detach ef18b9980cccfe8326b16557c6b48933a80e0c99
python3 --version
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
PYTHONPATH=skills/dsm-ransomware-rescue/scripts:scripts \
  .venv/bin/python -m unittest discover -s tests -v
.venv/bin/python skills/dsm-ransomware-rescue/scripts/verify_backup.py --self-test
~~~

Expected: Python 3.11+ and successful tests/self-test. The retained requirements pin NumPy 2.3.5 and cryptography 50.0.2; availability and wheel compatibility depend on the workstation. Stop on dependency or test failures; do not silently alter pinned dependencies on the affected device.

All subsequent analysis commands assume the repository root and the same reviewed revision. Set the script directory:

~~~sh
SCRIPTS=skills/dsm-ransomware-rescue/scripts
~~~

## 8. Extract the session key

**Clean Linux workstation:** the extractor uses saved process mappings, not a live PID, and the sample-specific x86-64 profile. It is not a generic physical RAM scanner. Confirm the manifest executable digest matches the packed or unpacked hash in the profile and that the working copy is readable by the analyst.

~~~sh
.venv/bin/python "$SCRIPTS/recover_process_key.py" \
  --capture /analysis/process-copy \
  --profile skills/dsm-ransomware-rescue/assets/libgld-802ac85d.json \
  --output /analysis/private/candidate-01
~~~

The output directory must not already exist. Expected: candidate.json and a private master-candidate.bin of exactly 48 bytes (16-byte IV plus 32-byte AES key). Verify length without printing the material:

~~~sh
wc -c < /analysis/private/candidate-01/master-candidate.bin
~~~

Expected: 48. This is only a structural candidate. It is not verified until full-file decryption checks succeed. Do not print, upload or commit the key. A code signature mismatch, unsupported crypto mode, missing map, digest mismatch or hole overlapping required bytes is a stop condition. Do not edit the profile to guess addresses.

## 9. Inspect encrypted file copies

Prepare independent working copies of representative encrypted files on /analysis/copies using an approved evidence-copy procedure. Keep original ciphertext unchanged, and verify the source/copy digests. Choose multiple file sizes and formats, preferably with known same-version originals. For example, on the clean workstation after confirming an authorized read-only evidence mount, use a new destination in the private working directory:

~~~sh
umask 077
test ! -e /analysis/copies/example.tar.L0CK3D &&
  cp -- /mnt/ir-evidence/CASE/ciphertext/example.tar.L0CK3D /analysis/copies/example.tar.L0CK3D
sha256sum /mnt/ir-evidence/CASE/ciphertext/example.tar.L0CK3D /analysis/copies/example.tar.L0CK3D
~~~

Stop on copy errors or differing digests; do not overwrite an existing file. The source path is illustrative and must refer to already preserved evidence, not a writable production share.

~~~sh
.venv/bin/python "$SCRIPTS/inspect_footer.py" \
  --input-copy /analysis/copies/example.tar.L0CK3D
~~~

Expected: structured footer metadata, including the original size, marker, mode, partial parameter and encrypted ranges. The reviewed layout has a 588-byte footer at EOF. The inspector rejects unsupported modes and inconsistent lengths. It does not validate the key or prove that encryption finished.

Issue #14 documented a different marker from the reference incident. Record the observed eight hex digits for each group; matching markers do not prove shared keys. Never substitute another marker just to bypass a failed validation.

## 10. Decrypt a sample copy

**Clean workstation:** use a separate new output path on independent storage. If a known independent same-version original is available, calculate its SHA-256 first.

~~~sh
sha256sum /analysis/known-originals/example.tar
~~~

Enter the actual observed marker and known hash below. If no independent original exists, omit the entire expected-sha256 option and classify the output as a candidate.

~~~sh
.venv/bin/python "$SCRIPTS/decrypt_copy.py" \
  --copy-root /analysis/copies \
  --input-copy /analysis/copies/example.tar.L0CK3D \
  --master-file /analysis/private/candidate-01/master-candidate.bin \
  --expected-marker REVIEWED_8_HEX_DIGITS \
  --output /analysis/recovered/example.tar \
  --expected-sha256 KNOWN_ORIGINAL_SHA256
~~~

Expected: JSON receipt on success. Exit 1 means recovery refused or failed. Existing outputs are not overwritten. A failed historical hash comparison removes the newly created output; retain the encrypted input and failure record. Wrong IV material can still pass some structural checks, so a readable header or a matching footer nonce is not proof of recovery.

## 11. Scale and verify recovery

Validate the pilot before processing additional files. No blanket one-command whole-volume decrypt is provided: different sessions and unsupported or repeatedly encrypted files require separate handling.

~~~sh
sha256sum /analysis/recovered/example.tar /analysis/known-originals/example.tar
cmp /analysis/recovered/example.tar /analysis/known-originals/example.tar
.venv/bin/python "$SCRIPTS/verify_backup.py" /analysis/recovered/example.tar
~~~

Expected: equal full hashes and cmp exit 0 for an exact match. The backup verifier's checks depend on the file format; use complete archive validation, document/image decoding or isolated application restoration as applicable. A known-original digest is stronger than merely opening a file. Do not execute recovered programs or enable macros.

For inventory of working copies (not the live source during volatile preservation):

~~~sh
.venv/bin/python "$SCRIPTS/inventory.py" /analysis/copies > /analysis/private/inventory.jsonl
~~~

Review exit status and inventory errors. Group copies by reviewed marker/session, then repeat the step 10 command with the correct per-session key, a distinct new destination for each input and recorded verification status. Never automatically strip unsupported footers or overwrite existing outputs. Keep a private manifest of input digest, output digest, key/session reference (not actual key), command result, file format check, and exact/candidate/partial/failed classification. Count duplicate paths and hard links separately.

| Result | Report as |
| --- | --- |
| Full hash or byte match to known same-version original | Exact recovery of that file |
| Full format validation or isolated application restore | Validated at that level, not necessarily byte-identical |
| Verified mapped extents and covered checksums | Checked ranges only |
| Readable header/thumbnail or incomplete output | Candidate or partial |
| Error, unsupported layout or hash mismatch | Failed/unverified; preserve source |

## 12. Alternative recovery routes

### A. Whole-system memory or virtual DSM

If the process is gone but RAM may remain, preserve compatible whole-system memory and actual used swap promptly. AVML and LiME availability depend on architecture/kernel; their success on physical DSM is not universally established. Review the [physical-memory guide](skills/dsm-ransomware-rescue/references/physical-memory.md) before use. Do not force-load kernel modules, disable protections, drop caches or reboot to enable capture.

For a previously reviewed, compatible AVML v0.21.0 executable on the NAS and a new independent output:

~~~sh
/opt/ir/avml --help
/opt/ir/avml acquire --help
sudo /opt/ir/avml acquire /mnt/ir-evidence/CASE/ram-new.lime
printf 'ACQUIRE_EXIT=%s\n' "$?"
sudo sha256sum /mnt/ir-evidence/CASE/ram-new.lime
~~~

After secure transfer, inspect the uncompressed LiME file on the clean workstation with an unredacted saved RAM map:

~~~sh
.venv/bin/python "$SCRIPTS/inspect_lime.py" \
  --input-copy /analysis/copies/ram-new.lime \
  --iomem-copy /analysis/copies/iomem.txt \
  --sha256
~~~

Review coverage, overlaps, holes and acquisition errors. Omit iomem-copy only when unavailable and treat coverage as unverified. A passing structural check does not prove full memory or key presence. The QEMU extractor is not a LiME parser. For virtual DSM, follow the [trusted hypervisor memory workflow](skills/dsm-ransomware-rescue/references/containment-memory.md); never apply its address assumptions to arbitrary dumps.

### B. Btrfs recovery without a key

This is reconstruction from retained historical extents, not cryptographic decryption. First preserve the underlying disks, RAID/LVM/cache metadata and snapshots. A file-level ciphertext copy cannot preserve old extents. On a qualified offline clone with the correct storage stack, review [the pinned external Btrfs toolkit](https://github.com/crt106/c3rb3r-btrfs-recovery/tree/15798509b61b112704636154ba8132d60ff76599) and [integration cautions](skills/dsm-ransomware-rescue/references/btrfs-recovery.md). The external code is not bundled in this fork.

**Clean analysis host / properly assembled clone only:** retrieve and inspect the external tool, then inspect its documented CLI. Do not point these commands at an original or writable production pool.

~~~sh
git clone https://github.com/crt106/c3rb3r-btrfs-recovery.git
cd c3rb3r-btrfs-recovery
git switch --detach 15798509b61b112704636154ba8132d60ff76599
python3 skills/c3rb3r-btrfs-recovery/scripts/c3r_btrfs.py --help
~~~

After reviewing compatibility, verifying clone assembly and ensuring the relevant block device is correctly identified, begin with one representative encrypted file:

~~~sh
BTRFS_TOOL=skills/c3rb3r-btrfs-recovery/scripts/c3r_btrfs.py
sudo python3 "$BTRFS_TOOL" preflight /mnt/verified-clone/example.jpg.L0CK3D
sudo python3 "$BTRFS_TOOL" env /mnt/verified-clone/example.jpg.L0CK3D
sudo python3 "$BTRFS_TOOL" gens /mnt/verified-clone/example.jpg.L0CK3D
~~~

Review every required check, not just exit status. Derive and validate the actual attack generation threshold from the clone's metadata and known originals; there is no universal threshold.

~~~sh
sudo python3 "$BTRFS_TOOL" plan /mnt/verified-clone/example.jpg.L0CK3D --g VERIFIED_ATTACK_GENERATION
~~~

Do not proceed if mapping, provenance, device relationships, compression, striping or range formulas are unsupported or ambiguous. Follow the pinned external [workflow](https://github.com/crt106/c3rb3r-btrfs-recovery/blob/15798509b61b112704636154ba8132d60ff76599/skills/c3rb3r-btrfs-recovery/SKILL.md) for checksum checks and extraction only to independent output storage after the pilot passes. There is intentionally no generic raw-device extraction or RAID assembly command here: it requires the actual storage topology and a reviewed plan. Preserve mapping receipts and distinguish inferred extents from known-original matches.

Never run balance, defrag, discard/TRIM, btrfs check --repair, snapshot deletion or bulk writes on the original. Plain read-only mount options may still permit log replay; use a reviewed acquisition and no-log-replay plan. Freed, overwritten or discarded data may not be recoverable. ext4/ZFS require other methods.

### C. Upstream public candidate

The original developer authorized publication of one incident-specific 48-byte candidate. It is retained as upstream public material, not the fork owner's key. No cross-victim success has been established. If authorized, test only on independent copies and with the actual footer marker and unchanged validation safeguards; follow [key-sharing.md](docs/key-sharing.md). Do not let this low-confidence test delay memory preservation.

## 13. Troubleshooting and stop conditions

| Symptom | What to do |
| --- | --- |
| SSH fingerprint mismatch / management channel uncertain | Stop and verify console identity; do not weaken SSH checks. |
| No matching process | Do not start malware; preserve current RAM/swap if viable and assess snapshots/Btrfs. |
| Threads in D | Not fully suspended; preserve identity, investigate safely and escalate. |
| Permission denied reading process memory | Record denial, use a compatible reviewed route; no ptrace/lockdown bypass. |
| OverflowError on vsyscall | Issue #14 fix is in the reviewed collector; check revision and recorded excluded_unaddressable ranges. |
| Capture exit 2 or missing capture.json | Preserve receipts and partial capture; do not claim completeness. |
| Code signature / executable profile mismatch | Unsupported sample/layout; do not guess addresses or disable validation. |
| Expected incident footer is not at EOF | Inspect independent copy; check marker, size and layout; do not trim data. |
| Marker differs | A session-specific marker can be valid; use observed reviewed marker only. |
| Key record / digest mismatch | Stop that pilot; retain source and receipt; check correct session and same-version original. |
| Btrfs preflight FAIL or missing mapping checks | Stop; do not force raw-device access or infer a generation threshold. |
| Recovered file opens but hash differs | Candidate or failed exact comparison, not complete verified recovery. |
| Dependency or unit-test failure | Stop on the clean host; diagnose version compatibility before attempting recovery. |

## 14. Rebuild and secure the NAS

After evidence preservation and recovery acceptance: rebuild from trusted software, patch the verified entry point, restrict external administration, rotate credentials/tokens and sessions from a clean system, restore validated data, confirm offline/immutable backup and test restores. Investigate possible exfiltration separately. Recovery does not establish that the compromised NAS is trustworthy.

Keep all evidence outside Git, including keys, memory maps, executables, client filenames, credentials and recovery output. Do not submit private samples or captures to public scanners. Review authorization, incident reporting obligations and publication separately. The public fork contains historical upstream material only; no new private recovery artifacts are authorized for publication.

## 15. File reference and attribution

| File / directory | Purpose |
| --- | --- |
| [RECOVERY-RUNBOOK.md](RECOVERY-RUNBOOK.md) | Additional containment, verification and recovery notes |
| [OUR-RECOVERY.md](OUR-RECOVERY.md) | Owner-confirmed case status and limitations |
| [ATTRIBUTION.md](ATTRIBUTION.md) | Source pins, fork licensing and third-party attribution |
| [docs/tool-usage.md](docs/tool-usage.md) | Upstream environment setup, footer inspection, decryption and LiME checks |
| [physical-memory.md](skills/dsm-ransomware-rescue/references/physical-memory.md) | Detailed physical DSM memory acquisition and edge cases |
| [btrfs-recovery.md](skills/dsm-ransomware-rescue/references/btrfs-recovery.md) | Filesystem fallback and compatibility limits |
| [capture_process_memory.py](skills/dsm-ransomware-rescue/scripts/capture_process_memory.py) | Capture saved process mappings |
| [recover_process_key.py](skills/dsm-ransomware-rescue/scripts/recover_process_key.py) | Extract a compatible candidate from captured process mappings |
| [libgld-802ac85d.json](skills/dsm-ransomware-rescue/assets/libgld-802ac85d.json) | Sample-specific profile |
| [inspect_footer.py](skills/dsm-ransomware-rescue/scripts/inspect_footer.py) | Inspect ciphertext metadata |
| [decrypt_copy.py](skills/dsm-ransomware-rescue/scripts/decrypt_copy.py) | Decrypt independent copies with no-overwrite safeguards |
| [file_layout.py](skills/dsm-ransomware-rescue/scripts/file_layout.py) | Shared encrypted-file format parser |
| [verify_backup.py](skills/dsm-ransomware-rescue/scripts/verify_backup.py) | Backup/format checks |
| [inspect_lime.py](skills/dsm-ransomware-rescue/scripts/inspect_lime.py) | Validate LiME structure and optional coverage |
| [capture_qemu_ram.py](skills/dsm-ransomware-rescue/scripts/capture_qemu_ram.py), [recover_ram_keys.py](skills/dsm-ransomware-rescue/scripts/recover_ram_keys.py) | Specific reviewed QEMU capture/key path |
| [inventory.py](skills/dsm-ransomware-rescue/scripts/inventory.py), [scan_indicators.py](skills/dsm-ransomware-rescue/scripts/scan_indicators.py), [seal_evidence.py](skills/dsm-ransomware-rescue/scripts/seal_evidence.py) | Inventory, triage and evidence records |
| [tests/](tests/) | Existing upstream regression tests |
| [requirements.txt](requirements.txt) | Pinned analysis dependencies |
| [Original upstream incident report](docs/incident-report.md), [community findings](docs/community-findings.md) | Public reports and evidence limits |

**Review status:** this consolidated English manual cross-references the pinned upstream scripts and documented command interfaces. It is not a newly executed physical-NAS test, a full code audit or a record that every step was performed in the owner's successful incident. No production operation is authorized by this README alone. The upstream main toolkit has no explicit general redistribution license; the GitHub fork and authorship are preserved, and the external MIT-licensed Btrfs toolkit remains separately linked.

---

## Retained upstream README

The following is the original upstream README at ef18b9980cccfe8326b16557c6b48933a80e0c99; first-person claims below refer to upstream.

# C3RB3R / .L0CK3D ransomware rescue

English | [简体中文](README_CN.md)

**NAS files renamed to `.L0CK3D`, with `read-me3.txt` appearing in folders? Preserve the scene first. Recovery may still be possible.**

This repository helps you or your AI assistant stop further damage, save memory, find recovery keys and restore copies. There are successful [PVE](docs/incident-report.md) and [community physical DSM](https://github.com/soimy/c3rb3r-rescue/issues/14) cases. When no key can be found, some Btrfs files may still be recovered from old data blocks. **What survives depends on your system; there is no universal key.**

> **Do not reboot, power off, upgrade, reinstall or `kill -9` the encryptor first.** Its memory may still hold recovery material. Do not delete ciphertext, snapshots or the recycle bin to free space, and do not write recovered files back to the affected storage pool.

## What to do immediately

1. **Stop encryption while preserving the process.** Identify the malicious process before using `sudo kill -STOP PID`, replacing `PID` with its verified process ID. Check that every thread is `T`; `D` means waiting for I/O, not successfully stopped. Names can change: do not suspend or kill processes in bulk based on a name alone.
2. **Contain access and synchronization.** Block NAS access to the Internet and other devices, checking both IPv4 and IPv6. Pause cloud and shared-folder synchronization to limit propagation. For remote work, first preserve a trusted console or restricted SSH connection so you retain access.
3. **Save memory and the executable promptly.** Do not wait for a full inventory or vulnerability attribution. Use independent storage with enough space; verify the mount before writing. Keep large dumps out of `/tmp` and the affected data volume. Choose a capture route below.
4. **Test a few independent ciphertext copies.** Look for intact copies of the same versions on computers, phones, in email or Git clones. Compare full SHA-256 digests or every byte before expanding recovery. Keep the original ciphertext throughout.
5. **Restore service in a clean environment.** Recovering data does not make the compromised NAS trustworthy. Follow recovery with rebuilding, credential replacement and remediation of the entry point.

If you are unfamiliar with SSH or processes, give this page to an administrator or AI assistant using the prompt below. Do not reboot the affected system to prepare tools.

## Choose your recovery route

| Your situation | Next step |
|---|---|
| **DSM runs in PVE and is still powered on** | Preserve guest memory from the trusted host, then search offline. See [containment and PVE memory](skills/dsm-ransomware-rescue/references/containment-memory.md) (Chinese). |
| **Physical DSM, encryptor still alive** | Stop and verify all threads, save process memory first, then assess whole-system capture. Follow the [physical-machine guide](skills/dsm-ransomware-rescue/references/physical-memory.md). |
| **Process gone, machine not rebooted** | Promptly preserve available RAM and actually used swap. Do not assume the key survives. Also check snapshots, other copies and the Btrfs route below. |
| **No usable key, data volume is Btrfs** | Preserve existing snapshots and assess whether surviving file ranges still reference older data blocks. See [Btrfs recovery without keys](skills/dsm-ransomware-rescue/references/btrfs-recovery.md). |
| **Already powered off or rebooted** | Restarting cannot recover the previous process memory. Preserve disks, existing dumps, snapshots and other copies; Btrfs recovery still needs assessment. |

**“Never rebooted” does not mean “the key is still present”; “process exited” does not mean “all data is lost.”** Community reports include successes and searches with no key found. See [cases and verification limits](docs/community-findings.md).

## Why recovery can work

The analyzed program generates encryption material for each file, protects it with a **session key**, and stores the protected record at the end of the file. The session key may remain in the encryptor's memory. A matching key can unlock those records and allow file recovery without obtaining the attacker's private key.

```mermaid
flowchart LR
    A[Save memory] --> B[Extract this session's key]
    B --> C[Unlock file footer records]
    C --> D[Recover copies and verify full contents]
```

A separate route needs no key: **Btrfs copy-on-write may retain data blocks from before the overwrite**. If untouched parts of a file still reference those blocks, reconstruction may be possible. Actual extent mappings, snapshots and subsequent writes determine whether this works; a Btrfs or NoCOW label alone is insufficient. See [crt106's explanation](https://github.com/crt106/c3rb3r-btrfs-recovery/blob/b831f3a0f718677b889f2998ff09a0b925baa56b/skills/c3rb3r-btrfs-recovery/references/principles.md) and [our verification limits](skills/dsm-ransomware-rescue/references/btrfs-recovery.md).

## Has it worked for anyone?

- **This repository's PVE case:** a key recovered from memory restored an approximately 49 GiB GitLab weekly backup that matched its historical digest. An isolated restore recovered **80 projects**.
- **[Benjamin-zlt's physical-machine case](https://github.com/Benjamin-zlt/c3rb3r-baremetal-rescue/blob/906e81293153341f162ee1f176722d93ba1d8358/docs/case-report.md):** the author reports recovering about 84,500 files and checking a sample against known originals, using that machine's own key.
- **[Community Btrfs tools](https://github.com/crt106/c3rb3r-btrfs-recovery):** an alternative that reconstructs files from older blocks without a key. Verification varies between reports; file counts do not mean every file was compared byte for byte.

These tools target an analyzed sample and format. [Other victims' reports](https://github.com/soimy/c3rb3r-rescue/issues/14) have prompted physical-machine capture fixes and support for explicit session markers, but always test a few copies first. The repository also publishes [one recovery candidate from our case](docs/key-sharing.md); there is currently no evidence that it decrypts another victim's files.

## A prompt for your AI assistant

> Read this repository's README and skills/dsm-ransomware-rescue/SKILL.md. Help me respond to a suspected C3RB3R / .L0CK3D incident. First establish the machine type, reboot history, encryptor state, management channel and independent destination storage. Within existing authorization, contain further damage and prioritize memory and executable preservation; do not kill a stopped encryptor. Validate candidate keys and full files on independent copies first. If no key is available, assess snapshots and Btrfs old-block recovery. Do not automatically reboot, execute malware or write to the affected volume. Clearly distinguish verified results from candidates.

Add your system version, physical/virtual setup, discovery time, reboot history and available backups. **Do not publish passwords, memory dumps, keys or business files.**

## When you need commands or deeper detail

| Task | Guide |
|---|---|
| Capture physical-machine memory; inspect LiME dumps | [Physical-machine guide](skills/dsm-ransomware-rescue/references/physical-memory.md) |
| Assess Btrfs recovery without a key | [Conditions, workflow and verification](skills/dsm-ransomware-rescue/references/btrfs-recovery.md) |
| Set up analysis tools, inspect footers, decrypt copies | [Tool usage and maintenance](docs/tool-usage.md) |
| Understand community successes, failures and scope | [Community findings](docs/community-findings.md) |
| Understand key reuse | [Key hierarchy and public candidate](docs/key-sharing.md) |
| Study algorithms, memory addresses and repeated encryption | [Reverse engineering and decryption](skills/dsm-ransomware-rescue/references/reverse-decrypt.md) (Chinese) |
| Inventory files or restore GitLab | [Inventory and verification](skills/dsm-ransomware-rescue/references/inventory-verify.md) · [Isolated restore](skills/dsm-ransomware-rescue/references/gitlab-restore.md) (Chinese) |
| Read this incident's forensic records | [Incident report](docs/incident-report.md) · [Attack path](docs/attack-path.md) · [Evidence sealing](docs/evidence-seal.md) |
| Check tests and tool limitations | [Tool validation](docs/toolkit-validation.md) · [AI skill](skills/dsm-ransomware-rescue/SKILL.md) (Chinese) |
| Ask for help or contribute sanitized results | [Issues](https://github.com/soimy/c3rb3r-rescue/issues) |
