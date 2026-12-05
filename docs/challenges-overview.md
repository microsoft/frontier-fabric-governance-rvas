# Agentic Governance Blueprint for Fabric — Challenges at a Glance

> A visual, one-page-per-eye-movement tour of the challenges that make up
> the **Agentic Governance Blueprint for Fabric**. Use this deck-style document
> when introducing the blueprint to customers, sponsors, or new participants.

---

## 1. The blueprint in one picture

```mermaid
flowchart TD
    classDef foundation fill:#0B5394,stroke:#0B5394,color:#fff
    classDef core fill:#1155CC,stroke:#1155CC,color:#fff
    classDef governed fill:#0F9D58,stroke:#0F9D58,color:#fff
    classDef intelligent fill:#FF8A00,stroke:#FF8A00,color:#fff
    classDef capstone fill:#6A329F,stroke:#6A329F,color:#fff

    C00["🔐 00 — Setup<br/>Tenant · Identity · MCP · Skills"]:::foundation
    C01["📦 01 — Workspace as code<br/>PR → validate → provision → drift"]:::core

    C02["🧱 02 — Items as code<br/>Lakehouses · Notebooks · Warehouses"]:::governed
    C03["🌐 03 — Domains, capacities and sensitivity labels<br/>Subdomains · Capacities · Item labels"]:::governed
    C04["👥 04 — Access &amp; RBAC lifecycle<br/>Group-first · Expiring · JIT"]:::governed
    C05["🥇 05 — Medallion architecture bootstrap<br/>Bronze → Silver → Gold in one manifest"]:::intelligent
    C06["🤖 06 — Fabric data agent governance<br/>Declared sources · Label clearance · Instruction lint"]:::intelligent
    C07["📊 07 — Audit &amp; observability<br/>Eventhouse · Report · Activator"]:::intelligent
    C08["🚀 08 — Deployment pipelines<br/>dev → stg → prd · rollback"]:::intelligent
    C09["🏷️ 09 — OneLake catalog metadata<br/>Tags · Descriptions · Endorsement"]:::governed
    C10["🛡️ 10 — OneLake security as code<br/>Roles · Row and column access · Denied-read test"]:::governed
    C11["🚧 11 — Network exfiltration guardrails<br/>Outbound protection · IP rules · External shares"]:::governed
    C12["⚙️ 12 — Tenant settings and policies as code<br/>Settings · Capacity overrides · Fabric policies"]:::governed
    C13["🧭 13 — Purview Data Governance transition assessment<br/>Inventory · Gap register · Pilot"]:::intelligent

    CAP["🏆 Capstone<br/>One business scenario, end-to-end"]:::capstone

    C00 --> C01
    C01 --> C02
    C01 --> C03
    C01 --> C04
    C01 --> C07
    C01 --> C11
    C02 --> C05
    C02 --> C10
    C03 --> C05
    C03 --> C12
    C04 --> C06
    C04 --> C10
    C04 --> C13
    C05 --> C08
    C05 --> C09
    C08 --> C06
    C09 --> C13

    C02 --> CAP
    C03 --> CAP
    C04 --> CAP
    C05 --> CAP
    C06 --> CAP
    C07 --> CAP
    C08 --> CAP
    C09 --> CAP
    C10 --> CAP
    C11 --> CAP
    C12 --> CAP
    C13 --> CAP
```

**Legend**

| Color | Layer | What you get |
|---|---|---|
| 🟦 Navy | **Foundation** | Identity + tooling — the prerequisite for everything else |
| 🟦 Blue | **Core loop** | The PR-driven control plane that all other challenges extend |
| 🟩 Green | **Governed control plane** | Items, domains, labels, RBAC, catalog metadata, OneLake security, network rules, and tenant settings — the "front door" governance |
| 🟧 Orange | **Intelligent governance** | Medallion, agents, observability, promotion, and the Purview Data Governance transition |
| 🟪 Purple | **Capstone** | Integration across the team's chosen subset |

---

## 2. The challenges, one card each

### 🔐 00 — Setup
> Tenant, identity, and tooling are wired up. The agent can talk to Fabric.

