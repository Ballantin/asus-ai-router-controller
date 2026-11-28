# Project roadmap

This roadmap describes the intended development direction. Future milestones are provisional, not release-date commitments.

| Version | Objective | Status |
|---|---|---|
| v0.1.0 | Initial proof of concept | Complete |
| v0.2.0 | Autonomous SNAT reconciliation | Complete |
| v0.3.0 | Externalised SNAT configuration | Complete (experimental, hardware-tested scope) |
| v0.4.0 | Configurable DNAT management | Released, PPPoE hardware-tested |
| v0.4.5 | DHCP WAN and routed additional IPv4 addresses | Planned |
| v0.5.0 | Telemetry, monitoring and read-only web dashboard | Planned |
| v0.6.0 | Secure web-based configuration management | Planned |
| v0.7.0 | Advanced web administration and diagnostics | Planned |

## Completed milestones

- **v0.1.0:** establish the feasibility of custom NAT with native hardware offloading.
- **v0.2.0:** dedicated managed SNAT chain, transactional reconciliation, restricted SSH orchestration and automatic drift recovery.
- **v0.3.0:** self-documenting external configuration, ordered SNAT rules, strict validation, regression tests, CI and hardware acceptance for primary-WAN-address SNAT.

- **v0.4.0:** source-aware DNAT, native conflict handling, selective withdrawal and recovery, and PPPoE hardware acceptance.

See [changelog](CHANGELOG.md) and [acceptance results](docs/acceptance-tests.md).

## Planned milestones

### v0.4.5 — DHCP WAN and routed IPv4

- Verify DHCP WAN discovery and primary-address NAT against an active connection.
- Confirm upstream routing and test SNAT and DNAT for additional public IPv4 addresses.
- Repeat recovery, rollback and offload checks for the new WAN setup.

### v0.5.0 — Telemetry, monitoring and read-only web dashboard

- Structured reconciliation status and error reporting.
- Investigate metrics for WAN state, drift, reconciliation and recovery.
- Investigate hardware acceleration visibility and integration with external monitoring systems.
- Document operational behaviour and monitoring setup.
- Introduce an optional read-only web dashboard in a separate AI-board container, displaying WAN state, operating mode, configured rules, reconciliation status and appropriately sanitized diagnostics.
- Establish authenticated, LAN-restricted management access, HTTPS, a least-privilege read-only router interface and security tests before exposing any configuration write operations.
- Keep the existing scheduler independent; dashboard failure must not interrupt reconciliation.

### v0.6.0 — Secure web-based configuration management

- Add editors for general settings, SNAT and DNAT, with contextual help consistent with the self-documenting configuration standard.
- Support rule ordering, enable/disable, duplication, import/export, validation, expanded rule previews and configuration diffs.
- Reuse authoritative router-side parsing, destination safety and native conflict checks. Clearly distinguish validation from successful application and reconciliation.
- Design a narrowly scoped authenticated configuration API over restricted SSH; never grant the web service unrestricted shell access or direct firewall mutation.
- Require explicit confirmation for ENFORCE and Force, protect against CSRF and unauthorized changes, and use revision checks, coordinated configuration updates and recoverable backups to prevent lost updates or partial configuration changes. Establish the transaction and rollback design before enabling writes.

### v0.7.0 — Advanced web administration and diagnostics

- Explore configuration revision history, audited changes, backup restoration and enhanced troubleshooting.
- Extend monitoring and diagnostic views, including effective managed rules and hardware acceleration visibility where verified.
- Evaluate usability, deployment compatibility and resource consumption on supported AI-board hardware.

### Web management design principles

The web interface is optional. Existing configuration files remain the source of truth and manual administration remains supported. The UI is outside the packet-processing path; preserve stock firmware, native firewall coexistence, hardware acceleration and independent reconciliation. No WAN exposure by default, no arbitrary command execution, no Docker socket access and no weakened router validation. Separate read and write privileges and protect credentials, sessions and operational data. Threat modelling, regression/security checks and hardware acceptance are required before deployment. A lightweight Python backend with server-rendered HTML/HTMX is a candidate, not a committed technology choice. Update the Wiki, configuration references and release documentation with each applicable milestone. Milestone numbering and scope remain provisional; no delivery dates are committed.

## Outstanding hardware validation

These items are separate from the completed PPPoE acceptance scope:

- Additional public IPv4 address routing and translation.
- DHCP WAN discovery and compatibility.
- Full router reboot and offline startup persistence.
- Maximum achievable throughput under realistic traffic.

Hardware results apply to the tested firmware, WAN setup and sampled flows.

## Development principles

Retain stock firmware and native hardware-accelerated forwarding; preserve unmanaged ASUS firewall rules; keep configuration self-documenting; never commit private deployment data. Develop in version-specific branches, run automated regression tests, and merge only after acceptance testing and review. Keep known limitations explicit.
