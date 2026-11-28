# Development handover

Read PROJECT_STATUS.md, [DEVELOPMENT_PRINCIPLES.md](DEVELOPMENT_PRINCIPLES.md), DECISIONS.md, v0.4.0-design.md, installation.md, acceptance-tests.md, ROADMAP.md and CHANGELOG.md. Verify branch heads and latest CI before editing. Do not assume a passing mock proves firmware behaviour.

Code map: router/nat-controller.sh orchestrates; nat-config.awk parses; wan-check.sh validates primary WAN; dnat-validate.sh validates destinations; dnat-conflicts.awk analyses native NAT; tests/test-config.sh, test-reconcile.py, mock-router.py, test-dnat-validate.py and test-dnat-conflicts.py provide regressions. AI board Docker scheduler v0.1.0 remains unchanged.

Firmware baseline: GT-BE19000AI stock Asuswrt, Linux 4.19.294, aarch64, BusyBox 1.24.1, iptables 1.4.12.2. --test --noflush supported, -w unavailable; do not assume full GNU utilities or all extensions. Comment-match dry-run was not proof of kernel commit support. Scheduler 30-second sleep, 15-second SSH timeout. Main router has flock, awk, sed, cmp, sha256sum, logger; no git/mktemp/diff/timeout assumed.

v0.4.0 has shipped. After the security workstream merges, base v0.4.5 on updated main so mandatory CI checks are retained; confirm DHCP service and additional-address routing before starting. If branching from the release tag instead, incorporate security changes before PR. Confirm base with owner. The release checkpoint and CI are recorded in [Project status](../PROJECT_STATUS.md). Follow the [migration and rollback runbook](v0.4.0-migration.md) and [hardware acceptance plan](acceptance-tests.md#v040-hardware-acceptance-plan) after approval. Use synthetic documentation addresses and retain operational evidence privately. Record the exact firmware, pinned candidate and outcome. Release merge requires separate approval.

Security workstream: read security-assurance.md and PROJECT_STATUS.md. Required checks: regression, source-quality, static-security, secrets, container-vulnerabilities. SARIF upload is push/schedule/manual only. Review thresholds and exceptions before changing CI; no bypass or production deployment. Verify current branch and CI logs before PR or merge.

## Release documentation checklist

- [ ] Review the [Wiki](https://github.com/Ballantin/asus-ai-router-controller/wiki) for changes
  in hardware support, installation, configuration, administration and
  upgrade or rollback procedures.
- [ ] Check affected pages against the release candidate and hardware
  acceptance evidence. Verify version notes, pinned source links,
  rendered formatting and sidebar navigation. Use synthetic examples
  and keep deployment evidence private.
- [ ] After the release tag is published, verify the live Wiki, README
  links and release references. Record the Wiki page links or revision
  in the release handover. If the release needs no Wiki edits, record
  that the comparison was completed.

## Accepted security baseline (2026-11-27)

Use current main, verify its head and CI, and read the current policy section of security-assurance.md before changing scanners. Implementation baseline c8131b0 passed final post-merge regression/security/managed analysis/dependency graph. Owner confirmed all 11 Dependabot alerts Fixed, zero open. Semgrep removed; router-policy.py and its independent fixtures are mandatory, with residual registry coverage gap recorded. Preserve all five required check names, SHA pins, least-privilege publication and exception boundaries. Only deferred Alpine PR #7 open at checkpoint. Documentation-only closure does not authorize a release or production deployment. v0.4.5 should inherit the security-hardened main after owner confirms branch base and ISP activation.
