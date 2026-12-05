# Capstone — End-to-end integration

> **Outcome:** a single Pull Request, opened by your team, exercises every
> challenge you completed — workspace, items, domain, label, access, medallion,
> agent, audit, promotion, catalog, OneLake security, network, tenant settings,
> transition assessment — and you can prove it all worked from the Governance
> Health report.

## Goal

Pick a realistic business scenario and implement it through your governance workflow
in one coordinated PR (or a short series of stacked PRs). Then demo the artifacts
to the judges:

1. Manifests committed.
2. Validate workflow green.
3. Provision workflow green (with the `production` environment gate visibly approved).
4. Live Fabric resources matching the manifests.
5. Governance Health report showing the new activity.
6. Drift detector showing zero drift.
7. (Bonus) An Activator alert that fired on something interesting.

## Suggested scenario

> **"Finance Revenue Reporting goes live in production"**
>
> A new business line in Finance needs to ship certified revenue reporting
> across dev → stg → prd in two weeks. They need to ingest ERP invoices into a
> bronze lakehouse, dedup + standardize in silver, build a certified gold
> semantic model, and expose a Fabric data agent for executives.

Adapt the scenario to your team while keeping the PR focused on one business need.

## Required artifacts

| # | Artifact | Challenge(s) |
|---|---|---|
| 1 | `workspaces/dev-fin-revenue.yaml`, `workspaces/stg-fin-revenue.yaml`, `workspaces/prd-fin-revenue.yaml` | 01, 02, 03, 05 |
| 2 | `domains/dom-fin-corp.yaml`, `capacities/<your-capacity>.yaml` | 03 |
| 3 | `items/dev-fin-revenue/lh_bronze_revenue.yaml`, `lh_silver_revenue.yaml`, `lh_gold_revenue.yaml` | 02, 05 |
| 4 | `items/dev-fin-revenue/sm_gold_revenue.yaml` (Certified) + the deployed model certified in `prd-fin-revenue` | 02, 05, 08 |
| 5 | `access/<workspace>.yaml` for each workspace, group-first, expiring user bindings | 04 |
| 6 | `medallion/finance-revenue.yaml` | 05 |
| 7 | `agents/agent-finance-revenue-qa.yaml` + instructions file | 06 |
| 8 | Eventhouse + Eventstream + `rpt_governance_health` report already provisioned in `dev-plt-gov-audit` | 07 |
| 9 | `pipelines/finance-revenue.yaml` + one merged PR labeled `promote/stg`, then `promote/prd` | 08 |
| 10 | `catalog/tags.yaml`, `catalog/<workspace>.yaml` + a dated report in `catalog/reports/` | 09 |
| 11 | `onelake-security/<workspace>/<item>.yaml` + denied-read test results in `onelake-security/tests/` | 10 |
| 12 | `network/<workspace>.yaml`, `network/external-shares.yaml` + evidence in `network/evidence/` | 11 |
| 13 | `tenant/settings.yaml`, `policies/lab-item-creation/policySet.json` (or `tenant/capacities/<capacity>.yaml` on the GA route) + the drift report's `## Tenant settings` section | 12 |
| 14 | `transition/inventory.csv`, `transition/gaps.md`, `transition/raci.md`, `transition/pilot/pilot.md` | 13 |

You don't have to complete every row; finishing any 5 is a strong submission.

## Judging rubric

100 points total.

| Area | Points | What we look for |
|---|---|---|
| **Correctness** | 25 | Manifests pass validate; resources actually exist; labels and endorsement applied. |
| **Coverage** | 20 | Number of challenge areas integrated into the PR chain. |
| **Governance discipline** | 20 | No portal clicks beyond the steps the challenges document; drift = 0. |
| **MCP + Skills usage** | 15 | Evidence the team used both Fabric MCP and at least 2 Skills in the workflow. |
| **Observability** | 10 | Governance Health report reflects this scenario's activity; at least one Activator alert wired. |
| **Story** | 10 | Demo explains the business benefit as well as the implementation. |

## Demo expectations

A ~10-minute walkthrough that includes:

1. The original PR (open in GitHub).
2. The sticky validate comment (passing).
3. The provision run (with environment approval timestamp).
4. The Fabric portal (showing the workspaces and items).
5. The Governance Health report (one filter on the team's repository).
6. The agent answering a sample question.
7. Optional: an injected drift event, with the detector catching it.

## Stretch goals

- Demonstrate the **rollback** flow on prd (Challenge 08).
- Demonstrate the **break-glass** access path (Challenge 04) with the
  automatic expiry follow-up PR.
- Show a dated review of data agent use in Microsoft Purview (Challenge 06
  stretch goal).
- Add a rule of the team's own, one no challenge enforces yet, to
  `rules/items.yaml`, or to `rules/policy.yaml` and its copy `api/policy.yaml`,
  with a manifest that passes it and one that fails it.

## References

Every previous challenge — keep them open in tabs during the capstone.
