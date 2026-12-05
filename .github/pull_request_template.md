## Change summary

- **Type:** Workspace / Item / Domain / Capacity / Access / Medallion / Agent / Audit / Pipeline / Catalog / OneLake security / Network / Tenant / Other
- **Challenge:** 01 / 02 / 03 / 04 / 05 / 06 / 07 / 08 / 09 / 10 / 11 / 12 / 13 / capstone
- **Business purpose:**
- **Manifest(s) touched:**

## Workspace-specific (PRs that add or change `workspaces/*.yaml`)

- **Environment:** dev / stg / prd / sbx
- **Owner group(s):**
- **Capacity:**
- **Domain:**
- **Sensitivity label:**

## Checklist

- [ ] Manifest follows the naming convention enforced by `rules/policy.yaml`.
- [ ] At least 2 owners, including a Group with the Admin role (at least 2 Group owners in prd); Group preferred over User.
- [ ] Capacity and domain are approved in `rules/policy.yaml` and, from Challenge 03 on, have manifests in `capacities/` and `domains/`.
- [ ] Description is at least 30 characters and explains the business purpose.
- [ ] Reviewed cost-center, region, and sensitivity label.
- [ ] If this PR introduces a new resource kind, the matching challenge has been read.

The **validate** workflow posts a sticky comment with each rule's pass/fail result.
See the relevant challenge under `challenges/` for instructions.