| | |
|---|---|
| **Outcome** | Your tenant is ready for workspace-as-code. A private copy of this repository signs in to Fabric as a least-privilege service principal through OpenID Connect (OIDC), with no stored secret, and Copilot CLI has the Fabric MCP servers and Skills working. The copy also holds a baseline of your tenant settings. |
| **Duration** | 120–150 min |
| **Depends on** | — |
| **Customer value** | Automation without long-lived secrets; auditable identity configuration. |

---

### 📦 01 — Workspace as code
> Nothing exists in the tenant unless a YAML manifest for it lives in `main`.

| | |
|---|---|
| **Outcome** | Your Fabric workspaces are created and changed only through pull requests against YAML manifests, and a daily drift check reports changes made anywhere else. |
| **Duration** | 90–120 min |
| **Depends on** | 00 |
| **Customer value** | Auditable workspace lifecycle; drift checks support a "no ClickOps" policy. |

---

### 🧱 02 — Items as code
> Governance reaches inside the workspace: every lakehouse, notebook, warehouse is declared.

| | |
|---|---|
| **Outcome** | Item manifests with per-kind naming, description, owner, and sensitivity rules. Validator + provisioner extended. |
| **Duration** | 150–210 min |
| **Depends on** | 00, 01 |
| **Customer value** | Declared lakehouse ownership instead of "mystery lakehouses"; item-naming and secret-hygiene rules enforced at PR time. |

---

### 🌐 03 — Domains, capacities and sensitivity labels
> Every workspace lands in the right subdomain and on the right capacity, and its items carry the right label.

| | |
|---|---|
| **Outcome** | Every workspace sits in the subdomain and on the capacity its manifest declares, and only a PR changes either. Its items carry at least the label the manifest declares, applied by a domain default label or by people with label rights, and a nightly scan proves it. Production runs on its own capacity, both capacities have surge protection, Finance's domain admins choose who certifies Finance items, and a DLP policy for Highly Confidential items runs in simulation mode. |
| **Duration** | 180–240 min |
| **Depends on** | 00, 01 |
| **Customer value** | Chargeback accuracy, Purview-aligned classification, region/capacity allow-lists. |

---

### 👥 04 — Access & RBAC lifecycle
> Group-first, expiring assignments, JIT break-glass, quarterly access reviews.

| | |
|---|---|
| **Outcome** | Role assignments and workspace identities declared in `access/`; a quarterly review PR or issue per workspace that also lists OneLake security role members and item shares; break-glass grants that expire on their own; an alert a week before a time-bound grant expires. |
| **Duration** | 150–210 min |
| **Depends on** | 00, 01 |
| **Customer value** | Role assignments tracked in manifests; access reviews handled through PRs. |

---

### 🥇 05 — Medallion architecture bootstrap
> One manifest declares a governed bronze, silver, and gold medallion, checked on every pull request.

| | |
|---|---|
| **Outcome** | One manifest declares the bronze, silver and gold layers of `dev-fin-revenue`: three lakehouses, the notebooks that fill them, gold materialized lake views and a Direct Lake semantic model. Validation blocks a gold item below the gold metadata minimum, constraints check gold's rows at each refresh, schedules keep gold current, and the drift report audits endorsement. Impact analysis shows what reads gold before a change to it merges. |
| **Duration** | 240–330 min |
| **Depends on** | 00, 01, 02, 03 |
| **Customer value** | Governed medallion declared in one manifest, with tier-specific rules. |

---

### 🤖 06 — Fabric data agent governance
> Natural-language Q&A agents, but only over declared sources the agent is cleared to read, with linted instructions.

| | |
|---|---|
| **Outcome** | Production data agents exist only as reviewed manifests. Validation blocks undeclared sources and sources labeled above the agent's clearance, drift reports unmanaged agents, and the repo keeps dated reviews of the AI tenant settings. |
| **Duration** | 210–300 min |
| **Depends on** | 00, 01, 02, 03, 04, 05, 08 |
| **Customer value** | Business-user self-service Q&A over declared sources, with dated reviews of the AI tenant settings. |

