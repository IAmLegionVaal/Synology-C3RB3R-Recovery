# Attribution and source review

Reviewed 2026-12-01.

## Main toolkit

This repository is a GitHub fork of [soimy/c3rb3r-rescue](https://github.com/soimy/c3rb3r-rescue), preserving upstream authorship and commit history. Initial upstream commit: [ef18b9980cccfe8326b16557c6b48933a80e0c99](https://github.com/soimy/c3rb3r-rescue/commit/ef18b9980cccfe8326b16557c6b48933a80e0c99).

The inspected tree contains no LICENSE/COPYING file, the README declares no redistribution license, and GitHub metadata reports license=null with allow_forking=true. No general redistribution license is inferred. GitHub documents the right to view/fork public repositories within its service in [Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository). This is an attributable GitHub fork, not an independently republished or relicensed toolkit. No blanket MIT license has been applied to upstream work.

Upstream source, tests and documentation remain attributed to soimy and contributors. References to "our case" or similar wording inside retained upstream files refer to their authors, not this fork's owner. The upstream public recovery candidate is inherited public material; it is not a universal key or this owner's key.

## Issue #14

[Samhot's issue #14](https://github.com/soimy/c3rb3r-rescue/issues/14), opened 2026-10-29, reports physical DS920+ process-memory recovery on DSM 7.2.2-72806. The report describes two outputs matching originals and one readable PDF without an original comparison. AVML command completion was reported without verified coverage. It identified an unaddressable vsyscall mapping and a different session footer marker. The pinned main toolkit documents explicit exclusions and an expected-marker option.

These are community-reported results, not independent validation or this owner's incident details. Do not promote them into a compatibility guarantee. Issue content is mutable and was reviewed on the date above.

## Btrfs fallback

[crt106/c3rb3r-btrfs-recovery](https://github.com/crt106/c3rb3r-btrfs-recovery), pinned to [15798509b61b112704636154ba8132d60ff76599](https://github.com/crt106/c3rb3r-btrfs-recovery/tree/15798509b61b112704636154ba8132d60ff76599), carries an [MIT license, copyright 2026 crt106](https://github.com/crt106/c3rb3r-btrfs-recovery/blob/15798509b61b112704636154ba8132d60ff76599/LICENSE). Copies or substantial portions must retain its copyright and permission notice. This fork links to that implementation; it does not vendor its code. Check third-party components separately before adding any.

The main toolkit's Btrfs integration review cites an earlier revision, b831f3a0f718677b889f2998ff09a0b925baa56b. The current fallback pin and compatibility notes were inspected; its full implementation was not independently audited or executed against an affected disk.

## This fork's additions

RECOVERY-RUNBOOK.md, OUR-RECOVERY.md, this attribution note and the introductory README banner are new companion documentation. They distinguish owner-confirmed facts from public research and unverified procedures. No incident artifacts or new keys are added. A future license for original additions must state its scope explicitly and cannot grant rights over upstream material.
