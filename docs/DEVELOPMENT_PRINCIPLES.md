# Development principles

## Self-documenting configuration

Configuration is part of the administrator-facing interface, not merely
an input to a parser. Every shipped configuration template, example and
operator-editable deployment manifest must be readable and self-contained.

- Use a component name, applicable version and purpose at the top.
  Distinguish controller version from scheduler version; do not label
  released examples as development builds.
- Organise comments into named, numbered sections, with consistent
  separators, blank lines between topics and readable indentation.
  Prefer concise paragraphs and field-by-field explanations over
  uninterrupted comment walls. Keep lines near 72–80 columns where
  practical; do not wrap machine-readable records.
- Document every operator-facing key or field: meaning, required/optional
  status, allowed values, units, default (or explicitly no default),
  format, limits, dependencies and validation. Distinguish example
  values from actual defaults. For rule records, state that every
  field is mandatory and explain each field separately.
- Explain interactions, precedence, failure behaviour, security
  boundaries, safe deployment/update procedure and known limitations
  where relevant. Put warnings next to the setting they concern.
- Provide labelled, realistic examples using synthetic addresses and
  identifiers. Default NAT examples to disabled and general mode to
  AUDIT. Never embed private topology, credentials or operational logs.
- Explain Compose operator settings and security invariants; distinguish
  supported settings from implementation details. Do not change shell
  block-scalar contents merely to annotate YAML.
- Treat parser, schema, defaults, examples and documentation as one
  change contract. Update annotations in the same PR as any relevant
  behaviour change, and review rendered/plain-text readability before
  merge. External guides may expand the rationale but must not be
  necessary to interpret the settings safely.
- For comment-only edits, verify effective records and normalized
  manifest semantics remain unchanged. For DNAT metadata, source-line
  numbers may move; canonical rules and Force values must not. Retain
  mandatory regression/security checks and separate hardware acceptance
  for behavioural changes. No direct production edits as part of a
  documentation cleanup.

This standard applies to new files and all future revisions, including
v0.4.5 and subsequent releases. Configuration readability is a PR review
criterion, not an optional cleanup after implementation.

## Wiki maintenance

The [project Wiki](https://github.com/Ballantin/asus-ai-router-controller/wiki) is the user and administrator guide. The repository documentation and shipped
configuration files are the authoritative technical reference for each
release. Pin links for release-specific behaviour to the applicable tag
or commit and identify any guidance that applies to development builds.

- Review affected Wiki pages when changing user-facing behaviour,
  requirements, supported hardware, configuration, installation,
  troubleshooting or upgrade procedures. Prepare corresponding updates
  in the same workstream and record their status in the PR.
- Use descriptive headings, consistent navigation and a visible version
  applicability note on each page. Link to the source for exact behaviour
  and identify hardware-tested scope and outstanding validation.
- Before publishing, check technical accuracy against the applicable
  source, review rendered examples and navigation, and confirm that all
  examples use synthetic deployment details. Keep credentials, topology
  and raw operational evidence out of the public Wiki.
- Follow the [release documentation checklist](HANDOVER.md#release-documentation-checklist)
  when shipping a release. Standalone Wiki maintenance can be published
  independently of a controller release.
