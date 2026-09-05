# Import command and format-preserving refresh

[日本語](import-command_ja)

## Summary

Issue [#11](https://github.com/kkamegawa/gh-repospec/issues/11) adds a read-only `import` command and an `--into` refresh flow. The command brings an existing repository into a schemaVersion 1 configuration; refresh updates only the configuration's declared managed surface while preserving local intent and source formatting.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #11](https://github.com/kkamegawa/gh-repospec/issues/11) |
| State fetching and reverse mapping | [Issue #18](https://github.com/kkamegawa/gh-repospec/issues/18) |
| Format-preserving refresh | [Issue #19](https://github.com/kkamegawa/gh-repospec/issues/19) |
| CLI and convergence | [Issue #20](https://github.com/kkamegawa/gh-repospec/issues/20) |

## Background

Manually transcribing repository settings is error-prone, while a refresh must not silently take ownership of configuration sections the user did not declare. The existing schema already represents repository settings, Actions, security, labels, milestones, rulesets, and agent variables, but the reverse mapping and safe file update path are missing.

## Design

The importer uses a small read-only client interface, complete pagination, and a reverse mapping into `config.Config`. Server-generated ruleset IDs and timestamps are omitted. Team, App, and custom-role bypass actors use `id:<number>`. Secret values and `sourceEnv` are unavailable from GitHub; secret names are reported as YAML comments or JSON diagnostics. Seed sources, commands, and agent file paths remain local intent and are never inferred.

`--into` refreshes only already-declared paths and top-level sections. A declared collection is a complete managed boundary, so its entries and importable attributes can be added, updated, or removed. Retained order and attached comments remain; new entries are appended in name order. YAML edits use node positions and byte ranges so unchanged comments, key order, indentation, quoting, and line endings survive. JSON is reformatted as JSON. Differences are shown before confirmation, and failed validation, refusal, concurrent edits, or save failures leave the original unchanged.

## Implementation phases

1. Add the importer, missing read APIs, pagination, reverse mapping, diagnostics, and ruleset normalization ([Issue #18](https://github.com/kkamegawa/gh-repospec/issues/18)).
2. Add the YAML source-span and JSON refresh engine with managed-surface detection and local-intent preservation ([Issue #19](https://github.com/kkamegawa/gh-repospec/issues/19)).
3. Wire CLI parsing/output and complete planner comparisons for Actions, security, environments, and rulesets. Verify round-trip convergence ([Issue #20](https://github.com/kkamegawa/gh-repospec/issues/20)).

## Verification

Test YAML and JSON through `config.Load`, all supported sections, pagination, milestones, bypass actors, secret diagnostics, and API failures. Test `--into` with comments, non-alphabetical keys, line endings, quoted and multiline values, flow syntax, collection additions/updates/deletions, and empty collections. Confirm that import makes no GitHub write request and that the resulting plan has no create/update/blocked changes.

## Scope boundary

This plan covers Issue #11 only. `plan --ci`, `apply --force-secrets`, and implementation code are outside this planning document.
