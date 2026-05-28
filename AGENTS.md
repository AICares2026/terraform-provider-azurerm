## Stack
Go 1.x (see `go.mod` for exact version), Terraform Plugin SDK v2, HashiCorp go-plugin. Primary language is Go at 84% of codebase.

## Constraints
Never modify:
- `go.sum` — dependency lock file
- `vendor/` — vendored dependencies
- Any `*_gen.go` or generated files with `// Code generated` headers
- `.github/` — CI/CD workflows
- `internal/services/*/testdata/` — test fixture data
- Credential or secret files matching `*.pem`, `*.key`, `*.tfvars`

## Conventions
- One service per directory under `internal/services/<service_name>/`
- Resource files: `resource_<name>.go`, data source files: `data_source_<name>.go`
- Registration in `registration.go` per service package
- Tests live alongside source: `resource_<name>_test.go`, require `_test` package suffix
- Acceptance tests use `TestAcc` prefix; unit tests use `TestUnit` prefix
- Error wrapping must use `fmt.Errorf("...: %+v", err)` — never `errors.New` with string concat
- Schema validation helpers live in `internal/tf/validation/`
- Docs for resources live in `website/docs/r/<name>.html.markdown`
- Docs for data sources live in `website/docs/d/<name>.html.markdown`

## Dependency manifests
- `go.mod` — module definition and direct dependencies
- `go.sum` — checksums lock file (do not edit)
