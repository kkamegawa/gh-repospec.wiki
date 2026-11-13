# Schema v2 and personal issue settings

[日本語](https://github.com/kkamegawa/gh-repospec/wiki/schema-v2-personal-issue-settings_ja)

Tracking [#57](https://github.com/kkamegawa/gh-repospec/issues/57) · [#58](https://github.com/kkamegawa/gh-repospec/issues/58) · [#59](https://github.com/kkamegawa/gh-repospec/issues/59) · [#60](https://github.com/kkamegawa/gh-repospec/issues/60)

## Background

GitHub personal accounts define issue types and fields once. GitHub makes those definitions available to the repositories the account owns. [GitHub changelog](https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts/)

## Design

Use two separate v2 documents with `scope: personal` or `scope: repository`. The personal document targets the authenticated account and declares issue type and field definitions. The repository document carries the v1 repository settings. Repository import defaults to v1 and can emit v2 explicitly. Refresh keeps the destination version.

Use `personal plan`, `personal apply`, and `personal import` for account settings. Match by name and retain undeclared definitions and options. Preserve existing option IDs when updating select fields. Apply stops on an account mismatch, a field type mismatch, or incomplete state. Field pinning and pinned order are managed in GitHub settings.

## Implementation and verification

Update the design and schema, add scoped CLI routing, then connect personal account APIs. Verify v1 compatibility, command isolation, YAML and JSON round trips, comment-preserving refresh, option ID retention, and repeat apply convergence. Live verification requires credentials with personal issue type and field permissions.
