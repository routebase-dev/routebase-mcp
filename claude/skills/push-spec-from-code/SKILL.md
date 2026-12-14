---
name: push-spec-from-code
description: Write the OpenAPI document that a code-first API generates into its spec in Routebase. Use when the API is defined in code, for example with Spring Boot, NestJS, FastAPI or ASP.NET Core, and the user wants the Routebase spec, its docs, mocks and tests to reflect that code.
---

# Push a spec from code

The framework generates the OpenAPI document, and Routebase receives it. Do not write or reconstruct an OpenAPI document by reading the source code, because a hand-written document drifts from the code in the same way the push is meant to prevent. When the project has no generator yet, set one up first.

## 1. Generate the document

Use the generator of the framework and write the document to a file during the build. The guide [OpenAPI from Code](https://docs.routebase.dev/openapi-from-code/) has a tested recipe for each framework:

- **Spring Boot** with springdoc-openapi, through its Maven plugin or `./gradlew generateOpenApiDocs`
- **NestJS** with a short script that calls `SwaggerModule.createDocument()` and writes the result
- **FastAPI** with a script that writes `app.openapi()` to a file
- **ASP.NET Core** with the NuGet package `Routebase.AspNetCore`, which writes the document on every build, as described in [Routebase for ASP.NET Core](https://docs.routebase.dev/routebase-for-aspnet-core/)

Run the build and read the generated file. When the build fails, fix the cause in the build and do not edit the generated file by hand.

## 2. Set the context and find the spec

Call `list_organizations` and `set_context` with the organization and the project. `list_specs` lists the specs of the project. When the API has no spec yet, call `create_spec` after asking the user for its name. A first push into an empty draft also sets up mock rules and smoke tests.

## 3. Preview the push

Call `validate_spec` with mode `push`, the `specId` and the file content as `content`. Nothing is written. Show the user what the push would add, change and remove, and point out breaking changes. Everything the file does not contain is removed from the draft, so a missing endpoint in the file means a removed endpoint in the spec.

## 4. Push

Call `push_spec` with the `specId` and the file content. Endpoints match by method and path and schemas by name, so linked tests and mock rules stay linked. Two errors need a decision from the user:

- `SPEC_PUSH_CONFLICT` means someone edited the draft in Routebase since the last push. Show `details.conflicts` and ask whether the file should win with `overwrite`, or whether single conflicts should be kept with `keep`.
- `SPEC_PUSH_BREAKING` means the file breaks consumers of the published version. Show `details.breakingChanges` and retry with `acceptBreaking` only when the user confirms.

## 5. Keep it in CI

For a push on every build, the Routebase CLI runs the same push in a pipeline with `routebase spec push`, and `--dry-run` on pull requests. The guide [CLI in CI/CD](https://docs.routebase.dev/cli-in-cicd/) describes the job and its exit codes. Offer this to the user once the manual push works.
