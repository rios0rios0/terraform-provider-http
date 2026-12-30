# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot) when working with code in this repository.

## Build and Test Commands

- `make build` — compiles the provider binary with ldflags version injection
- `make install` — builds and installs to `~/.terraform.d/plugins/hashicorp-local.com/rios0rios0/http/$(VERSION)/linux_amd64/`
- `make test` — runs full test suite with coverage (uses external script from `rios0rios0/pipelines`)
- `make lint` — runs golangci-lint via the pipelines project's shared config
- `make lint-fix` — lint with auto-fix
- `make docs` — generates Terraform plugin docs (requires `terraform` in PATH; may need `export GOBIN=$PWD/bin && export PATH=$GOBIN:$PATH`)
- `docs/` is generated and must never be edited by hand: `make docs` overwrites it. Hand-written prose for the provider page lives in `templates/index.md.tmpl` (the generator's default template plus the extra sections) and example code, comments included, in `examples/`. After any schema or example change, run `make docs` and commit the result; a clean `git diff docs/` after `make docs` is the check that nothing was lost.
- `make semgrep` / `make gitleaks` — security scanning via pipelines scripts

VERSION is the latest git tag (`git describe --tags --abbrev=0`) with its leading `v` stripped (tag `v3.9.0` → `3.9.0`), falling back to `dev`.

## Architecture

Terraform provider using the Plugin Framework (not the older SDK). Follows a DDD-inspired layout:

- `main.go` — entry point; version injected via `-ldflags`
- `internal/provider/` — Terraform resource and provider schemas, CRUD logic, validators
- `internal/domain/entities/` — domain models (`Configuration`, `InternalContext`)
- `internal/infrastructure/helpers/` — HTTP client, mapper, and resource helper utilities
- `internal/infrastructure/validators/` — custom schema validators (e.g. `StringNotEmpty`)
- `test/infrastructure/builders/` — test helpers for constructing provider/resource configs
- `tools/tools.go` — tool dependencies pinned for `go generate` (e.g. `tfplugindocs`)

## Key Conventions

- Always write a changelog fragment when making changes — `chlog new --kind <Kind> --body '...'`, committed from `.changes/unreleased/`. Never edit `CHANGELOG.md`: it is generated from the fragments at release time by `chlog batch auto && chlog merge`.
- Delete-operation attributes (`is_delete_enabled`, `delete_method`, `delete_path`, `delete_headers`, `delete_request_body`) are WriteOnly (Terraform 1.11+). They are not persisted in Terraform state; values are stored in provider private state.
- Refresh-control attributes (`is_refresh_enabled`, `refresh_path`) are ordinary state-stored arguments, **not** WriteOnly — the `Read` RPC receives no configuration, so a write-only value would be unavailable exactly when refresh needs it.
- The captured response lives in exactly one of two pairs: `response_body`/`response_body_json`, or the always-`Sensitive` `sensitive_response_body`/`sensitive_response_body_json` when `is_response_body_sensitive` is true. Terraform fixes sensitivity per attribute in the schema, which is why there are two pairs rather than one attribute that switches. Read the body back through `capturedResponse` and store it through `placeCapturedResponse`, never through `ResponseBody` directly, or a sensitive resource silently loses its JSONPath resolution. Toggling the flag must not re-send the request (for a key-minting endpoint that would rotate the secret), so `ModifyPlan` and `Update` move the captured response between the pairs instead.
- Schema version is 3. Upgraders are registered for versions 0, 1 and 2, and the framework hands every one of them a response state built from the *current* schema — so a new attribute must be added to **all** of them, as a TYPED null (`types.MapNull(types.StringType)`, not a zero value), or the next plan fails with `Value Conversion Error ... MISSING TYPE`.
- Import must never cause a replacement. `ImportState` records the attributes an identifier left unspecified under the `import_adopt` private-state key; the conditional `RequiresReplaceIf` modifiers in `internal/provider/import_adopt.go` read that key and suppress replacement for exactly those attributes, and `Update` settles them from configuration without issuing a request, then clears the key. Attribute-level plan modifiers run *before* `ModifyPlan` and `resp.RequiresReplace` is only ever appended to, so `ModifyPlan` cannot undo a replacement — the private-state flag is the only lever.
- Import identifier decoding lives in `internal/provider/import_payload.go`. Forms are dispatched on the first character so none can be read as another; `import_payload.go` also renders the `import_id` attribute, which deliberately omits `basic_auth`. `import_read_path` is import-only — not a schema attribute (see the struct in `import_payload.go`) — and opts a resource created with an unsafe method into a GET against the object it made rather than replaying the create.
- The provider-level `headers` map is merged BEFORE each resource's own `headers` at the single point every request is built, so it covers create, read, refresh, destroy, and the import read; a resource naming the same header overrides it (per-header, not all-or-nothing). It is `Sensitive` and has no env-var equivalent. Because the import read is built from the identifier alone (which omits `headers`), a provider-level header is the only way to authenticate an import against a header-auth API.
- `ignore_tls` (provider and resource level) is the only thing that builds an `InsecureSkipVerify` transport (`internal/domain/entities/internal_context.go` and `internal/provider/resource_http_request.go`). It defaults to `false`, is never enabled implicitly, and every request that skips verification logs a WARN entry. The scanner findings on those two sites are accepted, not fixed: SonarCloud's go:S4830 / go:S5527 in `sonar-project.properties`, CodeQL's go/disabled-certificate-check on `internal_context.go` in `.codeql-false-positives`, and gosec G402 through the `//nolint:gosec` on each site -- do not "fix" them by removing the option.
- `make lint`, `lint-fix`, `semgrep`, `gitleaks` and `test` delegate to scripts in the external `rios0rios0/pipelines` repo (cloned or pulled into `~/Development/github.com/rios0rios0/pipelines` on each run); `build`, `install` and `docs` run locally.
- CI runs `rios0rios0/pipelines/.github/workflows/go-binary.yaml@main`. Releases use GoReleaser with GPG signing on `v*` tags.
- Test build tags: acceptance tests (anything driving `resource.UnitTest`, which needs a Terraform binary) carry `//go:build integration`; unit tests carry no build tag at all. Internal-package unit test files are named `*_internal_test.go`, which is how the `testpackage` linter accepts them. `make lint` runs without build tags, so integration-tagged files are never linted.
- The acceptance tests in `resource_http_request_test.go` and `provider_integration_test.go` hit `jsonplaceholder.typicode.com` for real, and need `TF_ACC_PROVIDER_NAMESPACE=rios0rios0`. Every provider block that actually reaches the endpoint comes from `liveProvider()` in `acceptance_test.go`, which adds a `request_timeout_ms` and a `retry` block: the endpoint sits behind a CDN that now and then resets a connection mid-request, and the provider only retries when asked to, so without that block one reset fails the whole run. `resource_http_request_retry_integration_test.go` pins the mechanism against a local server that resets connections.
- `TestMain` in `internal/provider/acceptance_test.go` resolves ONE Terraform CLI for the whole test binary (PATH, then the latest release via checkpoint.hashicorp.com, then via releases.hashicorp.com; five attempts with 2-16s backoff) and exports `TF_ACC_TERRAFORM_PATH`. Left alone, terraform-plugin-testing resolves the CLI per test case, and the first failed lookup (a `502`, a timeout) calls `os.Exit(1)` for the whole binary, which on a bump merge also skips the release, because the tag is only created after the tests pass. Set `TF_ACC_TERRAFORM_PATH` or `TF_ACC_TERRAFORM_VERSION` to choose the CLI yourself.

## Requirements

- Go: the version in the `go` directive of `go.mod`
- Terraform 1.11+

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
