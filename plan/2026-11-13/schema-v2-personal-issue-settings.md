# Schema v2 and personal issue settings

[日本語](https://github.com/kkamegawa/gh-repospec/wiki/schema-v2-personal-issue-settings_ja)

Tracking [#57](https://github.com/kkamegawa/gh-repospec/issues/57) · [#58](https://github.com/kkamegawa/gh-repospec/issues/58) · [#59](https://github.com/kkamegawa/gh-repospec/issues/59) · [#60](https://github.com/kkamegawa/gh-repospec/issues/60)

## Background

GitHub personal accounts define issue types and fields once. GitHub makes those definitions available to the repositories the account owns. [GitHub changelog](https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts/)

## Design

Use two separate v2 documents with `scope: personal` or `scope: repository`. The personal document targets the authenticated account and declares issue type and field definitions. The repository document carries the v1 repository settings. Repository import defaults to v1 and can emit v2 explicitly. Refresh keeps the destination version.

Use `personal plan`, `personal apply`, and `personal import` for account settings. Match by name and retain undeclared definitions and options. Preserve existing option IDs when updating select fields. Apply stops on an account mismatch, a field type mismatch, or incomplete state. Field pinning and pinned order are managed in GitHub settings.

## Authentication and permissions

Personal issue settings use the authenticated user's account APIs. Repository administration alone does not grant these personal-account permissions.

For OAuth app tokens and classic PATs, `personal plan` and `personal import` need the `read:user` scope. `personal apply` needs the broader `user` scope. For the GitHub CLI's stored OAuth credentials, refresh the scopes for the commands you intend to run:

```bash
# Read-only commands: personal plan and personal import
gh auth refresh --hostname github.com --scopes read:user

# Also enable personal apply
gh auth refresh --hostname github.com --scopes read:user,user
```

Complete the browser or device authorization flow. Check the granted scopes and authenticated login; the login must match the document's `account`:

```bash
gh auth status -h github.com
gh api user --jq .login
```

For a fine-grained PAT, grant user-level **Issue Types** and **Issue Fields** permissions: read for `plan` and `import`, and write for `apply`.

References: [gh auth refresh](https://cli.github.com/manual/gh_auth_refresh), [Issue Types API](https://docs.github.com/en/rest/users/issue-types), [Issue Fields API](https://docs.github.com/en/rest/users/issue-fields).

## Implementation and verification

Update the design and schema, add scoped CLI routing, then connect personal account APIs. Verify v1 compatibility, command isolation, YAML and JSON round trips, comment-preserving refresh, option ID retention, and repeat apply convergence.

Live verification was completed with the required personal-account permissions. It confirmed import-to-plan convergence, repeat apply, refresh preservation, repository-command isolation, and select-option ID and omission preservation.
