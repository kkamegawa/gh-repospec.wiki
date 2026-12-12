# GitHub repository API updates

[日本語](https://github.com/kkamegawa/gh-repospec/wiki/repository-api-updates_ja)

## Summary

Support new GitHub.com repository settings in both repository schema versions.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #63](https://github.com/kkamegawa/gh-repospec/issues/63) |
| Repository hash algorithm | [Issue #64](https://github.com/kkamegawa/gh-repospec/issues/64) |
| Copilot public repository search | [Issue #65](https://github.com/kkamegawa/gh-repospec/issues/65) |
| Actions policies | [Issue #66](https://github.com/kkamegawa/gh-repospec/issues/66) |
| Automation tags | [Issue #67](https://github.com/kkamegawa/gh-repospec/issues/67) |
| Asynchronous Dependabot restore | [Issue #68](https://github.com/kkamegawa/gh-repospec/issues/68) |

## Background

Changes since 2026-11-15 introduce creation-only options and asynchronous processing.

## Design

Both repository schema versions accept `repository.hashAlgorithm` (`sha1` or
`sha256`). Creation sends `hash_algorithm` only when declared. An existing
repository must report the declared value through the hash algorithm endpoint.
A mismatch or unreadable value blocks writes because the format is immutable.
Import reads the format and omits it with a diagnostic if unavailable.

Each entry in `actions.policies` identifies a repository Actions policy by
unique name. It declares `enforcement` (`active` or `disabled`), optional
`workflowPath` with include and exclude lists, and rules in GitHub's request
format. Supported rule types are `require_lockfile`, `restrict_actions_actors`
and `restrict_action_events`. Omitted workflow paths preserve existing targeting.
Merge rules by type, retain undeclared rules and skip inherited policies.
Block ambiguous or lossy updates. Import reports policies it cannot represent.

`agents.automationTags` declares a tag name, optional description, optional
stable tag ID (`id`) and optional `automationIds` for existing automations.
Resolve by ID when given, otherwise by a unique visible name. Create missing
unbound names with a retry-stable idempotency key. Check permissions and
enablement before writes. Re-read tag and membership versions before updates.
Block missing IDs, ambiguous matches and conflicting or hidden memberships.
Never detach a membership or delete a tag. Import preserves stable IDs and
reports incomplete membership data. It never exports automation prompts.

The optional `settings.copilotCodeReview.crossRepoContextEnabled` boolean
controls public repository search. A missing response field blocks a declared
change and is omitted on import with a diagnostic. An explicit false disables
search. Available review efforts come from GitHub, including `adaptive` when
offered.

When enabling Dependabot alerts returns HTTP 202, apply checks the alert
status with bounded, cancellable retries before enabling security updates.
If enablement remains unconfirmed, skip the dependent write and report the
unmet prerequisite according to the existing optional setting. HTTP 204
requires no wait.

## Implementation phases

1. Repository hash algorithm (#64)
2. Copilot public repository search (#65)
3. Actions policies (#66)
4. Automation tags (#67)
5. Asynchronous Dependabot restore (#68)

## Verification

Run Go tests, vet and build. Use simulated HTTP responses to check convergence, missing permissions, unreadable state and timeouts. Record live checks separately.
