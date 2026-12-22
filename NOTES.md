# Azure DevSecOps Pipelines — Basic to Advanced Complete Notes

> Complete learning & reference guide from **Git & CI/CD basics** to **enterprise trunk-based Azure DevSecOps YAML pipelines**, shift-left security gates, drift detection, and rollback strategies.

---

## 🟢 Level 1: BASIC (Foundations & Mental Model)

### 1.1 What is CI / CD / DevSecOps?
- **CI (Continuous Integration)**: Every code push automatically triggers formatting, linting, builds, and unit tests to catch errors early.
- **CD (Continuous Delivery / Deployment)**: Packaging and promoting verified builds/artifacts safely through `Dev → UAT → Prod`.
- **DevSecOps ("Shift-Left Security")**: Running security checks (*secret detection, IaC misconfig scans, dependency/CVE scans*) **inside the PR pipeline** before code ever reaches Production — fixing bugs at PR time is 10x cheaper than after a breach.

### 1.2 Git Workflow Basics
```bash
git checkout main && git pull
git checkout -b feat/add-firewall-rule
# make edits
git status && git diff
git add . && git commit -m "Add egress rule for package repo"
git push -u origin feat/add-firewall-rule
# Open Pull Request -> Automated checks -> Peer review -> Merge -> Delete branch
```

### 1.3 Azure Pipelines Core Anatomy
```text
Pipeline
 └── Stage (Logical phase: Validate, Build, DeployDev, DeployProd)
       └── Job (Runs on one Agent, can run in parallel!)
             └── Step (Task or script command)
```

---

## 🟡 Level 2: INTERMEDIATE (Branching, Templates & Security Gates)

### 2.1 Trunk-Based Branching vs GitFlow
| Feature | Trunk-Based Development (Recommended) | Long-Lived Branches (GitFlow) |
| :--- | :--- | :--- |
| Branch lifespan | **Short-lived** (hours to 1–2 days) | Days to weeks |
| Merge conflicts | Rare & tiny | Frequent & painful |
| Release velocity | High (supports `3d → 4h` releases) | Slower batching |
| Environment control | Pipelines + Approval Gates + Feature Flags | Separate `develop`/`release` branches |

### 2.2 Mandatory Branch Policies on `main` (Azure Repos / GitHub)
1. **No Delete `main`** and **no force-push**.
2. **Pull Request Mandatory** (zero direct commits to `main`).
3. **Minimum / Maximum Required Reviewers** + reset votes on new pushes.
4. **`CODEOWNERS`** auto-routing sensitive paths (`/modules/`, `/azure-pipelines/`, `/environments/prod/`).
5. **Build Validation Check** (PR cannot merge if CI fails).
6. **Linked Work Item** (traceability for audit & compliance).

### 2.3 Shift-Left Security Tools Matrix
| Tool | What It Catches | When It Runs |
| :--- | :--- | :--- |
| `terraform fmt` / `validate` | Syntax, typos, formatting drift | PR + Push |
| **TFLint** | Provider-specific bugs, invalid SKUs, deprecated args | PR + Push |
| **Super Linter** | Multi-language code quality (YAML, JSON, Bash, TF) | PR + Push |
| **TruffleHog** | Hardcoded secrets, tokens, keys in Git history | PR + Push (`fetch-depth: 0`) |
| **tfsec** | Open NSGs, unencrypted storage, public PaaS | PR + Push |
| **Terratest (Go)** | Real integration test of provisioned infra | Post-Build / Staging |
| **OpenCost / Infracost** | Monthly cost delta before merge | PR Comment |

### 2.4 Reusable YAML Templates
Instead of copy-pasting 300 lines of YAML across 20 repositories, store shared templates in one central repo and call them via `template: templates/validate-security.yml` with typed `parameters:`.
- Benefit: Update `tfsec` version or add a compliance check **once** → every pipeline inherits it immediately!

---

## 🔴 Level 3: ADVANCED (Enterprise Hardening, Drift & Rollback)

### 3.1 Authentication Best Practice: OIDC / Workload Identity Federation
- **Old (risky) way**: Long-lived Service Principal Client Secret stored in pipeline variables (expires, leaks risk).
- **Modern (recommended) way**: **Workload Identity Federation (OIDC)** — Azure DevOps / GitHub Actions exchanges a short-lived signed JWT token with Microsoft Entra ID for an access token. **Zero secrets to rotate!**

### 3.2 Immutable Plan Artifact Pattern (`Build Once, Apply Exact Plan`)
```text
PR Merge → [Stage: Build] terraform plan -out=tfplan → Publish artifact
         → [Manual Approval Gate: CAB / Lead reviews exact plan diff]
         → [Stage: Apply] terraform apply tfplan (exact reviewed bytes!)
```
*Never run a fresh unreviewed `terraform apply -auto-approve` in Production!*

### 3.3 Nightly Drift Detection Engineering
Run a scheduled pipeline (`cron: "0 2 * * *"`) executing `terraform plan -detailed-exitcode`:
- **Exit Code `0`**: State == Live Azure (clean ✅)
- **Exit Code `1`**: Error (broken auth, network timeout, provider failure ❌)
- **Exit Code `2`**: **DRIFT DETECTED** (someone changed Azure manually in Portal ⚠️)
  - Send alert to Teams/Slack/Azure DevOps Bug → reconcile by updating Terraform code or reverting manual change.

### 3.4 Parallel Jobs & Agent Optimization
- Run `TerraformLint`, `SecurityScans`, and `CostEstimation` as **parallel jobs** (no `dependsOn` between them) to cut PR feedback time by 50–70%.
- Use **Self-Hosted Agents** inside the Hub/Management VNet when deploying to **zero-public-exposure** storage accounts, Key Vaults, or AKS private clusters!

### 3.5 Rollback Strategies (IaC vs App)
- **App Deployment Rollback**: Blue/Green slot swap, canary abort, or re-deploy previous immutable container tag (`:1.2.3`).
- **Terraform Rollback**:
  1. First choice: `git revert <bad-commit>` → PR → normal pipeline apply (preserves audit trail).
  2. State corruption recovery: Restore previous versioned blob from tfstate storage account.
  3. **Avoid** blind `terraform destroy` on Production state!

### 3.6 Senior Interview Q&A
1. **Q: Why must `fetch-depth: 0` be set for TruffleHog?**  
   *A:* A shallow clone only downloads the latest commit. If someone committed a secret in commit 1 and deleted it in commit 2, it is **still leaked in Git history** — `fetch-depth: 0` catches it.
2. **Q: How do you deploy Terraform to a storage backend with `public_network_access_enabled = false`?**  
   *A:* Run the Azure Pipeline / GitHub Actions job on a **self-hosted runner/agent inside a peered VNet** that resolves the backend's Private DNS Zone and routes to its Private Endpoint.
3. **Q: How did you reduce release cycle from 3 days → 4 hours?**  
   *A:* Standardized trunk-based YAML templates, parallelized lint/security scans, replaced manual handoffs with automated PR gates + environment approvals, and eliminated manual provisioning drift with reusable Terraform modules.