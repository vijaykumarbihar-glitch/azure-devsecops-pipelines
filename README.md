# Azure DevSecOps CI/CD Pipelines

![Azure DevOps](https://img.shields.io/badge/Azure_Pipelines-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Security](https://img.shields.io/badge/Shift--Left-TFLint_%7C_tfsec_%7C_TruffleHog_%7C_Terratest-238636?style=for-the-badge)

Reusable **shift-left DevSecOps CI/CD templates** for **Azure Pipelines YAML** and **GitHub Actions** — trunk-based branching, parallel validation jobs, secret detection, IaC security scans, Terratest, manual approvals, and nightly drift detection.

## Pipeline Flow

```mermaid
flowchart LR
    FB["Short-Lived Branch"] --> PR["Mandatory PR + CODEOWNERS"]
    PR --> P1["Parallel: fmt / TFLint / tfsec / TruffleHog / Super Linter"]
    P1 --> TEST["Terratest Suite"]
    TEST --> BUILD["Publish Immutable tfplan"]
    BUILD --> GATE["Manual Approval (UAT / Prod)"]
    GATE --> APPLY["Apply + Rollback Path"]
```

## Included Files
- `azure-pipelines/main-pipeline.yml` — Multi-stage Validate → Plan → Approval → Apply pipeline
- `azure-pipelines/templates/validate-security.yml` — Parallel lint, `tfsec`, `TruffleHog` & `Terratest` jobs
- `azure-pipelines/templates/drift-detection.yml` — Scheduled nightly drift detection (`-detailed-exitcode`)
- `.github/workflows/super-linter-and-security.yml` — Super Linter & TruffleHog PR checks
- `CODEOWNERS` — Automated reviewer routing

> Maintained by **Vijay Kumar** — DevSecOps Engineer & Azure Cloud Architect | [LinkedIn](https://www.linkedin.com/in/vijay-kumar-hwl)