---
name: mock-current-draft
description: Give a frontend team a mock server that answers from the API as it is currently designed in Routebase. Use when the user needs a mock URL, wants mock rules generated from a spec, or asks why a mock response does not match the spec.
---

# Mock the current draft

Each Routebase project has one mock server. Its rules are generated from the spec, and the responses of generated rules follow the draft while it changes, so a frontend can build against an endpoint before the backend exists.

## 1. Set the context

Call `list_organizations` and `set_context` with the organization and the project.

## 2. Get or create the mock server

Call `get_mock_server`. It returns the URL, the status and the number of rules, or null when the project has no mock server yet. In that case ask the user and call `create_mock_server`.

When the server requires a token, `get_mock_server` does not return it. `regenerate_mock_server_token` creates a new one and invalidates the old token for everyone who uses it, so call it only when the user confirms.

## 3. Generate the rules

Call `list_specs` to find the spec, then `generate_rules_from_spec` with its `specId`. It creates one rule per endpoint with responses built from the schemas and skips endpoints that already have a rule. Pass a `versionId` to limit the rules to one version. The server prompt `generate_mock_rules` adds rules for error responses such as 400, 404 and 500.

## 4. Hand over the mock

Give the user the mock URL and one example request for an endpoint they care about. When the frontend needs a specific response, `create_mock_rule` adds a rule. `update_mock_rule` changes one and expects every field, so read the rule with `list_mock_rules` first and pass the current values back. `preview_smart_mock` renders a response template with its generated values before it is saved on a rule.

A rule whose response body was edited by hand stops following the draft. Mention this when the user edits a response.

## 5. When a response does not match

`get_mock_rule_diagnostics` with view `drift` compares a rule with the latest published version and lists what changed since the rule was pinned. `get_request_logs` shows the requests the mock received and what it answered. Explain the difference to the user before changing a rule.
