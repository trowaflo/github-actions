# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repository is the **source of truth** for the GitHub Actions workflows shared across the sibling repos. It provides four reusable workflows (`workflow_call`) that centralise action pinning, versioning, and security policies. All validation happens in CI via GitHub Actions — there is no local build system.

A workflow belongs here only if several repositories call it. A workflow serving a single consumer lives in that consumer: here, every change to it would cut a release of the shared core and a Renovate PR in every caller. Helm, Home Assistant, Python and Docker workflows left in v5.0.0 for that reason.

## Repository structure

```
.github/workflows/
  # ─── Reusable workflows (call from other repos) ──────────────
  security.yml         # Security: gitleaks (on), kics (on), dependency-review (off), checkov (off), trivy (off)
  lint.yml             # Lint: one job, actionlint (on), markdownlint, yamllint, json-lint, ansible-lint, terraform-validate, shellcheck, shfmt (off)
  lint-renovate.yml    # Renovate: config file validation
  release.yml          # Release: release-please

  # ─── Self-CI (this repo only) ────────────────────────────────
  ci.yml               # Calls security.yml + lint.yml + lint-renovate.yml, sha-check, contract check
  release-please.yml   # Creates tags and CHANGELOG on main push

  # ─── Test workflows ──────────────────────────────────────────
  # security.yml + lint.yml are fully tested by ci.yml (self-CI)
  test-validate-renovate.yml  # Tests lint-renovate.yml
  test-security-barring.yml   # Non-regression: asserts KICS bars and full sees beyond the event range
  test-release.yml     # Tests release.yml, workflow_dispatch only (needs a write token)

.github/scripts/
  contract-check.sh    # Contract diff against the target branch, run by ci.yml
```

Test fixtures are in `tests/`:

```
tests/
  ansible/         # playbook.yml — ansible-lint fixture
  terraform/       # main.tf — checkov + terraform-validate fixture
```

### No write token on pull_request

No job triggered by `pull_request` holds a `write` permission other than `security-events` (SARIF) and `pull-requests` (comments). Every pull request, Renovate's included, runs code nobody has reviewed yet; with `contents: write` it could create a tag that callers then pin. A test that needs a write token runs on `workflow_dispatch` or `push` to `main`, never on `pull_request`.

## Key conventions

### Action pinning

All `uses:` references **must** be pinned to a full commit SHA (40 hex chars), with a version comment:

```yaml
uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2
```

Never use tags (`@v4`) or branch names (`@main`). Renovate handles SHA updates automatically.
A container step is pinned by digest instead: `uses: docker://image:tag@sha256:<64 hex>`.
The `ci.yml` sha-check job enforces this on every PR — it will fail if any unpinned `uses:` is found. Its regex reads the `uses:` value only, so a SHA written in the trailing comment (`@v1 # <sha>`) does not pass.

A SHA pin fixes the action, not what the action fetches. An action that declares `image: docker://…:<tag>` or calls another action by tag runs mutable code under a fixed SHA. Such an action is replaced by its image run by digest (KICS, Checkov, Renovate) or by a hash-pinned install (ansible-lint), never adopted as is.

## Version contract

`docs/contrat.md` lists what is breaking: a removed workflow, input, secret or output, a changed type or default, a newly required input or secret, a new or widened permission. A breaking change ships under a `type!:` pull request title, so release-please cuts a major and Renovate proposes it as such.

The `Contract Check` job of `ci.yml` runs `.github/scripts/contract-check.sh`: it diffs `on.workflow_call` and the union of job permissions of every reusable workflow between the pull request and its target branch, names each breaking change, and fails if the title carries no `!`. `ci.yml` also runs on `edited`, so fixing the title re-runs the check without a new commit.

## Preview on a real caller

Self-CI calls the workflows through `./`, with this repository's own permissions and files: it cannot see what a caller sees. Every pull request that touches a contract (see above) is also tried on a real caller before merge:

1. open a pull request on `trowaflo/testing-renovate` that pins the touched workflows on the head SHA of this pull request, `@<head-sha> # preview`;
2. put its link in the description of this pull request;
3. merge here only once that caller run is green, then close the caller pull request without merging.

GitHub Actions has to be enabled on the caller for the run to happen. When it is not, the description says so and names the public caller used instead, or the preview stays owed.

## Emergency stop (K0)

To stop every workflow of every repository at once, for example while an action used everywhere is known to be compromised, the owner runs from a workstation authenticated as `trowaflo`:

