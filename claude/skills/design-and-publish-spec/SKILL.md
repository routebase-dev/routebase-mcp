---
name: design-and-publish-spec
description: Design a new API or change an existing one in Routebase, check it against the OpenAPI standard and the organization's style guide, and publish a version. Use when the user wants to create or edit an OpenAPI spec, add or change endpoints and schemas, fix style guide violations, or publish a spec in Routebase.
---

# Design and publish a spec

This workflow changes a spec in its draft version, checks the draft and publishes it. Published versions are immutable, so every edit goes into a draft.

## 1. Set the context

Call `list_organizations` and then `set_context` with the organization and the project. When the user has not named a project, call `list_projects` and ask which one to use. Every tool below needs the project context.

## 2. Find or create the spec

- `list_specs` lists the specs of the project. Use the spec the user names.
- For a new API without an existing document, call `create_spec`. It returns the id of the initial draft version.
- For an existing OpenAPI document, call `import_spec` instead. Call `validate_spec` with mode `import` first when the user wants to see what the import would create.

For a change to a spec that is already published, call `list_versions`. When no draft exists, ask the user which version number to use and call `create_version`, which copies the latest version into a new draft. `list_versions` with `includeSuggestions` returns the next major, minor and patch number.

## 3. Edit the draft

Use `create_endpoint`, `update_endpoint`, `create_schema` and `update_schema` with the draft's `versionId`. Read the current state with `get_endpoint` and `get_schema` before an update, because the update tools need the `rowVersion` that these reads return. When the user describes a whole new API in plain language, the server prompt `design_api` loads the organization's style guide first, so the result is aimed at its rules.

## 4. Check the draft

- `validate_spec` with the `specId` checks the draft against the OpenAPI standard.
- `lint_spec` checks it against the organization's style guide and returns violations by severity. The server prompt `fix_violations` works through them one by one.
- When a published version exists, `get_breaking_changes` with the published version as `sourceVersionId` and the draft as `targetVersionId` lists what would break for consumers.

Report errors and breaking changes to the user before going on. A breaking change is a decision for the user, so do not work around it silently.

## 5. Publish

Publish only after the user has confirmed it. When the draft carries breaking changes, call `pre_publish_impact` first and show the user which dependent projects are affected. Then call `publish_version` with the `specId` and the `versionId`. The publish target is `internal` by default, which keeps the version visible to the team only. The target `public` makes it part of the public developer documentation, so ask the user which one they mean. `schedule_publish` publishes at a later time instead.

After the publish, report the version number and the result of the checks.