---

### 📊 07 — Audit & observability
> Every governance event lands in an Eventhouse, surfaces in Power BI, trips Activator alerts.

| | |
|---|---|
| **Outcome** | GitHub and Fabric governance events land in one Eventhouse, `eh_gov_audit`. A Governance Health report shows pull request throughput, provisioning, drift, Fabric item changes and access. Activator emails the governance team when a control slips, a new external data share appears or a capacity becomes overloaded. |
| **Duration** | 390–480 min |
| **Depends on** | 00, 01 |
| **Customer value** | Governance events in one place, with alerts when a control slips. |

---

### 🚀 08 — Deployment pipelines
> dev → stg → prd promotion via Fabric pipelines, gated by PR labels and the same environment approval.

| | |
|---|---|
| **Outcome** | Pipeline declared in `pipelines/`; label-driven promotion of the medallion to stg, then to prd after a `production` approval; rollback by reverting the merge and promoting the revert; per-stage shortcuts through a variable library. |
| **Duration** | 300–420 min |
| **Depends on** | 00, 01, 02, 03, 05 |
| **Customer value** | Repeatable, auditable production releases with a rollback flow. |

---

### 🏷️ 09 — OneLake catalog metadata
> Set tags and descriptions from manifests and audit endorsement.

| | |
|---|---|
| **Outcome** | Tag taxonomy and item metadata as code; endorsement audited from the scanner; a PR check for metadata coverage. |
| **Duration** | 120–180 min |
| **Depends on** | 00, 01, 02, 03, 05 |
| **Customer value** | An accurate OneLake catalog, now that Fabric holds the metadata people use to find and trust data. |

---

### 🛡️ 10 — OneLake security as code
> Manage OneLake data access roles from manifests and prove a denied read fails.

| | |
|---|---|
| **Outcome** | OneLake security roles declared in YAML, applied from a merged PR with an ETag, tested with a denied read, and checked for drift. |
| **Duration** | 180–240 min |
| **Depends on** | 00, 01, 02, 04 |
| **Customer value** | Table, row, and column access kept in one reviewed place, with a test that proves it holds. |

---

### 🚧 11 — Network exfiltration guardrails
> Block unapproved data movement and prove each control with a failed copy.

| | |
|---|---|
| **Outcome** | Outbound access protection, inbound IP rules and the external data share allow list declared in YAML; a tenant share audit; a decision on tenant-level Private Link. |
| **Duration** | 180–240 min |
| **Depends on** | 00, 01 |
| **Customer value** | Data kept from leaving through notebooks, shortcuts, and shares, with evidence that each block works. |

---

### ⚙️ 12 — Tenant settings and policies as code
> Manage tenant settings from YAML, catch portal drift, and block unapproved item types.

| | |
|---|---|
| **Outcome** | Tenant settings and capacity overrides applied from YAML; a nightly drift report; a Fabric policy that blocks an item type. |
| **Duration** | 120–180 min |
| **Depends on** | 00, 01, 03 |
| **Customer value** | Every tenant-wide switch reviewed in a PR, and portal changes noticed. |

---

### 🧭 13 — Purview Data Governance transition assessment
> Inventory Purview Data Governance, sort it into four buckets, and pilot one domain in Fabric.

| | |
|---|---|
| **Outcome** | An inventory, a gap register with owners and decisions, a steward RACI and a one-domain pilot. |
| **Duration** | 180–240 min |
| **Depends on** | 00, 01, 02, 03, 04, 05, 09 |
| **Customer value** | A decision on what moves to Fabric, what stays in Purview, and what needs a bridge before 2027-11-12. |

---

### 🏆 Capstone — End-to-end integration
> One PR (or short stacked series) exercises every challenge the team completed.

| | |
|---|---|
| **Outcome** | Realistic business scenario shipped through the governance plane; demo of artifacts vs. rubric. |
| **Duration** | 240–360 min |
| **Depends on** | any 5+ challenges |
| **Customer value** | An end-to-end demonstration of governed delivery on the team's own data. |

---

## 3. The four governance layers

