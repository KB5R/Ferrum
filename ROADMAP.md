# Ferrum roadmap

[Project overview](README.md)

**Current focus** · [M0](#m0) · Test one Linux root filesystem archive on two disk layouts. All milestones are planned. Versions indicate scope, with no release dates set.

| Milestone | Target | What it will demonstrate |
| --- | --- | --- |
| [M0](#m0) | Experiment | Boot the same OS build with and without a separate `/var`. |
| [M1](#m1) | v0.1.0 | Install from a local profile after reviewing the disk plan. |
| [M2](#m2) | v0.2.0 | Enroll a server and approve its installation remotely. |
| [M3](#m3) | v0.3.0 | Boot from a degraded RAID 1 mirror and configure bonds and VLANs. |
| [M4](#m4) | v0.4.0 | Verify specific OS releases and physical server models. |
| [M5](#m5) | v0.5.0 | Manage batch deployments and retry individual hosts. |

<a name="m0"></a>

## M0 — Prove the installation path

Use QEMU/KVM, OVMF, a stock live environment and disposable virtual disks. A local script and a small HTTPS image server are enough. Keep production disks and host block devices out of the test environment.

- [ ] Prepare a generalized root filesystem archive for x86-64 Linux. Exclude machine-specific state and document how to rebuild it.
- [ ] Download the archive to temporary storage in the live environment. Verify it against a trusted digest before writing to the target disk.
- [ ] Test two GPT layouts with a FAT32 EFI system partition and an ext4 root filesystem. Give the second layout a separate ext4 volume for `/var`.
- [ ] Mount all target filesystems before extraction. Preserve ownership, ACLs, extended attributes and file capabilities.
- [ ] Generate UUID-based mount entries, configure static networking and rebuild initramfs for the installed kernel. Install the UEFI bootloader.
- [ ] Detach the ISO and cold boot. Record the serial console log, mounted filesystems, network state and SSH result.

**Acceptance tests**

- Run two fresh installations per layout using the same archive digest. All four must cold boot without the ISO and accept SSH connections at the configured address.
- Check a known file under `/var` after each boot. Its contents must match the archive. Its filesystem must be the root volume on the first layout and the separate volume on the second.
- Repeat with a corrupt archive. The installer must reject it and leave the target disk checksum unchanged.

**Implementation decision** — Compare a small scripted installer with Curtin on the same fixtures. Record compatibility with the test image, required hooks, packaging and maintenance costs before choosing the storage engine.

<a name="m1"></a>

## M1 — Standalone deployment

- [ ] Package a Go agent in a live ISO. Accept a local deployment profile and an HTTPS image URL.
- [ ] Define a versioned storage profile for GPT, EFI, ext4 and LVM. Resolve devices by stable identifiers and reject ambiguous matches.
- [ ] Produce a read-only plan showing target disks, existing signatures, mount points, calculated sizes and proposed writes.
- [ ] Require explicit approval tied to the plan. Recheck device identity immediately before writing. Exclude boot media and reject unknown storage topologies.
- [ ] Validate signed image metadata and available capacity. Keep installation logs accessible after failure.

**Pass when** one automated test deploys to a blank VM and verifies SSH without the ISO. Negative tests cover a missing disk, duplicate identifiers, insufficient space, changed inventory and an invalid signature. Compare disk contents before and after each rejection.

<a name="m2"></a>

## M2 — Remote deployment

- [ ] Add a console UI for static networking, endpoint selection and connection diagnostics.
- [ ] Implement outbound HTTPS enrollment with a trusted CA, one-time credentials and operator approval.
- [ ] Add a Go management service and CLI for inventory, plans, approval, progress and logs.
- [ ] Persist job IDs and state across reconnects. Require a reviewed recovery plan after an interrupted destructive step.

**Pass when** two VMs register without DHCP or PXE. Approving one installs only that VM. Dropping the connection and replaying the job never repeats a disk wipe.

<a name="m3"></a>

## M3 — Storage and network profiles

- [ ] Add software RAID 1, LVM on RAID and an EFI partition on each boot disk. Test bootloader synchronization after updates.
- [ ] Add VLAN and bond profiles. Match NICs by MAC address and verify Netplan availability before selecting it for a target image.
- [ ] Exercise SATA, VirtIO and NVMe devices with reordered disks and an unrelated data disk.

**Pass when** the installed system boots with either mirror member removed in independent tests, including after a kernel update. Verify connectivity with both VLAN and bond profiles. Confirm that the unrelated disk checksum stays unchanged.

<a name="m4"></a>

## M4 — Linux image and hardware qualification

- [ ] Document image metadata, trust requirements and boot hooks for each image.
- [ ] Qualify one Linux image at a time and record its exact build. Check redistribution and deployment conditions before publishing any images.
- [ ] Run physical trials on available YADRO and Aquarius models. Record controller, NIC, firmware, kernel and boot mode for each result.

**Pass when** every advertised combination has evidence of installation, cold boot, network access and a successful reboot after a kernel update. Track VM results separately from hardware results.

<a name="m5"></a>

## M5 — Team workflow

- [ ] Build a web interface for inventory, storage previews, profile editing and installation logs.
- [ ] Add role-based access, audit history, bounded batch deployment and per-host failure reporting.
- [ ] Export verified hosts for Ansible acceptance checks. Document disconnected installation and recovery.

**Pass when** an operator can deploy a mixed batch, inspect a failed host and retry only that host. A read-only user cannot approve a deployment.

## Before 1.0

Publish the tested support matrix, reproducible lab instructions, signed release artifacts, upgrade procedures and recovery guidance. Measure hands-on operator time against a manual installation on the same hardware.
