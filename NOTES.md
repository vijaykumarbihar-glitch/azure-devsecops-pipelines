# Azure DevSecOps Pipelines — Notes & Best Practices

## 1. Trunk-Based Branching Strategy
- Keep `main` always deployable; use **short-lived feature branches** merged via PR.
- Protect `main` with branch policies:
  - Block branch deletion & force pushes
  - Mandatory Pull Requests + required reviewers
  - `CODEOWNERS` auto-assignment by path
  - Required passing CI validation checks before merge

## 2. Shift-Left Security Gate Order
1. **Formatting & Syntax**: `terraform fmt -check`, `terraform validate`
2. **Static Linting**: `TFLint`, `Super Linter`
3. **Secret Detection**: `TruffleHog` (`--only-verified`)
4. **IaC Misconfig Scanning**: `tfsec` (fail on `HIGH` / `CRITICAL`)
5. **Automated IaC Testing**: `Terratest` (Go)
6. **Cost Visibility**: `Infracost` / `OpenCost` diff comment on PR

## 3. Why Publish an Immutable `tfplan` Artifact?
Running `terraform plan` in Build and applying that exact saved `tfplan` artifact after approval guarantees **zero surprise changes** between review and `apply`.

## 4. Drift Detection Pattern
- Run scheduled nightly `terraform plan -detailed-exitcode`:
  - `0` → No changes (state matches Azure)
  - `1` → Error (fix pipeline/credentials)
  - `2` → **Drift detected** (alert team, reconcile via PR — never ignore!)

## 5. Rollback Best Practices
- Pin module versions and keep immutable release tags.
- On failed apply: revert commit via PR, re-apply verified plan, or restore versioned state blob if corrupted.