```mermaid
flowchart LR
    classDef foundation fill:#0B5394,stroke:#0B5394,color:#fff
    classDef core fill:#1155CC,stroke:#1155CC,color:#fff
    classDef governed fill:#0F9D58,stroke:#0F9D58,color:#fff
    classDef intelligent fill:#FF8A00,stroke:#FF8A00,color:#fff

    subgraph L1["Layer 1 · Foundation"]
        direction TB
        F00["00 — Setup"]:::foundation
    end
    subgraph L2["Layer 2 · Core loop"]
        direction TB
        F01["01 — Workspace as code"]:::core
    end
    subgraph L3["Layer 3 · Governed control plane"]
        direction TB
        F02["02 — Items"]:::governed
        F03["03 — Domains, capacities and labels"]:::governed
        F04["04 — Access &amp; RBAC"]:::governed
        F09["09 — Catalog metadata"]:::governed
        F10["10 — OneLake security"]:::governed
        F11["11 — Network guardrails"]:::governed
        F12["12 — Tenant settings"]:::governed
    end
    subgraph L4["Layer 4 · Intelligent governance"]
        direction TB
        F05["05 — Medallion"]:::intelligent
        F06["06 — Data agents"]:::intelligent
        F07["07 — Audit &amp; observability"]:::intelligent
        F08["08 — Deployment pipelines"]:::intelligent
        F13["13 — Purview transition"]:::intelligent
    end

    L1 --> L2 --> L3 --> L4
```

---

## 4. Customer outcomes mapped to challenges

| Customer outcome | Delivered by |
|---|---|
| **Detect out-of-band workspaces** | 01 + nightly drift |
| **Least-privilege controls on production data** | 04 (RBAC) + 10 (OneLake security) + 03 (sensitivity) + 06 (agents) |
| **Faster medallion delivery for new business lines** | 05 + 02 |
| **Target: audit pack for regulators in < 1 day** | 07 (KQL store + report) |
| **Repeatable, reversible production releases** | 08 (pipelines + rollback) |
| **Governed AI-assisted Q&A over enterprise data** | 06 + 03 + 04 |
| **Chargeback accuracy by domain / cost center** | 03 + 07 |
| **Find and trust data in the OneLake catalog** | 09 + 03 |
| **Block data exfiltration** | 11 |
| **Review every tenant-wide switch** | 12 + 00 (settings baseline) |
| **Plan the move off Purview Data Governance before 2027-11-12** | 13 + 09 |
| **No long-lived secrets in CI/CD** | 00 (OIDC) — runs through all challenges |

---

## 5. Suggested adoption paths

Pick the path that matches your starting point. All paths start with
challenges 00 and 01. The [persona training plan](persona-training-plan.md)
adds the Learn training and certification for each path's persona.

### Path A — Regulated enterprise, governance-first

```mermaid
flowchart LR
    A0(["00<br/>Setup"]) --> A1(["01<br/>Workspaces"])
    A1 --> A11(["11<br/>Network"])
    A11 --> A3(["03<br/>Domains·Labels"])
    A3 --> A4(["04<br/>RBAC"])
    A4 --> A7(["07<br/>Audit"])
    A7 --> A2(["02<br/>Items"])
    A2 --> A5(["05<br/>Medallion"])
    A5 --> A9(["09<br/>Catalog"])
    A9 --> A13(["13<br/>Transition"])
    A13 --> AC(["Capstone"])
```
**Story:** "We need to prove control before we scale workloads."
Takes items and the medallion (02 and 05) once the control plane is hardened, then catalogs them (09) and runs the Purview transition assessment (13).

### Path B — Data-platform team, delivery-first

```mermaid
flowchart LR
    B0(["00<br/>Setup"]) --> B1(["01<br/>Workspaces"])
    B1 --> B2(["02<br/>Items"])
    B2 --> B3(["03<br/>Domains·Labels"])
    B3 --> B5(["05<br/>Medallion"])
    B5 --> B8(["08<br/>Pipelines"])
    B8 --> BC(["Capstone"])
    BC -. second wave .-> B4(["04<br/>RBAC"])
    B4 --> B10(["10<br/>OneLake security"])
    B10 --> B7(["07<br/>Audit"])
```
**Story:** "We need to ship a governed medallion stack for a new business line by Q-end."
Takes 03 before 05, which uses its finance domain, and adds access (04 and 10) and audit (07) in a second wave.

