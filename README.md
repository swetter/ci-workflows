# ci-workflows

Reusable GitHub Actions workflows for Python (uv), Node (npm) and docker compose projects.

Every workflow is `on: workflow_call` only, sets `permissions: contents: read` at the top, uses no
secrets (only the automatic `github.token`), pins every action to a full commit SHA, and passes
inputs to shell steps through environment variables, never by inlining `${{ inputs.* }}` in a
script. No workflow defines `concurrency`: a called workflow would share the caller's group, so
set concurrency in the calling workflow.

| Workflow | Replaces | Jobs |
| --- | --- | --- |
| [`python.yml`](.github/workflows/python.yml) | per-package lint and test jobs | `test` (matrix: package x Python) |
| [`python-build.yml`](.github/workflows/python-build.yml) | wheel/sdist build | `build` |
| [`node.yml`](.github/workflows/node.yml) | npm lint/typecheck/test/build | `node` |
| [`compose-smoke.yml`](.github/workflows/compose-smoke.yml) | compose stack + integration + Playwright e2e | `smoke` |
| [`security.yml`](.github/workflows/security.yml) | audits, secret scan, Dockerfile and image scans | `audit`, `lint-containers`, `images` |

## Pinning and updates

Call the workflows by full commit SHA with the tag in a comment. Dependabot's `github-actions`
ecosystem (directory `/`) bumps the SHA and the comment together when a new tag is released:

```yaml
uses: swetter/ci-workflows/.github/workflows/python.yml@<full-sha> # v1.0.0
```

Versions follow semver: a new required input, a removed input or a behavior change that can fail a
previously green caller is a major release.

## Caller example

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  python:
    uses: swetter/ci-workflows/.github/workflows/python.yml@b58976a5bd6d8006a3f6329acd7cb652eb491002 # v1.0.0
    with:
      packages: '["lib", "app"]'

  build:
    needs: python
    uses: swetter/ci-workflows/.github/workflows/python-build.yml@b58976a5bd6d8006a3f6329acd7cb652eb491002 # v1.0.0

  frontend:
    uses: swetter/ci-workflows/.github/workflows/node.yml@b58976a5bd6d8006a3f6329acd7cb652eb491002 # v1.0.0
    with:
      working-directory: web
      test-script: test:coverage

  smoke:
    needs: [python, frontend]
    uses: swetter/ci-workflows/.github/workflows/compose-smoke.yml@b58976a5bd6d8006a3f6329acd7cb652eb491002 # v1.0.0
    with:
      e2e-working-directory: web

  security:
    uses: swetter/ci-workflows/.github/workflows/security.yml@b58976a5bd6d8006a3f6329acd7cb652eb491002 # v1.0.0
    permissions:
      contents: read
      pull-requests: read # gitleaks lists the pull request's commits through the API
    with:
      has-node: true
      has-docker: true
      node-working-directory: web

  ci-ok:
    if: always()
    needs: [python, build, frontend, smoke, security]
    runs-on: ubuntu-latest
    steps:
      - if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

Called jobs show up as `<caller job> / <called job>`, for example `python / lib (py3.12)`, and
`needs.<caller job>.result` reports the combined result of the called workflow.

## Required caller permissions

The caller's `permissions` cap what a called workflow gets. Grant at least:

| Workflow | Permissions |
| --- | --- |
| `python.yml`, `python-build.yml`, `node.yml`, `compose-smoke.yml` | `contents: read` |
| `security.yml` | `contents: read`, `pull-requests: read` |

## python.yml

For each package directory and Python version: `uv sync --locked`, `ruff check`,
`ruff format --check`, `pyright` and `pytest --cov --cov-fail-under=<threshold>`. Each package
needs ruff, pyright, pytest and pytest-cov in its dev dependencies.

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `packages` | string (JSON list) | required | Package directories, e.g. `'["lib", "app"]'` |
| `python-versions` | string (JSON list) | `'["3.12", "3.13"]'` | Python versions |
| `coverage-threshold` | number | `90` | Minimum total coverage in percent |
| `run-pyright` | boolean | `true` | Run pyright |

## python-build.yml

