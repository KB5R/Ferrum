![Ferrum — Bare Metal OS Deployment](docs/assets/ferrum.png)

# Ferrum

**Design stage** · [Prototype plan](ROADMAP.md#m0) · [Roadmap](ROADMAP.md) · [Apache 2.0](LICENSE)

Ferrum is a planned tool for installing Linux on physical servers without PXE or DHCP. Boot a live ISO, configure a static IP address and connect to the management service over HTTPS. From there, you’ll be able to review the disk layout and approve the installation without keeping the remote console open.

There’s no installable release yet. The first experiment will test whether a single Linux root filesystem archive can boot on two different disk layouts in disposable VMs.

## One image, different disk layouts

A database server and a Kubernetes worker might run the same Linux build but need space in different places. Ferrum will keep the OS image, storage layout and network settings separate.

| Input | Database server | Kubernetes worker |
| --- | --- | --- |
| Root filesystem archive | Same Linux build | Same Linux build |
| Storage profile | Dedicated volume for PostgreSQL data | Dedicated volume for container images |
| Network profile | Static address on a bond | Static address on a VLAN |

The agent will mount each target filesystem before extracting the archive. Files under a separate mount point will land on that volume. Changing a volume size should require only a profile edit and a new deployment plan.

## Planned operator workflow

The [standalone agent](ROADMAP.md#m1) will read a local profile. [Remote deployment](ROADMAP.md#m2) will add enrollment and central approval. [Advanced profiles](ROADMAP.md#m3) will add the bonds and VLANs shown above.

1. **Boot the live ISO.** Use local media or a remote console. Select a network interface and enter a static address, gateway and management endpoint.
2. **Enroll the server.** The agent connects over HTTPS and reports its disks, network interfaces and boot mode. The operator verifies the machine’s identity.
3. **Review the plan.** Select an image and profiles. Check disk identifiers, existing data, proposed partitions and every destructive operation.
4. **Approve one deployment.** The agent verifies the image and rechecks the selected disks before writing. If the inventory has changed, it stops for a new review.
5. **Verify the first boot.** The server boots from local storage. Check SSH connectivity, mounts and network settings before handing it to configuration management.

## Scope

- **Hardware** — Start with x86-64 UEFI. Hardware RAID must already present a logical disk to Linux. Software RAID is a later milestone.
- **Networking** — HTTPS with certificate verification is the default design. Plain HTTP is reserved for explicitly configured, isolated tests.
- **Operating systems** — Ferrum targets Linux. Each image needs its own boot and upgrade tests.
- **Automation** — Manual ISO boot is part of the initial workflow. A vendor-specific BMC API is optional.

## Development

See the [roadmap](ROADMAP.md) for acceptance tests and the [hardware qualification plan](ROADMAP.md#m4) for the evidence needed to list a supported configuration.

To contribute a hardware test case, describe the boot mode, storage controller, disk layout, NIC and OS version. Remove serial numbers, credentials and internal addresses before posting.

## License

Ferrum is licensed under the [Apache License 2.0](LICENSE). Third-party software and OS images retain their own licenses.