### Path C — AI-forward enterprise

```mermaid
flowchart LR
    C0(["00<br/>Setup"]) --> C1(["01<br/>Workspaces"])
    C1 --> C2(["02<br/>Items"])
    C2 --> C3(["03<br/>Labels"])
    C3 --> C12(["12<br/>Tenant settings"])
    C12 --> C4(["04<br/>RBAC"])
    C4 --> C10(["10<br/>OneLake security"])
    C10 --> C5(["05<br/>Medallion"])
    C5 --> C8(["08<br/>Pipelines"])
    C8 --> C6(["06<br/>Data Agents"])
    C6 --> CC(["Capstone"])
```
**Story:** "We want governed Copilot-style Q&A over our data, and we need the
guardrails *before* the first agent ships."
Takes 05 and 08 before 06, which needs the gold lakehouse and semantic model in `prd-fin-revenue`.

### Path D — Full blueprint (multi-week)

00 → 01 → (02 + 03 + 04 + 11 in parallel by sub-teams) → (05 + 07 + 10 + 12 in parallel) → 08 → (06 + 09) → 13 → Capstone

For a week-by-week plan, see section 4.3 of the [delivery guide](delivery-guide.md).

---

## 6. Skills × Challenges matrix

| Skill / MCP | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Fabric Core MCP Server** (remote) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Fabric MCP Server** (local) | ✅ |   | ✅ |   |   | ✅ |   |   | ✅ |   |   |   | ✳️ |   |
| **Hosted OneLake MCP** (Preview) |   |   |   |   | ✳️ |   |   |   |   |   |   |   |   | ✅ |
| **Data Warehouse MCP** (Preview) |   |   | ✅ |   |   |   |   |   |   |   | ✅ |   |   | ✅ |
| **Microsoft MCP Server for IT Admins** (optional) | ✳️ | ✳️ |   |   | ✳️ |   |   |   |   |   |   |   |   |   |
| `onelake-catalog-cli` | ✅ | ✅ |   | ✅ | ✅ | ✅ | ✳️ |   |   | ✅ |   |   | ✅ | ✅ |
| `search-consumption-cli` |   |   |   |   |   |   |   |   |   | ✳️ |   |   |   |   |
| `fabric-policies-cli` |   |   |   |   |   |   |   |   |   |   |   | ✳️ | ✅ |   |
| `deployment-pipelines-authoring-cli` |   |   |   |   |   |   |   |   | ✅ |   |   |   |   |   |
| `git-integration-operations-cli` |   |   |   |   |   |   |   |   | ✅ |   |   |   |   |   |
| `variable-library-cli` |   |   |   |   |   |   |   |   | ✅ |   |   |   |   |   |
| `e2e-medallion-architecture` |   |   |   |   |   | ✅ |   |   |   |   |   |   |   |   |
| `spark-cli` |   |   | ✅ |   |   | ✅ |   |   |   |   | ✳️ | ✅ |   | ✅ |
| `sqldw-cli` |   |   | ✅ |   |   |   |   |   |   |   | ✅ |   |   | ✅ |
| `sqldb-cli` |   |   |   |   |   |   |   |   |   |   |   |   | ✅ |   |
| `eventhouse-cli` |   |   |   |   | ✅ |   |   | ✅ |   |   |   |   |   |   |
| `eventstream-cli` |   |   |   |   |   |   |   | ✅ |   |   |   |   |   |   |
| `activator-cli` |   |   |   |   | ✅ |   |   | ✅ |   |   |   |   |   |   |
| `semantic-model-authoring` |   |   |   | ✳️ |   | ✅ |   | ✅ |   |   |   |   |   |   |
| `powerbi-report-cli` |   |   |   | ✳️ |   |   |   | ✅ |   |   |   |   |   |   |
| `fabriciq` |   |   |   |   |   |   | ✅ |   |   |   |   |   |   |   |
| `ontology-cli` |   |   |   |   |   |   | ✳️ |   |   |   |   |   |   |   |
| **GitHub Actions + OIDC** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Microsoft Purview** |   |   |   | ✅ | ✳️ |   | ✳️ | ✳️ |   |   |   |   |   | ✅ |

