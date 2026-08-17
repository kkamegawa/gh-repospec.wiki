# Declarative GitHub Repository Bootstrapper

[日本語](gh-repobootstrapper-v1_ja)

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #1](https://github.com/kkamegawa/gh-repobootstrapper/issues/1) |
| Foundation | [Issue #2](https://github.com/kkamegawa/gh-repobootstrapper/issues/2) |
| CLI and API | [Issue #3](https://github.com/kkamegawa/gh-repobootstrapper/issues/3) |
| Seed and commands | [Issue #4](https://github.com/kkamegawa/gh-repobootstrapper/issues/4) |
| Repository, Actions, security, agents | [Issue #5](https://github.com/kkamegawa/gh-repobootstrapper/issues/5) |
| Rulesets and verification | [Issue #6](https://github.com/kkamegawa/gh-repobootstrapper/issues/6) |
| Tests, release, documentation | [Issue #7](https://github.com/kkamegawa/gh-repobootstrapper/issues/7) |

## Background

AI-assisted repository initialization needs coordinated boilerplate files, repository metadata, Actions settings, rulesets, security features, and agent configuration. This extension centralizes these operations in one versioned YAML or JSON declaration while remaining safe to preview and reapply.

## Design

The precompiled Go extension `gh-repobootstrapper` is invoked as `gh repobootstrapper`. It reuses the authenticated GitHub CLI context through `go-gh`, targets GitHub.com personal repositories and Free/Pro/Team organizations, rejects GitHub Enterprise Server hosts, and does not guarantee Enterprise Cloud behavior.

The public commands are `validate`, read-only `plan`, and confirmation-gated `apply`. The schema has `schemaVersion: 1` and covers repository metadata, template/directory/ZIP seeds, Actions, rulesets, security, agent settings, and explicitly approved argv-based local commands. Declared resources converge; undeclared files and rulesets are never deleted. Secret values are supplied through environment variables or prompts and are never stored in the declaration.

Seed files are prepared in a temporary workspace. ZIP traversal, symlinks, `.git`, and unsafe extraction are rejected. Existing file differences stop unless a path explicitly allows overwrite. Approved commands such as `apm init -y` run without a shell, with a confined working directory, restricted environment, timeout, bounded output, and redaction.

GitHub operations run in dependency order: repository creation/visibility, pre-content secret protection, file commit, default branch, repository and Actions settings, variables/environments/secrets, remaining security, and finally repository rulesets. The operation is resumable but not transactional; every step is verified by a follow-up read.

Shared Copilot cloud-agent repository MCP settings have no documented public REST endpoint and remain a manual action when requested. File-based instructions, custom agents, skills, `.github/mcp.json`, setup workflows, and Agents secrets/variables are supported.

## Implementation phases

1. Foundation, schema, and bilingual design documents. ([Issue #2](https://github.com/kkamegawa/gh-repobootstrapper/issues/2))
2. CLI planning, authentication reuse, REST API clients, preflight, errors, and reports. ([Issue #3](https://github.com/kkamegawa/gh-repobootstrapper/issues/3))
3. Seed staging, safe ZIP extraction, conflict handling, and approved commands. ([Issue #4](https://github.com/kkamegawa/gh-repobootstrapper/issues/4))
4. Repository, Actions, security, agent, variables, environments, and secrets. ([Issue #5](https://github.com/kkamegawa/gh-repobootstrapper/issues/5))
5. Ruleset convergence and post-apply verification. ([Issue #6](https://github.com/kkamegawa/gh-repobootstrapper/issues/6))
6. Tests, release workflow, usage documentation, and final task records. ([Issue #7](https://github.com/kkamegawa/gh-repobootstrapper/issues/7))

## Verification

Unit and fixture tests cover YAML/JSON equivalence, validation, permissions, API errors, ZIP safety, command approval, secret redaction, conflicts, rulesets, and idempotency. Integration tests cover personal/organization and public/private capability differences. Acceptance requires every seed type to initialize a new repository, existing repositories to converge without deleting undeclared resources, and unsupported or manual steps to appear in text and JSON.
