---
name: check-change-before-merge
description: Check an API change in Routebase before it is merged or released. Use when the user asks whether a change breaks consumers, wants to compare a draft with the published version, or wants to run the contract tests of a project against an environment such as staging or a preview deployment.
---

# Check a change before merge

This workflow answers two questions. The first is whether the changed contract breaks consumers of the published version, and the second is whether the running API still passes its contract tests. It reads and runs tests, and it does not publish or merge anything.

## 1. Set the context

Call `list_organizations` and `set_context` with the organization and the project.

## 2. Compare the contract

1. `list_specs` and `list_versions` give the spec, its latest published version and its draft. When the change lives in code and has not reached Routebase yet, preview it first with `validate_spec` in mode `push`, as the skill push-spec-from-code describes.
2. `get_breaking_changes` with the published version as `sourceVersionId` and the draft as `targetVersionId` classifies every change as breaking, non-breaking or deprecated, with migration hints.
3. `compare_versions` with detail `flags` gives a compact overview of everything that changed. Use detail `full` only for the entities the user wants to look at.

## 3. Run the contract tests

1. `list_test_suites` lists the suites of the project, and `list_environments` lists the environments.
2. Ask the user which environment runs the changed code, for example staging or a preview deployment. Do not pick a production environment without asking.
3. Call `run_test_suite` with the `testSuiteId` and the `environmentId`. The result contains the status and the assertion results of every test case.
4. For failed cases, the server prompt `analyze_test_failures` loads the run and works through each failure.

Test cases are linked to endpoints of a specific version. When the draft changed an endpoint, `sync_test_from_spec` in preview mode shows how its linked test would change. Apply it only when the user confirms.

## 4. Check the live API

When monitors run against the project, `list_contract_drift` lists the endpoints whose live responses already differ from the contract. `get_contract_drift` shows one drift event in full.

## 5. Report

Give the user one verdict with the evidence behind it. List the breaking changes, the failed tests and any live drift, and say what was not checked, for example a suite that does not exist for an endpoint. When the project works with spec branches, `review_merge_request` records the result as a review on the merge request, but only when the user asks for it.