✅ = used in core tasks · ✳️ = used in stretch goals / optional paths

Every Skill in the table comes with the `fabric-skills` plugin, except `powerbi-report-cli`, which comes with `powerbi-authoring`. [`docs/mcp-and-skills.md`](mcp-and-skills.md) gives each server's status and how to add it.

---

## 7. What "done" looks like — maturity journey

```mermaid
timeline
    title Customer maturity progression
    section Foundation
        Day 0 : Empty tenant, ad-hoc ClickOps
    section After 00 + 01
        Week 1 : Identity wired, OIDC live<br/>Workspaces created via PR<br/>Drift detected nightly
    section After 02 + 03 + 04 + 11
        Week 3 : Items, domains, labels, RBAC, and network rules<br/>all flow through PRs<br/>Quarterly access reviews automated
    section After 05 + 07 + 10 + 12
        Week 5 : Medallion declared in one manifest<br/>Governance report and Activator alerts<br/>OneLake security roles and tenant settings as code
    section After 08 + 06 + 09
        Week 7 : dev → stg → prd promotion via pipelines<br/>Rollback by reverting the merge<br/>Governed data agents live<br/>Catalog metadata as code
    section After 13
        Week 8 : Purview Data Governance inventory and gap register<br/>One domain piloted in Fabric
    section Capstone
        Week 9 : One business scenario<br/>delivered end-to-end<br/>through the customer's own governance plane
```

---

## 8. Talking points for executive briefings

Use these four sentences when you have **30 seconds**:

> *"We treat the Fabric tenant as declarative infrastructure. Every workspace,
> item, role assignment, label, agent, and promotion is a YAML file in Git,
> reviewed via Pull Request, applied by a service principal with no long-lived
> secrets. AI agents help authors and reviewers move faster — they never bypass
> the gate. The blueprint's challenges take a team from an empty
> tenant to a fully governed control plane over several weeks."*

When you have **3 minutes**, add:

- **Identity** is federated (OIDC) — no client secrets anywhere in CI/CD.
- **The validator** uses the same code path locally and in CI.
- **Drift** runs nightly; out-of-band changes surface as GitHub issues.
- **Skills for Fabric** support medallion, eventhouse, Power BI, Activator,
  catalog, and deployment pipeline tasks within the PR workflow.
- **Customer feedback** becomes PRs that add or adapt challenges after each
  delivery.

---

## 9. Pointers for deeper reading

| If you want… | Open |
|---|---|
| The participant-facing labs | [`challenges/`](../challenges/) |
| The facilitator runbook | [`docs/delivery-guide.md`](delivery-guide.md) |
| The identity / OIDC design | [`docs/identity-model.md`](identity-model.md) |
| The Workspace-as-code design reference | [`docs/workspace-approval-workflow.md`](workspace-approval-workflow.md) |
| The MCP + Skills install and usage guide | [`docs/mcp-and-skills.md`](mcp-and-skills.md) |
| The shared error catalog | [`docs/troubleshooting.md`](troubleshooting.md) |
| Fabric / governance terms | [`docs/glossary.md`](glossary.md) |
| The one-time tenant and repository setup | [`docs/setup.md`](setup.md) |
| Challenge order, Learn training, and certifications by persona | [`docs/persona-training-plan.md`](persona-training-plan.md) |
| The naming, organization, and access-group rules | [`docs/governance-rules.md`](governance-rules.md) |
| The Microsoft 365 declarative agent (legacy option) | [`docs/m365-agent.md`](m365-agent.md) |
| The Copilot Studio agent runbook | [`docs/copilot-studio-agent.md`](copilot-studio-agent.md) |
| The governance agent's Azure deployment record | [`docs/deployment-handoff.md`](deployment-handoff.md) |