```bash
# Stop: disables GitHub Actions on every non-archived repository.
gh repo list trowaflo --no-archived --limit 200 --json name --jq '.[].name' \
  | while read -r repo; do
      gh api -X PUT "repos/trowaflo/$repo/actions/permissions" -F enabled=false \
        && echo "stopped $repo" || echo "FAILED $repo"
    done

# Restore: the same loop with enabled=true.
```

- It needs the owner's own `gh` session (admin on each repository), never a token stored anywhere.
- A `FAILED` line is a repository still running: read it, never ignore it.
- **An apply of `terraform-github` that declares `enabled = true` undoes the stop.** No apply runs while the stop holds.
- Check the result with `gh api repos/trowaflo/<repo>/actions/permissions --jq .enabled` on a sample, and time the loop when it is run: the duration is the measure of this procedure, kept with the incident, not here.

### Measuring billed minutes

**`runs/{id}/timing` returns `billable: 0` on a personal-account repository**, even for a job that really ran. Measured 2026-09-14 on `trowaflo/portfolio-sync`: a `macos-latest` job ran 80 seconds and the endpoint still reported zero. A reader who trusts it concludes the CI is free.

Recompute from `runs/{id}/jobs` instead. Billing is **per job, never per run**: sum `completed_at - started_at` for each job, round each up to the minute, exclude jobs whose conclusion is `skipped`, and count `macos-latest` ten times.

```bash
# --paginate is not optional: per_page only sets the page size, and a matrix or a
# reusable-workflow fan-out beyond 100 jobs would be dropped without a word, which
# understates the total in exactly the way this section exists to prevent.
gh api --paginate "repos/<owner>/<repo>/actions/runs/<id>/jobs?per_page=100" \
  --jq '.jobs[] | select(.conclusion != "skipped") | "\(.name) \(.started_at) \(.completed_at)"'
# billed = max(1, ceil((completed_at - started_at) / 60)) per job, x10 on macOS
```

The rounding is not a detail: on the caller measured above, 222 billed minutes covered 119 real ones, a ratio of 1.87, and a job doing nothing but an `echo` cost 39 of them.

### Renovate

Dependency updates are managed by Renovate using the shared config at `github>trowaflo/renovate-config`. Do not add local `packageRules` unless overriding that shared config.

### Defaults philosophy

- **Security core** (`security.yml`): gitleaks, kics → `true` by default (opt-out); checkov, trivy, dependency-review → `false` (opt-in)
- **Lint core** (`lint.yml`): actionlint → `true`; markdownlint, yamllint, json-lint, ansible-lint, terraform-validate, shellcheck, shfmt → `false` (opt-in)
- An opt-in feature never raises the permissions of a workflow: GitHub checks the caller against every permission the called workflow declares before evaluating any `if:`, so a disabled job still imposes its scopes on every caller.

### Harden Runner

