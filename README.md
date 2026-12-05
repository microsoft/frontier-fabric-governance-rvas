# Agentic Governance Blueprint for Fabric

Use Git-reviewed manifests to manage Microsoft Fabric workspaces and extend governance
to items, access, the OneLake catalog, OneLake security, network rules, tenant settings,
and deployment pipelines. GitHub Copilot CLI, the Fabric MCP servers, and
[Skills for Fabric](https://github.com/microsoft/skills-for-fabric) help teams write
manifests, check policy, and repeat deployments.

> Treat the Fabric tenant as **declarative infrastructure**. Nothing exists unless a
> definition for it lives in `main` and was reviewed in a pull request. GitHub Actions
> applies most of it through a service principal that isn't a Fabric administrator or a
> capacity administrator. A person with the right role does the rest, such as labeling or
> certifying an item, activating a policy set, or updating dev from `main`.

## Who this is for

- **Platform engineers** standing up Fabric for a regulated enterprise.
- **Fabric admins** who want to move from ClickOps to Git-driven governance.
- **Data engineers** who need a safe, repeatable way to land lakehouses, warehouses,
  and notebooks inside a governance frame.

[`docs/persona-training-plan.md`](docs/persona-training-plan.md) gives each persona a
challenge order, Learn training, and a certification to aim for.

## What you'll learn

The RVAS (Real Value Acceleration Solutions) challenges build a PR-driven governance
plane. Choose the areas your team needs:

1. Workspace lifecycle (create / update / retire / drift detect)
2. Item lifecycle (lakehouse, notebook, warehouse, semantic model)
3. Domains, capacities, sensitivity labels, and who can certify items
4. Group-based access with expiring assignments and access reviews
5. Bronze/Silver/Gold (medallion) bootstrap with policy-correct defaults
6. Governed Fabric data agents over declared data sources they're cleared to read
7. Real-time audit and observability, with a governance report and alerts
8. Cross-environment promotion via Fabric deployment pipelines
9. OneLake catalog metadata: owners, descriptions, tags, and endorsement audits
10. OneLake security roles as code, with a dry run on each PR and a denied-read test
11. Network exfiltration guardrails: outbound access, inbound IP rules, and data shares
12. Tenant settings, capacity overrides, and Fabric policies as code, with drift reports
13. Purview Data Governance transition: inventory, gap register, RACI, and a pilot domain

Every challenge teaches you how to do the same job two ways:

- **Conversationally**, through the **Fabric MCP servers** and **Skills for Fabric** in
  GitHub Copilot CLI.
- **Declaratively**, through manifests + PRs + Actions, so the same operation is
  reviewable, auditable, and replayable.

## The learning path

```
┌──────────────────────────┐
│ 00 — Setup               │  Tenant, identity, MCP + Skills install
└────────────┬─────────────┘
             │
┌────────────▼─────────────┐
│ 01 — Workspace as code   │  PR → validate → OIDC provision → drift
└────────────┬─────────────┘
             │
             ├─────────────────────────────────┐
             │                                 │
┌────────────▼────────────────┐   ┌────────────▼────────────────┐
│ Governed control plane      │   │ Intelligent governance      │
├─────────────────────────────┤   ├─────────────────────────────┤
│ 02 — Items                  │   │ 05 — Medallion              │
│ 03 — Domains, capacities    │   │ 06 — Data agents            │
│      and labels             │   │ 07 — Audit & observability  │
│ 04 — Access & RBAC          │   │ 08 — Deployment pipelines   │
│ 09 — Catalog metadata       │   │ 13 — Purview transition     │
│ 10 — OneLake security       │   │                             │
│ 11 — Network guardrails     │   │                             │
│ 12 — Tenant settings        │   │                             │
└────────────┬────────────────┘   └────────────┬────────────────┘
             │                                 │
             └────────────────┬────────────────┘
                              │
                   ┌──────────▼──────────┐
                   │      Capstone       │
                   └─────────────────────┘
```

Challenges **02 → 13** build on Challenge **01**. Teams can work on them in parallel, in
any order their prerequisites allow; the **Capstone** integrates them all.

## Prerequisites

- A Fabric tenant where you're a Fabric administrator, and a capacity where
  you're a capacity administrator. Challenge 00 uses both roles, and later
  challenges say which steps need them.
- The capacity is an F SKU, F2 or larger, not a trial. Challenge 03 runs sbx,
  dev, and stg on one capacity and prd on another; in a lab, both can be the
  same capacity. For Task 6 or 7, Challenge 12 needs a capacity used only for
  that lab, with a person on your team as its capacity administrator.
- In Microsoft Entra ID, you can create app registrations and security groups,
  and a Privileged Role Administrator or Global Administrator can grant admin
  consent for Microsoft Graph application permissions.
- A GitHub organization on GitHub Enterprise Cloud where you can create private
  repositories. Required reviewers on environments in private repositories need
  Enterprise Cloud.
- A Copilot plan, with Copilot CLI allowed by your organization or enterprise
  policy.
- A workstation with Node.js 22 or later, Python 3.12 or later, Git, the Azure
  CLI (`az`), and the GitHub CLI (`gh`).
- A machine for a self-hosted GitHub Actions runner, with Python 3.12 or later
  (including `venv`) and the Azure CLI. Your workstation works for a lab.

The full prerequisite checklist lives in [`challenges/00-setup/challenge.md`](challenges/00-setup/challenge.md).

## How to run the RVAS

1. Make a private copy of this repo in the organization you'll use (Challenge 00, Task 1).
2. Complete **Challenge 00** to make your tenant + dev box RVAS-ready.
3. Complete **Challenge 01** to learn the core PR → validate → provision loop.
4. Pick one or more of **Challenges 02–13**, in an order their prerequisites allow.
5. Finish with the **Capstone**: a single PR that exercises every challenge you completed.

> **Facilitators / coaches / customer-engagement leads:** start from
> [`docs/delivery-guide.md`](docs/delivery-guide.md) for pre-flight checklists,
> sample agendas, per-challenge coaching cards, judging logistics, and the
> PR-driven model for evolving the blueprint after each delivery. For a
> customer-facing visual tour of the challenges, share
> [`docs/challenges-overview.md`](docs/challenges-overview.md).

Each folder has a `challenge.md` with lab instructions, success criteria, and
references. Challenge 13's folder also has `load_purview_export.ipynb`.

## Repo layout

```
.
├── README.md                       ← you are here
├── docs/                           ← cross-challenge reference material
│   ├── setup.md                    ← one-time operator runbook
│   ├── delivery-guide.md           ← facilitator runbook (agendas, coaching, retro)
│   ├── challenges-overview.md      ← customer-facing visual tour of the challenges
│   ├── workspace-approval-workflow.md
│   ├── mcp-and-skills.md           ← Fabric MCP + Skills install & usage
│   ├── identity-model.md           ← OIDC, federated credentials, SPN scopes
│   ├── troubleshooting.md          ← shared error catalog
│   ├── persona-training-plan.md    ← challenge order, Learn training, and certifications by persona
│   ├── governance-rules.md         ← naming, organization, and access-group rules
│   ├── copilot-studio-agent.md     ← Copilot Studio agent runbook
│   ├── m365-agent.md               ← Microsoft 365 agent (legacy)
│   ├── deployment-handoff.md       ← the governance agent's Azure deployment record
│   └── glossary.md                 ← Fabric + governance terms
├── challenges/
│   ├── 00-setup/
│   ├── 01-workspace-as-code/
│   ├── 02-items-as-code/
│   ├── 03-domains-capacities-sensitivity/
│   ├── 04-access-rbac-lifecycle/
│   ├── 05-medallion-bootstrap/
│   ├── 06-data-agent-governance/
│   ├── 07-audit-observability/
│   ├── 08-deployment-pipelines/
│   ├── 09-onelake-catalog-metadata/
│   ├── 10-onelake-security-as-code/
│   ├── 11-network-exfiltration-guardrails/
│   ├── 12-tenant-settings-policies-as-code/
│   ├── 13-purview-transition-assessment/
│   └── capstone/
├── data/                           ← Challenge 13's synthetic Purview export
├── schemas/                        ← JSON schemas (workspace today; item/access/... per challenge)
├── rules/                          ← declarative policy
├── scripts/                        ← validate, provision, drift (extended per challenge)
├── workspaces/                     ← Challenge 01 manifests
├── agent/                          ← Copilot Studio and Microsoft 365 agent packages
├── api/                            ← Azure Functions backend for the Microsoft 365 agent
├── infra/                          ← Bicep and Terraform for that backend
├── site/                           ← GitHub Pages site, built by `npm run build:site`
└── .github/
    ├── CODEOWNERS
    ├── pull_request_template.md
    └── workflows/                  ← validate.yml, provision.yml, drift.yml (+ more per challenge)
```

## Tools you'll use

| Tool | What it gives you | Used in |
|---|---|---|
| [Fabric Core MCP Server (remote)](https://learn.microsoft.com/rest/api/fabric/articles/mcp-servers/core-remote/overview-core-mcp-server) | Manages workspaces, workspace roles, folders, and items, plus OneLake shortcuts, data access roles, and settings, as the identity you sign in with | every challenge |
| [Fabric MCP Server (local)](https://learn.microsoft.com/rest/api/fabric/articles/mcp-servers/pro-dev-local/overview-local-mcp-server) | Offline API docs, OneLake files and tables, jobs, and Data Factory tools | 00, 02, 05, 08; optional in 12 |
| [Hosted OneLake MCP](https://learn.microsoft.com/fabric/onelake/onelake-hosted-mcp) (Preview) | Browses files, inspects table metadata, and manages directories in a Fabric item | 13; optional in 04 |
| [Data Warehouse MCP](https://learn.microsoft.com/fabric/data-warehouse/data-warehouse-mcp-server) (Preview) | Runs T-SQL against a warehouse or SQL analytics endpoint, as the signed-in user | 02, 10, 13 |
| [Microsoft MCP Server for IT Admins](https://learn.microsoft.com/graph/mcp-server/overview) | Reads and manages Microsoft Entra data and reads Intune data through Microsoft Graph, as the signed-in user | optional in 00, 01, 04 |
| [Skills for Fabric](https://github.com/microsoft/skills-for-fabric) | Skills for the OneLake catalog and search, Fabric policies, deployment pipelines, Git integration, variable libraries, medallion, Spark, SQL, Eventhouse, Eventstream, Activator, semantic models, Power BI reports, Fabric IQ, and ontologies, installed as Copilot CLI plugins | every challenge |
| GitHub Actions + OIDC | Identity-federated provisioning, validation, drift, audit, promotion | every challenge |
| Microsoft Purview | Sensitivity labels, DLP, audit, data agent activity, and the Purview export that Challenge 13 assesses | 03, 13; optional in 04, 06, 07 |

[`docs/mcp-and-skills.md`](docs/mcp-and-skills.md) gives each server's status and setup.

## Contributing back

Open a PR against `challenges/` to fix a gap or improve a lab. Every challenge should
demonstrate at least one MCP server **and** one Skill, and every change to policy or
schemas needs a CODEOWNERS review.

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) Microsoft Corporation.