`uv build --all-packages`, `twine check dist/*`, then uploads `dist/`.

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `python-version` | string | `"3.12"` | Python used to build |
| `artifact-name` | string | `python-dist` | Artifact name for `dist/` |

## node.yml

`npm ci`, then `npm run` for each script name that is not empty.

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `working-directory` | string | `.` | Directory with `package.json` and `package-lock.json` |
| `node-version-file` | string | `<working-directory>/.nvmrc` | Version file for `actions/setup-node` |
| `lint-script` | string | `lint` | Empty skips |
| `typecheck-script` | string | `typecheck` | Empty skips |
| `test-script` | string | `test` | Empty skips |
| `build-script` | string | `build` | Empty skips |

## compose-smoke.yml

`docker compose up --build --wait`, pytest integration tests through `uv run --only-group`, then
(optional) Playwright tests with `npm run test:e2e` and `FRONTEND_URL` set. The Playwright browser
cache is keyed on the locked `@playwright/test` version. On failure it uploads the Playwright report
and prints the container logs; the stack is always torn down with `docker compose down -v`.

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `integration-test-path` | string | `tests/integration` | pytest path; empty skips |
| `uv-group` | string | `integration` | uv dependency group for the integration tests |
| `e2e-working-directory` | string | `""` | Node package with `test:e2e`; empty skips e2e |
| `e2e-node-version-file` | string | `<e2e-working-directory>/.nvmrc` | Version file for e2e |
| `frontend-url` | string | `http://localhost:8080` | Exported as `FRONTEND_URL` |
| `wait-timeout` | number | `180` | Seconds for `docker compose up --wait` |
| `python-version` | string | `"3.12"` | Python for the integration tests |

There is deliberately no input that takes a shell command.

## security.yml

| Job | Runs when | Checks |
| --- | --- | --- |
| `audit` | always | ignore-file validation, zizmor on `.github/`, pip-audit (`has-python`), blocking `npm audit --omit=dev --audit-level=high` and a non-blocking full npm audit (`has-node`), gitleaks |
| `lint-containers` | `has-docker` | hadolint (pinned image), `trivy config` on Dockerfiles, `docker compose config` |
| `images` | `has-docker` | builds the compose images, Trivy scan for fixable HIGH/CRITICAL CVEs, CycloneDX SBOMs uploaded as an artifact |

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `has-python` | boolean | `true` | Run pip-audit on the uv lockfile |
| `has-node` | boolean | `false` | Run npm audit |
| `has-docker` | boolean | `false` | Run `lint-containers` and `images` |
| `node-working-directory` | string | `.` | npm package for the audit |
| `node-version-file` | string | `<node-working-directory>/.nvmrc` | Version file for the audit |
| `zizmor-version` | string | `1.33.1` | zizmor version run with uvx |
| `trivy-version` | string | `v0.76.2` | Trivy release (pass an exact version) |
| `trivyignore-file` | string | `.trivyignore` | Trivy accepted risks (checked when `has-docker`) |
| `pip-audit-ignore-file` | string | `security/pip-audit-ignore.txt` | pip-audit accepted risks (checked when `has-python`) |
| `npm-audit-ignore-file` | string | `security/npm-audit-ignore.txt` | npm audit accepted risks (checked when `has-node`) |
| `hadolint-config` | string | `.hadolint.yaml` | Empty runs hadolint with its defaults |
| `dockerfiles` | string | `""` | Space-separated Dockerfile paths; empty lints every tracked Dockerfile |
| `sbom-artifact-name` | string | `sbom` | SBOM artifact name |

### Accepted-risk ignore files

The ignore files stay in the calling repository. Every entry is one line:

```text
<ID> exp:<YYYY-MM-DD> <reason>
```

Blank lines and `#` comments are allowed. The `audit` job fails when an enabled file is missing, an
entry has no `exp:` field, a malformed date or no reason, or its expiry date is before today (UTC),
so accepted risks are re-reviewed instead of silently living forever. pip-audit passes each ID as
`--ignore-vuln`; npm audit ignores matching GHSA IDs on re-check; Trivy reads the file with
`--ignorefile` (it ignores the extra fields).

## Development

```sh
actionlint
uvx zizmor@1.33.1 .github/
```

The repository's own CI runs both on every push and pull request.

## License

[MIT](LICENSE)