All reusable workflows enable [StepSecurity harden-runner](https://github.com/step-security/harden-runner) by default (`enable_harden_runner: true`). The default egress policy is `block` in every reusable workflow: outbound traffic outside the allowlist is cut, which is what stops a compromised action from exfiltrating the job token.

Each job ships with a **built-in list of allowed endpoints** covering only what that job downloads (pip, npm, Docker registries, etc.). A host listed in a job is a host a compromised step of that job can reach, so do not copy a list from one job to another. `lint.yml` is the one exception: its linters share a single job, so its list is the union of what they download. `github.com` stays open in every job for checkout: the `block` policy is defence in depth, not a guarantee that nothing leaves. These built-in defaults are **always applied**. Consumers can pass extra endpoints via `harden_runner_allowed_endpoints` — they are **merged** (union) with the built-in defaults, not replaced.

To observe endpoints on a caller whose extra hosts are not known yet, pass `audit` temporarily:

```yaml
with:
  harden_runner_egress_policy: audit          # observe mode — no blocking
```

To add extra endpoints (e.g. private registry) — built-in defaults remain active:

```yaml
with:
  harden_runner_allowed_endpoints: >
    my-private-registry.example.com:443
```

### Timeouts and concurrency

Every job carries a `timeout-minutes` sized on its measured duration: 1 for a job whose p95 stays under 30 s, otherwise the p95 plus 20 %, rounded up to the minute. A hung job is billed up to its timeout, and a private repository pays it from the account quota. A run killed by a too-short timeout costs one rerun; a hang under a 15-minute timeout costs 15 minutes. Measure the durations with `gh api repos/<owner>/<repo>/actions/runs/<id>/jobs` before changing a value. Top-level workflows set `concurrency` per `${{ github.workflow }}-${{ github.ref }}`. Reusable workflows set it per job, never at workflow level: there it would apply to the caller's run. Each job group appends `<file>-<job>` (and the matrix value where there is one) so it never equals the caller's group, which would deadlock. Jobs that push, publish or release use `cancel-in-progress: false`.

### KICS

KICS is available in `security.yml` via `enable_kics` (default: `true`). It runs the `checkmarx/kics` image as a `docker://` step pinned by digest, not `checkmarx/kics-github-action`: that action builds `FROM checkmarx/kics:<tag>` at job setup, so its SHA pin never fixed the image, and the tag was repointed once after the TeamPCP supply chain attack (2026-03-23). The price is the action's PR comment and annotations; a job summary per severity and the SARIF upload remain. `test-security-barring.yml` uses the same digest and must move with it.

A scanner bars, or it is decoration. `kics_fail_on` (default `critical,high,medium,low`) lists the severities that fail the job, one by one: `high` does not cover `critical`. `info` is left non-blocking on a criterion, not on a volume: KICS `info` queries are operational hygiene (liveness probes, resource quotas), not security. Never pass `ignore_on_exit: results` alongside it: that flag forces the exit code to zero and silently disables `--fail-on`, which is what kept this scan green on a caller carrying 8 HIGH findings until 2026-09-12. `kics_fail_on: ""` restores the non-blocking behaviour for a caller that needs time.

A guard proven once by hand is not held. `test-security-barring.yml` asserts on every pull request that KICS, run with the `kics_fail_on` default read from `security.yml`, exits non-zero on a HIGH fixture and on a CRITICAL-only one, that `kics_fail_on: ""` still keeps it green, and that the `full` pass finds a leak the event range misses. Its fixtures are built at runtime and never committed: a committed finding would keep this repository's own security jobs red for good, which is the state `security.yml` exists to remove. Note in that file that `gitleaks detect` silently ignores `--log-opts`, so the scoped assertion uses `gitleaks git`.

### gitleaks scan scope

`gitleaks_scan_mode` (default `full`) selects the scope. `event` leaves the range to `gitleaks-action`, which on `pull_request` reads `GET /pulls/{n}/commits` without `per_page`: the REST page caps at 30, so a pull request of 31 commits or more is scanned only up to its 30th. `full` adds a second pass with no range, reading the whole history. A historical finding keeps the repository red until it is removed from the history, which is the point: measured 2026-09-12 on fresh clones, which is what a runner fetches, 8 of 11 callers have a clean history and the other three carry findings nobody had seen, one of them entirely on a leftover backup tag that no branch reaches. It installs nothing: the action puts its pinned gitleaks binary on the job `PATH`, and the extra step reuses it. Do not try to reach the same result by setting `GITHUB_EVENT_NAME` on the action step: the runner refuses to overwrite a `GITHUB_*` default, the override is silently dropped and the scan stays event-scoped (measured on run 34701083982).

### IaC scanning (Trivy)

`security.yml` provides `enable_trivy` for IaC/filesystem scanning via `aquasecurity/trivy-action`. Severity is configurable via `trivy_severity` (default: all levels).

## Consumer usage example

```yaml
# .github/workflows/ci.yml (in a consumer repo)
name: CI
on: [pull_request]

permissions: {}

jobs:
  security:
    uses: trowaflo/github-actions/.github/workflows/security.yml@<sha> # vX.Y.Z
    permissions:
      contents: read
      pull-requests: write
      security-events: write
    with:
      enable_dependency_review: true  # opt-in

  lint:
    uses: trowaflo/github-actions/.github/workflows/lint.yml@<sha> # vX.Y.Z
    permissions:
      contents: read
      security-events: write
    with:
      enable_markdown_lint: true
      enable_yamllint: true
      enable_ansible_lint: true  # opt-in for ansible repos
```

### Triggers — `pull_request` only

Security/lint workflows should trigger on `pull_request` only — **not** on `push` to `main`. A push to `main` happens after a PR merge, so the same checks would run twice (once on the PR, once on the push). Use `push` triggers only for workflows that must run post-merge: `release.yml` (release-please).

## Inputs reference

All inputs (including secrets) are documented inline in each workflow file — read the file directly for the full list. Shared across all workflows: `enable_harden_runner` (default: `true`), `harden_runner_egress_policy` (default: `"block"`), `harden_runner_allowed_endpoints` (extra endpoints merged with built-in defaults).

Key files: `security.yml`, `lint.yml`, `lint-renovate.yml`, `release.yml`

## Documentation

Every reusable workflow has a matching doc file in `docs/` (e.g. `lint.yml` → `docs/lint.md`). **When modifying a workflow, always update the corresponding doc file** — inputs table, usage examples, and notes must stay in sync. Also update `CLAUDE.md` if the change affects architecture, conventions, or the repository structure section.

