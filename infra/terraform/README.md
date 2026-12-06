# Terraform IaC for Fabric Workspace Governance

This directory contains the Terraform port of the original Bicep template
(`infra/bicep/main.bicep`). It is wired into `azd` via `azure.yaml`:

```yaml
infra:
  provider: terraform
  path: infra/terraform
  module: main
```

## Files

| File | Purpose |
| --- | --- |
| `provider.tf` | `terraform { required_providers { azurerm ~> 4.14 } }` and provider features |
| `variables.tf` | All inputs (env name, location, GitHub App settings, principal id, optional `resource_token`) |
| `main.tf` | UAMI, Storage + container, Log Analytics, App Insights, Key Vault, Service Plan (FC1), Function App (Flex Consumption / Python 3.11), and three role assignments |
| `outputs.tf` | Outputs that azd writes back into `.azure/<env>/.env` (names match the original Bicep outputs) |
| `main.tfvars.json` | azd-managed parameter file. Uses `${VAR}` substitution from `.azure/<env>/.env` |
| `import.sh` | Helper that runs `terraform import` for every live resource so a switchover from the Bicep deployment is non-destructive |
| `.gitignore` | Keeps `.terraform/`, `*.tfstate`, and `*.auto.tfvars.json` out of the repo |

## Prerequisites

1. **Terraform CLI**
   ```bash
   brew install hashicorp/tap/terraform
   ```
2. **azd >= 1.10** and **Azure CLI**, both signed in (`az login` and
   `azd auth login`). azd's Terraform support is in beta and needs no feature
   flag ([Learn](https://learn.microsoft.com/azure/developer/azure-developer-cli/use-terraform-for-azd)).
3. **Resource group `rg-<environment name>`.** `main.tf` reads it but doesn't
   create it, so create it in the azd environment's subscription before the
   first `azd up` (see
   [Deploying the backend](../../docs/m365-agent.md#deploying-the-backend)).

## Migrating the existing `fwg-dev` deployment from Bicep to Terraform

The existing environment was provisioned by Bicep. Import its resources into
Terraform state, then check the plan before applying changes:

1. Go to the module folder and download the azurerm provider. There's no
   remote backend yet, so the state stays local.
   ```bash
   cd infra/terraform
   terraform init
   ```
2. Pin the existing resource-name token so generated names match what's live.
   It's already set in `.azure/fwg-dev/.env` through the `AZURE_RESOURCE_TOKEN`
   azd env var, and `import.sh` defaults to it. Verify:
   ```bash
   echo "Live token: xxxxxxxxxxxxx"
   ```
3. Import every live resource into local state:
   ```bash
   bash import.sh
   ```
4. Confirm the plan shows no drift, or only cosmetic drift:
   ```bash
   terraform plan -var-file=main.tfvars.json
   ```

Expected outcome: `terraform plan` should report **No changes** (or only
benign tag/setting drift such as `min_tls_version`). If it proposes
recreating anything, *do not apply*. Identify the differing attribute and
adjust `main.tf` to match the deployed resource before switching.

After a clean plan, set the resource token in the azd env so it survives
across `azd up` runs:

```bash
azd env set AZURE_RESOURCE_TOKEN xxxxxxxxxxxxx
```

Then you can deploy normally. `azd provision` runs `terraform apply`, and
`azd deploy api` zips `api/` and pushes it to the same Function App:

```bash
azd provision
azd deploy api
```

## Fresh deployment (new environment)

For a new environment, create its resource group before `azd up`:

```bash
azd env new <new-env-name> --subscription <your-subscription-id> --location <region>
az group create --subscription <your-subscription-id> --name rg-<new-env-name> --location <region>
azd up
```

The Terraform module will derive a fresh `resource_token` from a SHA-256 hash
of subscription id, resource group id, and environment name. Names will be
stable across runs once the env is provisioned (azd captures the output
`AZURE_RESOURCE_TOKEN` into `.azure/<env>/.env`).

## State

This module currently uses **local state** (`terraform.tfstate` next to the
files). For team use you should configure a remote backend, e.g.:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "<your tfstate account>"
    container_name       = "tfstate"
    key                  = "fwg-dev.tfstate"
  }
}
```

azd doesn't manage the backend for you - create the storage container yourself
and run `terraform init -migrate-state` after adding the block.

## Bicep is preserved

The original Bicep template lives untouched at `infra/bicep/`. To switch
back, change `azure.yaml`:

```yaml
infra:
  provider: bicep
  path: infra/bicep
  module: main
```

Then re-run `azd provision`. ARM is the source of truth, and resource names
remain stable across both providers when you use the same
`AZURE_RESOURCE_TOKEN`. Review the deployment before applying changes.

## Bicep and Terraform compared

| Aspect | Bicep | Terraform |
| --- | --- | --- |
| azd integration | GA | Beta (no feature flag) |
| Flex Consumption FC1 Function App | First-class via ARM | First-class via `azurerm_function_app_flex_consumption` (azurerm 4.x) |
| State | Stateless — ARM is the truth | Requires a state file or remote backend |
| Drift handling | `az deployment what-if` | `terraform plan` |
| Adopt existing live resources | n/a (already deployed by it) | Requires `terraform import` per resource (see `import.sh`) |
| Multi-cloud portability | Azure only | Azure / AWS / GCP — not relevant for this app |
| Verbosity | More compact for Azure | More boilerplate, more explicit |

Bicep is sufficient for this Azure-only backend. The Terraform port lets
teams use Terraform tooling, such as Sentinel, OPA, and drift detection
pipelines, without rewriting the infrastructure templates.
