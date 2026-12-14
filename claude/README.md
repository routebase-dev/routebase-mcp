# Routebase for Claude

When an API changes, its documentation, its mock server and its tests rarely change in the same commit, so the copies drift apart until a consumer finds the difference in production. Routebase keeps all of them derived from one living OpenAPI spec, which means a change is made once and every surface follows the published contract. This plugin connects Claude to that spec, so Claude designs endpoints, checks a change for breaking impact, runs the contract tests and publishes a version under the same role-based permissions as the team.

The plugin adds the hosted Routebase MCP server and four skills that guide Claude through the most common workflows:

- **design-and-publish-spec** creates or edits a spec, checks it against the OpenAPI standard and the style guide, and publishes a version
- **push-spec-from-code** takes the OpenAPI document that a code-first framework generates and writes it into the spec's draft
- **check-change-before-merge** compares a draft with the published version and runs the contract tests against an environment
- **mock-current-draft** gives a frontend team a mock server that answers from the current design

## Connection and data

The plugin connects to one remote server at `https://mcp.routebase.dev/?profile=directory`, which is operated by Routebase GmbH. The profile parameter limits the tools that Claude loads to the workflows of these skills, which cover design, versioning, documentation, mocks and contract tests. Without the parameter, the same address offers the full feature set of Routebase. Claude asks the user to sign in with a Routebase account through OAuth the first time a tool is used, so the plugin stores no API key and requests no credentials of its own. Requests carry only the tool arguments that Claude sends, and the server acts with the permissions of the signed-in user. The plugin itself contains no executable code, hooks or local servers.

Workspaces in the EU and in the US region use the same address, because the server routes every signed-in account to the region in which its workspace is hosted.

## Requirements

- A Routebase account, which is available on a free plan at [routebase.dev](https://routebase.dev)
- At least one project in the workspace

The [MCP quickstart](https://docs.routebase.dev/mcp-quickstart/) describes every client and the permissions each tool needs. The [privacy policy](https://routebase.dev/privacy/) describes how Routebase handles data.

## License

MIT, see [LICENSE](LICENSE).
