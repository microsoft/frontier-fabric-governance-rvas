# Challenge 13 — Purview Data Governance transition assessment

> **Outcome:** An inventory of what your organization uses in Purview Data Governance, with each construct in one of four buckets, a gap register with owners and decisions, a steward RACI, and one domain piloted in Fabric with its acceptance results.

## Why this challenge exists

Purview Data Governance is retiring; support ends 12 November 2027 ([Learn](https://learn.microsoft.com/purview/data-governance-overview)). The retirement covers Unified Catalog and the classic data governance capabilities (formerly Azure Purview). Purview as a whole stays, and its data security and compliance capabilities aren't affected. You can't create new accounts, and existing accounts are in maintenance mode until support ends.

Purview remains the security and compliance layer. Only sensitivity labels, protection policies and DLP need Purview licensing; everything else works with a Fabric license.

Microsoft's transition guidance sets the goal: "The goal is not to copy every Purview object across. It is to preserve each governance outcome, its owner, its control, and its evidence, while taking advantage of Fabric-native capabilities." It also warns that "external metadata scanning, glossary and CDE depth, data quality workflows, and broad policy coverage are not one-to-one replacements today" ([Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422)). "Customers with contractual obligations and in highly regulated industries should engage with their Microsoft account team early" ([Tech Community](https://techcommunity.microsoft.com/blog/microsoft-security-blog/a-next-step-in-the-evolution-of-the-microsoft-data-governance-strategy/4572227)).

This challenge turns that guidance into files reviewed in Git: an inventory, a gap register, a RACI and a pilot with acceptance criteria. It builds on the catalog manifest from [challenge 09](../09-onelake-catalog-metadata/challenge.md).

## Learning objectives

1. Load a Purview Data Governance export into a Fabric lakehouse.
2. Count the governance constructs your organization uses, and record what the export doesn't contain.
3. Place each construct in one of four buckets (move now, coexist, bridge or redesign) and cite a source for each decision.
4. Record each gap with an owner role and a decision, and check the files in CI.
5. Map Purview owners and approvers to Fabric roles in a RACI.
6. Pilot one domain with a producer, a consumer and a denied identity, and list a Purview object as retirable only when its acceptance criteria pass.

## Prerequisites

- [Challenge 00](../00-setup/challenge.md), [01](../01-workspace-as-code/challenge.md), [02](../02-items-as-code/challenge.md), [03](../03-domains-capacities-sensitivity/challenge.md), [04](../04-access-rbac-lifecycle/challenge.md), [05](../05-medallion-bootstrap/challenge.md) and [09](../09-onelake-catalog-metadata/challenge.md) completed.
- The pilot uses `prd-fin-revenue`, which [challenge 03](../03-domains-capacities-sensitivity/challenge.md) declares and [challenge 08](../08-deployment-pipelines/challenge.md) fills through its deployment pipeline. Task 6 runs challenge 05's gold notebook there, and that notebook reads `lh_silver_revenue`, so the workspace needs the silver lakehouse with data as well as the gold layer. If you don't have that, pilot in `dev-fin-revenue` and use its `dev` groups and files. Task 6 says what changes for its catalog manifest.
- [Challenge 10](../10-onelake-security-as-code/challenge.md) is optional. Its denied-read test is the model for Task 6.
- A sandbox workspace for the export, `sbx-plt-purview-assess`, with a lakehouse named `purview_export` that has schemas enabled.
- Someone who can certify items in Fabric (the certifier). The certifier needs write permission on `sm_gold_revenue` and `lh_gold_revenue` ([Learn](https://learn.microsoft.com/fabric/fundamentals/endorsement-promote-certify)) and must belong to a security group named in the tenant's certification setting: "This field accepts security groups only. You can't enter named users." ([Learn](https://learn.microsoft.com/fabric/admin/endorsement-certification-enable)).
- Two test users: `no-access-test@contoso.com`, with no access to `prd-fin-revenue`, and `fin-reader-test@contoso.com`.
- For a real export (optional): the Data Governance Administrator role in Purview.

The sandbox goes in a new subdomain, because challenge 03 gives `dom-plt-data` only `sdm-plt-sample`. Add this entry under `subdomains:` in `domains/dom-plt-data.yaml`:

```yaml
- name: sdm-plt-shared
  displayName: Shared
  description: Shared platform workspaces, such as assessment sandboxes.
```

Save this manifest as `workspaces/sbx-plt-purview-assess.yaml`, and merge both files in one pull request through the challenge 01 flow. The provision workflow runs `apply_domains.py` before `provision.py`, so the subdomain exists when the workspace is assigned to it.

```yaml
name: sbx-plt-purview-assess
environment: sbx
team: plt
domain: dom-plt-data
subDomain: sdm-plt-shared
description: Restricted sandbox where the data platform team loads the Purview Data Governance export to assess the move to Fabric.
capacity: contosononprodf2
region: northeurope
sensitivityLabel: Confidential
costCenter: CC-1001
owners:
  - principalType: Group
    identifier: 44444444-4444-4444-4444-444444444444
    role: Admin
    groupName: grp_fabric_sbx_plt_admin
  - principalType: Group
    identifier: 77777777-7777-7777-7777-777777777777
    role: Member
    groupName: grp_fabric_sbx_plt_member
```

Replace the identifiers with the object IDs of your groups. `.venv/bin/python scripts/validate.py` must report `**Overall:** ✅ PASS`.

To install the Core MCP server and the Skills, run from a terminal:

```bash
copilot mcp add --transport http fabric https://api.fabric.microsoft.com/v1/mcp/core
copilot plugin marketplace add microsoft/skills-for-fabric
copilot plugin install fabric-skills@fabric-collection
```

In a Copilot CLI session, `/mcp add` adds the server too.

## Tasks

### Task 1 — Load the Purview export

Self-serve analytics publishes Unified Catalog metadata to a Fabric lakehouse or an ADLS Gen2 account. The repo's `data/purview-export/` folder holds a synthetic export for a fictional Contoso tenant: 27 CSV files modeled on the self-serve analytics data model. Work through the challenge with it, then repeat the assessment on your real export. A real export has a different shape: Delta Parquet files in PascalCase folders under `DomainModel`, and some column names differ from the synthetic files.

Check the workspace first. In a Copilot CLI session:

```text
Use list_items to list the items in the sbx-plt-purview-assess workspace.
```

The list includes the `purview_export` lakehouse and its SQL analytics endpoint. Then load the files:

1. In `purview_export`, create a folder named `purview-export` under `Files` and upload every CSV file from `data/purview-export/`.
2. Import `load_purview_export.ipynb` from this challenge's folder into the workspace.
3. Pin `purview_export` as the notebook's default lakehouse. If a session is running, restart it.
4. Run all cells.

The notebook writes one Delta table per file to the `dbo` schema and ends with:

```text
Loaded 27 of 27 tables.
Every table loaded.
```

`custom_access_use_case` is empty by design. A missing file or any other empty table raises an error that names it. Rerunning the notebook replaces the tables.

Task 6 pilots one slice of this export: the Revenue subdomain of Corporate Finance, the Revenue reporting data product, the assets `fact_revenue` and `sm_gold_revenue`, the glossary terms Revenue, Recognized revenue and Deferred revenue, the critical data element Revenue amount, the quality rule "Revenue amount is not empty" and the data product's access policy set.

> **Preview** (checked 2026-12-12): Solution integrations, the Purview portal page where self-serve analytics is set up — [Learn](https://learn.microsoft.com/purview/unified-catalog-self-serve-analytics). GA route: the synthetic export in `data/purview-export/`.

**Real export (optional).** A Data Governance Administrator turns on self-serve analytics:

1. In `purview_export`, select Properties on `Files` and copy its URL. Add the name of the folder Purview should write to at the end of the URL.
2. In the Purview portal, select Settings, then select Unified Catalog, then select Solution integrations (preview). Configure self-serve analytics with the folder URL.
3. Grant the Purview managed identity Contributor access to the workspace. In this repo, that's a binding in `access/sbx-plt-purview-assess.yaml`, merged through the challenge 04 flow:

```yaml
workspace: sbx-plt-purview-assess
allowRemovals: false
workspaceIdentity: false
bindings:
  - principalType: Group
    identifier: <object-id-of-grp_fabric_sbx_plt_admin>
    displayName: grp_fabric_sbx_plt_admin
    role: Admin
    expiresOn: null
  - principalType: Group
    identifier: <object-id-of-grp_fabric_sbx_plt_member>
    displayName: grp_fabric_sbx_plt_member
    role: Member
    expiresOn: null
  - principalType: ServicePrincipal
    identifier: <object-id-of-the-provisioner-service-principal>
    displayName: gh-fabric-workspace-provisioner
    role: Admin
    expiresOn: null
  - principalType: ServicePrincipal
    identifier: <object-id-of-the-purview-managed-identity>
    displayName: <name-of-your-purview-account>
    role: Contributor
    expiresOn: null
```

Before you rely on the real export:

- "Publishing Unified Catalog metadata to a Fabric workspace isn't supported in Fabric tenants with Managed Private Endpoints enabled." Learn's workaround is a Fabric tenant without Managed Private Endpoints. Publishing to ADLS Gen2, with Storage Blob Data Contributor for the managed identity, and adding a OneLake shortcut in `purview_export` might also work, but Learn doesn't describe it for this case, so test it first.
- "Purview only publishes governed assets data."
- The data lands under `Files` as Delta Parquet files, one PascalCase folder per table under `DomainModel`, not as CSV files. Don't run the notebook on it. Under `Tables`, create a OneLake shortcut to each table folder you need, as Learn describes ([Learn](https://learn.microsoft.com/purview/unified-catalog-self-serve-analytics)). Learn lists more tables than the synthetic set, such as Classification, Critical Data Column and Data Asset Column.
- "Business Domain is called governance domain in Unified Catalog, but it's still called Business Domain in the physical model", so governance domains arrive in the Business Domain table (`business_domain` in the synthetic export).
- An asset that's deleted and re-created "is treated as new and gets a new ID". Match assets across exports by name.
- Learn documents each table's keys, not every column. Before you run `inventory.sql` and `holders.sql` on a real export, check each table's columns and change the table and column names in both scripts. Learn gives owner and approver IDs, not names; if they're Microsoft Entra object IDs, look them up with `az ad user show` or `az ad group show`.
- Keep real exports out of Git: they hold names, owners and access requests.
- Purview's access control doesn't carry over: "Purview publishes all data, allowing anyone with access to this data to view the entire catalog." Limit who has access to `sbx-plt-purview-assess` and `purview_export`.
- When the assessment ends, turn the export off: in Settings > Unified Catalog > Solution integrations (preview) > Self-serve analytics, select the toggle. This also needs the Data Governance Administrator role.

### Task 2 — Inventory what you use

> **Preview** (checked 2026-12-01): OneLake MCP server (hosted) — [Learn](https://learn.microsoft.com/fabric/onelake/onelake-hosted-mcp). GA route: Core MCP `list_items` and `get_item`, then the SQL query editor on the SQL analytics endpoint.

Start with what loaded. Connect the hosted OneLake MCP server to `purview_export`, then in a Copilot CLI session:

```text
List the tables in the dbo schema of the purview_export lakehouse with their columns.
```

The server's table tools (`onelake_list_namespaces`, `onelake_get_namespace` and `onelake_get_table_config`) "inspect metadata, not table rows", so the counts come from SQL. To connect:

- Use the endpoint addressed by IDs, `POST {oneLakeHost}/v1.0/workspaces/{workspaceId}/items/{itemId}/mcp`, where "{oneLakeHost} is the HTTPS origin from your endpoint URL". A URL with names instead of IDs can initialize and then fail.
- Send a token for the audience `https://storage.azure.com/`. "Signing in to Azure CLI doesn't automatically authenticate an arbitrary HTTP MCP client." Keep tokens out of chat, config files and source control.
- Four of the server's 15 tools change data: `onelake_create_directory`, `onelake_delete_directory`, `onelake_delete_file` and `onelake_blob_delete`. Require confirmation before your client invokes them. This task needs none of them.

Without the hosted server, Core MCP `list_items` finds the lakehouse and its SQL analytics endpoint, and `get_item` returns their details. Then read the columns from `INFORMATION_SCHEMA.COLUMNS` with `/sqldw-cli` or, for a GA route, in the SQL query editor.

Now count. Save this query as `transition/sql/inventory.sql`:

```sql
SELECT 'Governance domains' AS construct,
       COUNT(*) AS total,
       COUNT(NULLIF(d.Owners, '')) AS with_owner,
       SUM(CASE WHEN COALESCE(d.Description, '') = '' THEN 1 ELSE 0 END) AS no_description,
       SUM(CASE WHEN LEN(d.Description) > 256 THEN 1 ELSE 0 END) AS over_256_chars,
       SUM(CASE WHEN d.ParentBusinessDomainId IS NOT NULL THEN 1 ELSE 0 END) AS flagged,
       'subdomains' AS flag
FROM dbo.business_domain AS d
UNION ALL
SELECT 'Data products', COUNT(*), COUNT(o.DataProductId),
       SUM(CASE WHEN COALESCE(p.Description, '') = '' THEN 1 ELSE 0 END),
       SUM(CASE WHEN LEN(p.Description) > 256 THEN 1 ELSE 0 END),
       SUM(CASE WHEN s.Name <> 'Published' THEN 1 ELSE 0 END),
       'not published'
FROM dbo.data_product AS p
JOIN dbo.data_product_status AS s ON s.DataProductStatusId = p.DataProductStatusId
LEFT JOIN (SELECT DISTINCT DataProductId FROM dbo.data_product_owner) AS o
       ON o.DataProductId = p.DataProductId
UNION ALL
SELECT CASE WHEN a.SourceType LIKE 'Fabric %' THEN 'Data assets in Fabric'
            ELSE 'Data assets in other sources' END,
       COUNT(*), COUNT(o.DataAssetId),
       SUM(CASE WHEN COALESCE(a.Description, '') = '' THEN 1 ELSE 0 END),
       SUM(CASE WHEN LEN(a.Description) > 256 THEN 1 ELSE 0 END),
       SUM(CASE WHEN r.DataAssetId IS NOT NULL THEN 1 ELSE 0 END),
       'with quality rules'
FROM dbo.data_asset AS a
LEFT JOIN (SELECT DISTINCT DataAssetId FROM dbo.data_asset_owner_assignment) AS o
       ON o.DataAssetId = a.DataAssetId
LEFT JOIN (SELECT DISTINCT DataAssetId FROM dbo.data_quality_rule) AS r
       ON r.DataAssetId = a.DataAssetId
GROUP BY CASE WHEN a.SourceType LIKE 'Fabric %' THEN 'Data assets in Fabric'
              ELSE 'Data assets in other sources' END
UNION ALL
SELECT 'Glossary terms', COUNT(*), NULL,
       SUM(CASE WHEN COALESCE(Description, '') = '' THEN 1 ELSE 0 END),
       SUM(CASE WHEN LEN(Description) > 256 THEN 1 ELSE 0 END),
       SUM(CASE WHEN Status <> 'Published' THEN 1 ELSE 0 END),
       'not published'
FROM dbo.glossary_term
UNION ALL
SELECT 'Critical data elements', COUNT(*), NULL,
       SUM(CASE WHEN COALESCE(Description, '') = '' THEN 1 ELSE 0 END),
       SUM(CASE WHEN LEN(Description) > 256 THEN 1 ELSE 0 END),
       SUM(CASE WHEN Status <> 'Published' THEN 1 ELSE 0 END),
       'not published'
FROM dbo.critical_data_element
UNION ALL
SELECT 'Data quality rules', COUNT(*), NULL, NULL, NULL,
       SUM(CASE WHEN t.RuleTypeDisplayName = 'Freshness' THEN 1 ELSE 0 END),
       'freshness rules'
FROM dbo.data_quality_rule AS q
JOIN dbo.data_quality_rule_type AS t ON t.RuleTypeId = q.RuleTypeId
UNION ALL
SELECT 'Access policies', COUNT(*), NULL, NULL, NULL,
       SUM(CASE WHEN AccessDurationDays > 90 THEN 1 ELSE 0 END),
       'longer than 90 days'
FROM dbo.access_policy_set
UNION ALL
SELECT 'Access requests', COUNT(*), NULL, NULL, NULL,
       SUM(CASE WHEN RequestorStatusDisplayName = 'Pending' THEN 1 ELSE 0 END),
       'pending'
FROM dbo.data_subscription_request
UNION ALL
SELECT 'Objectives', COUNT(*), NULL, NULL, NULL, MAX(k.key_results), 'key results'
FROM dbo.objective
CROSS JOIN (SELECT COUNT(*) AS key_results FROM dbo.key_result) AS k
UNION ALL
SELECT 'Health actions', COUNT(*), NULL, NULL, NULL,
       SUM(CASE WHEN Status <> 'Resolved' THEN 1 ELSE 0 END),
       'not resolved'
FROM dbo.health_action
UNION ALL
SELECT 'Term-to-asset links', COUNT(*), NULL, NULL, NULL,
       COUNT(DISTINCT SourceId), 'terms in use'
FROM dbo.relationship
WHERE SourceType = 'GlossaryTerm' AND TargetType = 'DataAsset';
```

> **Preview** (checked 2026-12-01): Fabric Data Warehouse MCP server, which `/sqldw-cli` uses to run T-SQL — [Learn](https://learn.microsoft.com/fabric/data-warehouse/data-warehouse-mcp-server). GA route: run `inventory.sql` in the SQL query editor on the SQL analytics endpoint.

In a Copilot CLI session:

```text
/sqldw-cli Run transition/sql/inventory.sql against the SQL analytics endpoint of the purview_export lakehouse in sbx-plt-purview-assess and show the result as a table.
```

On the synthetic export, the result is as follows. Row order can differ.

| construct | total | with_owner | no_description | over_256_chars | flagged | flag |
|---|---|---|---|---|---|---|
| Governance domains | 13 | 11 | 0 | 0 | 5 | subdomains |
| Data products | 20 | 16 | 0 | 3 | 3 | not published |
| Data assets in Fabric | 19 | 16 | 2 | 0 | 6 | with quality rules |
| Data assets in other sources | 9 | 0 | 1 | 2 | 6 | with quality rules |
| Glossary terms | 25 | NULL | 0 | 0 | 4 | not published |
| Critical data elements | 6 | NULL | 0 | 0 | 1 | not published |
| Data quality rules | 14 | NULL | NULL | NULL | 3 | freshness rules |
| Access policies | 11 | NULL | NULL | NULL | 7 | longer than 90 days |
| Access requests | 20 | NULL | NULL | NULL | 5 | pending |
| Objectives | 4 | NULL | NULL | NULL | 6 | key results |
| Health actions | 11 | NULL | NULL | NULL | 10 | not resolved |
| Term-to-asset links | 33 | NULL | NULL | NULL | 24 | terms in use |

What it tells you:

- Two governance domains have no owner, and 5 of the 13 are subdomains. In Fabric, "Subdomains don't have their own domain admins. A subdomain's domain admins are the domain admins of its parent domain" ([Learn](https://learn.microsoft.com/fabric/governance/domains)). Owners recorded on Purview subdomains need a new place, such as the parent domain's admins.
- Three data product descriptions are longer than 256 characters, the Fabric limit for item descriptions ([Learn](https://learn.microsoft.com/rest/api/fabric/core/items/update-item)), and two Fabric assets have no description. Challenge 09's validator requires a description of 1 to 256 characters for every item in a `catalog/` manifest, so shorten or write these before you move them.
- None of the 9 assets in other sources has an owner, and 6 of them have quality rules.
- Glossary terms link to assets 33 times, using 24 of the 25 terms. Fabric tags apply to items and workspaces, not columns, and "An item or workspace can have a maximum of 10 tags applied to it at a time" ([Learn](https://learn.microsoft.com/fabric/governance/tags-overview)).
- Seven of the 11 access policies grant access for more than 90 days, the limit challenge 04 sets for user bindings.
- Five access requests are pending, 10 of the 11 health actions are unresolved, and the 4 objectives with 6 key results have no Fabric counterpart.

### Task 3 — Place each construct in a bucket

The guidance sorts each construct into one of four buckets: move now to a documented Fabric capability, coexist temporarily, bridge with an operating process or partner, or redesign because a one-to-one replacement is neither available nor desirable ([Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422)).

| Bucket | Use it when | Examples in the synthetic export |
|---|---|---|
| `move now` | A documented Fabric capability delivers the outcome today. | Governance domains become Fabric domains. |
| `coexist` | Purview keeps running alongside Fabric for a set time. | Health actions, until the quality checks are rebuilt (G-06). |
| `bridge` | An operating process or a partner covers what Fabric doesn't. | Access requests (G-03) and assets in other sources (G-07). |
| `redesign` | No one-to-one replacement exists or is wanted, so you rebuild the outcome. | Data quality rules (G-06) and data products (G-01). |

Start `transition/inventory.csv` with these rows:

```csv
construct,purview_tables,count,with_owner,fabric_target,bucket,gap_ids,source
Governance domains,business_domain,13,11,Domains and subdomains,move now,,https://learn.microsoft.com/fabric/governance/domains
Data products,data_product;data_product_owner,20,16,A workspace in a domain,redesign,G-01;G-04,https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422
Data assets in other sources,data_asset,9,0,Catalog partners,bridge,G-07,https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422
Data quality rules,data_quality_rule,14,,Materialized lake view constraints and column-level checks,redesign,G-06,https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/data-quality
Access requests,data_subscription_request,20,,Pull requests on access/,bridge,G-03,https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422
Lineage,,not exported,,Lineage view,move now,G-05,https://learn.microsoft.com/fabric/governance/lineage
```

Each row names the Purview tables it counts, the totals from Task 2, the Fabric target, a bucket, the gaps it depends on and a source: a Learn page, the transition guidance or a roadmap item. Add a row for every other construct, including those the export doesn't contain, such as sensitivity label assignments, workflows, collections, scans, data sources and custom metadata. Write `not exported` in `count` for those. When a construct needs a gap that isn't in the register from Task 4, such as one for objectives and key results, add it there with the next free ID.

### Task 4 — Record the gaps

The guidance states several gaps directly: "Do not claim full glossary or CDE parity." "Keep the request, approval, expiration, revocation, and evidence process where Fabric does not cover it end to end." "Data connectivity is not enterprise metadata scanning." "Do not assume compatibility with existing Purview API integrations." ([Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422))

Record each gap in `transition/gaps.md` with an owner role and one of four decisions:

- `accept`: live with the difference.
- `process bridge`: an operating process covers it.
- `partner bridge`: a partner product covers it.
- `wait`: a Fabric roadmap item covers it. Link the item on roadmap.fabric.microsoft.com and name its planned quarter, Q3 2027 at the latest, so it lands before support ends.

Add detail after a colon, as in `process bridge: request access with a pull request on access/`.

```markdown
# Gap register

| ID | Gap | Affects | Owner role | Decision | Source |
|---|---|---|---|---|---|
| G-01 | Fabric has no data product object. | Data products | Domain admin | accept: map each data product to a workspace in a domain | [Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422) |
| G-02 | Tags cover glossary terms and critical data elements only in part: they apply to items and workspaces, at most 10 each, and not to columns. | Glossary terms; critical data elements | Data steward | process bridge: keep the definitions in the repo and apply matching tags | [Learn](https://learn.microsoft.com/fabric/governance/tags-overview) |
| G-03 | Fabric has no end-to-end access request workflow. | Access requests; access policies | Workspace admin | process bridge: request access with a pull request on access/ | [Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422) |
| G-04 | Certification is a manual step in the portal; the repo only checks it. | Data products; data assets in Fabric | Certifier | process bridge: certify in the portal, check in the pipeline | [Learn](https://learn.microsoft.com/fabric/governance/endorsement-overview) |
| G-05 | Lineage isn't in the export, and Fabric lineage shows items and data sources, not columns. | Lineage | Data engineer | accept: use item-level lineage | [Learn](https://learn.microsoft.com/fabric/governance/lineage) |
| G-06 | Governance Health isn't a rules, profiling and scoring engine ([Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422)). Fabric documents data quality checks for materialized lake views: row-level constraints and column-level checks. | Data quality rules; health actions | Data steward | process bridge: rebuild checks as materialized lake view constraints or column-level checks | [Learn](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/data-quality) |
| G-07 | Fabric doesn't scan sources outside Fabric. | Data assets in other sources | Fabric admin | partner bridge: evaluate catalog partners such as Atlan, Alation, Collibra and Informatica | [Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422) |
| G-08 | Integrations built on Purview APIs need rework. | Purview API integrations | Data engineer | process bridge: rebuild them on Fabric REST APIs | [Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422) |
```

Add the validator as `scripts/validate_transition.py`. It uses only the Python standard library:

```python
"""Validate the transition files: gaps.md, inventory.csv and, if present, raci.md."""

import csv
import re
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
TRANSITION = ROOT / "transition"

GAP_COLUMNS = ["ID", "Gap", "Affects", "Owner role", "Decision", "Source"]
INVENTORY_COLUMNS = ["construct", "purview_tables", "count", "with_owner",
                     "fabric_target", "bucket", "gap_ids", "source"]
BUCKETS = {"move now", "coexist", "bridge", "redesign"}
DECISIONS = {"accept", "process bridge", "partner bridge", "wait"}
RACI_VALUES = {"R", "A", "C", "I", ""}

GAP_ID = re.compile(r"G-\d{2,}")
SEPARATOR = re.compile(r":?-{3,}:?")
QUARTER = re.compile(r"\bQ([1-4]) (20\d\d)\b")
LATEST = (2027, 3)
ROADMAP_HOST = "roadmap.fabric.microsoft.com"

errors = []


def error(path, line, message):
    where = path.relative_to(ROOT).as_posix()
    errors.append(f"{where}:{line}: {message}" if line else f"{where}: {message}")


def read_table(path):
    header_line, header, rows = None, None, []
    for number, text in enumerate(path.read_text(encoding="utf-8").splitlines(), 1):
        text = text.strip()
        if not text.startswith("|"):
            if header is not None:
                break
            continue
        cells = [cell.strip() for cell in text.removeprefix("|").removesuffix("|").split("|")]
        if all(SEPARATOR.fullmatch(cell) for cell in cells):
            continue
        if header is None:
            header_line, header = number, cells
        else:
            rows.append((number, cells))
    return header_line, header, rows


def check_gaps(path):
    known = set()
    if not path.exists():
        error(path, None, "file not found")
        return known
    header_line, header, rows = read_table(path)
    if header != GAP_COLUMNS:
        error(path, header_line or 1, "the table header must be | " + " | ".join(GAP_COLUMNS) + " |")
        return known
    for line, cells in rows:
        if len(cells) != len(GAP_COLUMNS):
            error(path, line, f"expected {len(GAP_COLUMNS)} cells, found {len(cells)}")
            continue
        row = dict(zip(GAP_COLUMNS, cells))
        if not GAP_ID.fullmatch(row["ID"]):
            error(path, line, f"{row['ID']!r} isn't a gap ID such as G-01")
        elif row["ID"] in known:
            error(path, line, f"{row['ID']} appears twice")
        else:
            known.add(row["ID"])
        for column in ("Owner role", "Source"):
            if not row[column]:
                error(path, line, f"{column} is empty")
        decision = row["Decision"].split(":", 1)[0].strip().lower()
        if decision not in DECISIONS:
            error(path, line, "Decision must start with one of: " + ", ".join(sorted(DECISIONS)))
        elif decision == "wait":
            text = " ".join(cells)
            if ROADMAP_HOST not in text:
                error(path, line, f"a wait decision needs a link to {ROADMAP_HOST}")
            quarters = [(int(year), int(quarter)) for quarter, year in QUARTER.findall(text)]
            if not quarters:
                error(path, line, "a wait decision needs a planned quarter, such as Q2 2027")
            elif max(quarters) > LATEST:
                error(path, line, "a wait decision must land by Q3 2027, before support ends on 2027-11-12")
    return known


def check_inventory(path, known):
    if not path.exists():
        error(path, None, "file not found")
        return
    with path.open(newline="", encoding="utf-8-sig") as handle:
        reader = csv.DictReader(handle)
        if reader.fieldnames != INVENTORY_COLUMNS:
            error(path, 1, "the header must be " + ",".join(INVENTORY_COLUMNS))
            return
        for row in reader:
            line = reader.line_num
            if None in row:
                error(path, line, "too many fields; quote cells that contain commas")
                continue
            row = {key: (value or "").strip() for key, value in row.items()}
            if not row["construct"]:
                error(path, line, "construct is empty")
            if not (row["count"].isdigit() or row["count"] == "not exported"):
                error(path, line, "count must be a number or 'not exported'")
            if row["bucket"] not in BUCKETS:
                error(path, line, "bucket must be one of: " + ", ".join(sorted(BUCKETS)))
            if not row["source"]:
                error(path, line, "source is empty")
            gap_ids = [gap.strip() for gap in row["gap_ids"].split(";") if gap.strip()]
            for gap in gap_ids:
                if not GAP_ID.fullmatch(gap):
                    error(path, line, f"{gap!r} isn't a gap ID such as G-01")
                elif gap not in known:
                    error(path, line, f"{gap} isn't in transition/gaps.md")
            if row["bucket"] in BUCKETS - {"move now"} and not gap_ids:
                error(path, line, f"a {row['bucket']} row needs at least one gap ID")


def check_raci(path):
    if not path.exists():
        return
    for number, text in enumerate(path.read_text(encoding="utf-8").splitlines(), 1):
        if "@" in text:
            error(path, number, "name roles, not people: remove the @")
    header_line, header, rows = read_table(path)
    if header is None:
        error(path, 1, "no table found")
        return
    for line, cells in rows:
        if len(cells) != len(header):
            error(path, line, f"expected {len(header)} cells, found {len(cells)}")
            continue
        values = cells[1:]
        unknown = sorted({value for value in values if value not in RACI_VALUES})
        if unknown:
            error(path, line, "use only R, A, C or I, or leave the cell empty, not " + ", ".join(unknown))
        if values.count("A") != 1:
            error(path, line, f"needs exactly one A, found {values.count('A')}")


def main():
    known = check_gaps(TRANSITION / "gaps.md")
    check_inventory(TRANSITION / "inventory.csv", known)
    check_raci(TRANSITION / "raci.md")
    if errors:
        print("\n".join(errors), file=sys.stderr)
        return 1
    print("Transition files are valid.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

It checks that:

- every gap has a unique ID, an owner role, a known decision and a source;
- a `wait` decision links to roadmap.fabric.microsoft.com and names a quarter no later than Q3 2027;
- every inventory row has a known bucket and a source, and every row outside `move now` names a gap from the register;
- if `transition/raci.md` exists, each row has exactly one A and no line contains `@`.

In `.github/workflows/validate.yml`, add the folder to the `paths` list under `on: pull_request:`:

```yaml
      - 'transition/**'
```

Then add this step before the `Sticky PR comment` step. It runs only if the steps before it pass:

```yaml
      - name: Validate transition
        run: python scripts/validate_transition.py
```

Run it locally:

```bash
.venv/bin/python scripts/validate_transition.py
```

It prints `Transition files are valid.` Merge the files.

**Deliberate failure:** open a pull request that adds this row to `transition/gaps.md`, with the next free ID:

```markdown
| G-09 | Column-level lineage for scanned sources | Lineage | Data engineer | wait: until Fabric adds it | [Learn](https://learn.microsoft.com/fabric/governance/lineage) |
```

With only the starter gaps in the register, the check fails with:

```text
transition/gaps.md:13: a wait decision needs a link to roadmap.fabric.microsoft.com
transition/gaps.md:13: a wait decision needs a planned quarter, such as Q2 2027
```

Close the pull request without merging it.

### Task 5 — Map steward roles

Find who holds governance duties in Purview before you assign them in Fabric. Save this query as `transition/sql/holders.sql`:

```sql
SELECT holder,
       SUM(domains) AS domains_owned,
       SUM(products) AS products_owned,
       SUM(assets) AS assets_owned,
       SUM(policies) AS policies_approved
FROM (
    SELECT Owners AS holder, 1 AS domains, 0 AS products, 0 AS assets, 0 AS policies
    FROM dbo.business_domain
    WHERE COALESCE(Owners, '') <> ''
    UNION ALL
    SELECT OwnerName, 0, 1, 0, 0
    FROM dbo.data_product_owner
    UNION ALL
    SELECT o.OwnerName, 0, 0, 1, 0
    FROM dbo.data_asset_owner_assignment AS x
    JOIN dbo.data_asset_owner AS o ON o.DataAssetOwnerId = x.DataAssetOwnerId
    UNION ALL
    SELECT ApproverName, 0, 0, 0, 1
    FROM (SELECT DISTINCT ApproverName, AccessPolicySetId FROM dbo.policy_set_approver) AS a
) AS h
GROUP BY holder
ORDER BY holder;
```

> **Preview** (checked 2026-12-01): Fabric Data Warehouse MCP server, which `/sqldw-cli` uses to run T-SQL — [Learn](https://learn.microsoft.com/fabric/data-warehouse/data-warehouse-mcp-server). GA route: run `holders.sql` in the SQL query editor on the SQL analytics endpoint.

In a Copilot CLI session:

```text
/sqldw-cli Run transition/sql/holders.sql against the SQL analytics endpoint of the purview_export lakehouse in sbx-plt-purview-assess and show the result as a table.
```

On the synthetic export:

| holder | domains_owned | products_owned | assets_owned | policies_approved |
|---|---|---|---|---|
| grp_fabric_prd_fin_admin | 2 | 2 | 3 | 2 |
| grp_fabric_prd_fin_member | 0 | 2 | 2 | 0 |
| grp_fabric_prd_hr_admin | 2 | 2 | 2 | 2 |
| grp_fabric_prd_hr_member | 0 | 1 | 0 | 0 |
| grp_fabric_prd_mkt_admin | 1 | 0 | 0 | 1 |
| grp_fabric_prd_mkt_member | 0 | 1 | 1 | 0 |
| grp_fabric_prd_ops_admin | 2 | 2 | 1 | 2 |
| grp_fabric_prd_ops_member | 0 | 2 | 1 | 0 |
| grp_fabric_prd_plt_admin | 2 | 1 | 1 | 0 |
| grp_fabric_prd_plt_member | 0 | 1 | 1 | 0 |
| grp_fabric_prd_sales_admin | 1 | 1 | 1 | 2 |
| grp_fabric_prd_sales_member | 0 | 1 | 1 | 0 |
| grp_fabric_prd_sec_admin | 1 | 2 | 2 | 2 |

Compare that with who holds Fabric roles today. In a Copilot CLI session:

```text
Use list_workspace_roles to list the role assignments of the prd-fin-revenue workspace.
```

It returns principal IDs. Resolve a group's name from a terminal:

```bash
az ad group show --group <object-id> --query displayName -o tsv
```

Map each Purview duty to a Fabric role:

| Purview duty | Fabric role | Note |
|---|---|---|
| Governance domain owner | Domain admin of the matching domain | Subdomains take their admins from the parent domain. |
| Data product owner | Admin of the product's workspace | Data products map to workspaces (G-01). |
| Data asset owner | `owner` of the item in `catalog/` | A GitHub team that owns the manifest in CODEOWNERS. |
| Access policy approver | Workspace admin | Approves pull requests on `access/` (G-03). |
| Data steward | Data steward | A process role with no Fabric role of its own. Stewards work through pull requests and tags. |
| Data Governance Administrator | Fabric admin | Fabric admins create domains and name their admins ([Learn](https://learn.microsoft.com/fabric/governance/domains)). In Purview, this challenge needs the role only to turn the export on and off (Task 1). |

Write the RACI as `transition/raci.md`. Name roles, not people or handles; the validator rejects any line with `@`. Give each activity exactly one A:

```markdown
# Governance RACI

| Activity | Fabric admin | Domain admin | Workspace admin | Data engineer | Data steward | Certifier | Security |
|---|---|---|---|---|---|---|---|
| Create a domain | A | C | | | C | | I |
| Assign a workspace to a domain | I | A | R | | C | | |
| Certify an item | | C | I | C | C | A | |
| Maintain tags | A | C | | R | C | | |
| Approve access | | I | A | | C | | C |
| Define data quality checks | | | I | R | A | | |
| Apply sensitivity labels | | | I | R | C | | A |
```

Run the validator again, then merge.

### Task 6 — Pilot one domain

The guidance recommends a pilot with "one business domain, one critical asset, one producer, one consumer, one denied identity, and one analytics or AI use case". It adds: "The denied identity matters: proving that access is blocked is as important as proving it works." ([Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422))

The pilot moves the Revenue slice of the export:

| Purview construct | In the export | In Fabric |
|---|---|---|
| Governance domain | Corporate Finance > Revenue | `dom-fin-corp` > `sdm-fin-rev` |
| Data product | Revenue reporting | The `prd-fin-revenue` workspace (G-01) |
| Data assets | `fact_revenue`, `sm_gold_revenue` | `lh_gold_revenue` and `sm_gold_revenue` in `catalog/prd-fin-revenue.yaml` (`catalog/dev-fin-revenue.yaml` in dev) |
| Glossary terms and critical data element | Revenue, Recognized revenue, Deferred revenue; Revenue amount | Item descriptions and the `Revenue` tag (G-02) |
| Data quality rule | Revenue amount is not empty | The `net_amount_present` constraint (G-06) |
| Access policy set | The policy set on Revenue reporting | A Viewer binding for `grp_fabric_prd_fin_viewer` (G-03) |

Commit `transition/pilot/pilot.md` with the criteria before you change anything, so reviewers approve them before they see results:

```markdown
# Pilot: Revenue

| ID | Element | Criterion | Result |
|---|---|---|---|
| AC-01 | Domain | `prd-fin-revenue` is in subdomain `sdm-fin-rev` under `dom-fin-corp`. | |
| AC-02 | Critical asset | `lh_gold_revenue` and `sm_gold_revenue` have catalog entries with descriptions of 256 characters or fewer and the `Revenue` tag, and both are Certified. `gold.fact_revenue` has the `net_amount_present` constraint and no row with an empty `net_amount`. | |
| AC-03 | Producer | A member of `grp_fabric_prd_fin_admin` reads rows from `gold.fact_revenue` through the SQL analytics endpoint. | |
| AC-04 | Consumer | `fin-reader-test@contoso.com` reads rows from `gold.fact_revenue` through `grp_fabric_prd_fin_viewer`. | |
| AC-05 | Denied identity | `no-access-test@contoso.com` is refused. | |
| AC-06 | Use case | The revenue-by-region query returns one row per region. | |
```

**Record the starting point.** In a Copilot CLI session:

```text
/onelake-catalog-cli Audit the prd-fin-revenue workspace: list each item with its description, tags, endorsement and sensitivity label.
```

Save the answer as `transition/pilot/before.md`.

`/onelake-catalog-cli` reports endorsement and sensitivity labels only in its `admin-audit` mode, which needs the Fabric admin role. Without that role, ask Core MCP `get_item` for each item's sensitivity label, or read it in the portal if the response doesn't include one. Check endorsement in the portal, and add both to `before.md` and `after.md` by hand.

**Domain (AC-01).** No Core MCP tool lists domains or subdomains. In the Fabric admin portal, open Domains, then `dom-fin-corp`, and check that subdomain `sdm-fin-rev` lists `prd-fin-revenue`. If it doesn't, fix `domain` and `subDomain` in the workspace manifest and merge. Domains don't control access: "Domain assignment doesn't affect item visibility or accessibility for tenant users" ([Learn](https://learn.microsoft.com/fabric/governance/domains)).

**Critical asset (AC-02).** Add the lakehouse to `catalog/prd-fin-revenue.yaml` from challenge 09. Promotion carries descriptions from dev, so challenge 09's validator requires the ones in `items/dev-fin-revenue/`. The block uses challenge 05's; if you've changed them there, use yours. In dev, name the file `catalog/dev-fin-revenue.yaml` and set `workspace: dev-fin-revenue`. Each dev entry must have the description, tags and endorsement in its item's file, so add `Revenue` to `tags` in `items/dev-fin-revenue/lh_gold_revenue.yaml` and `sm_gold_revenue.yaml` as well:

```yaml
workspace: prd-fin-revenue
items:
  - name: sm_gold_revenue
    type: SemanticModel
    owner: "@your-org/fin-data"
    description: "Certified Direct Lake model over the gold revenue views in lh_gold_revenue, for finance revenue reports."
    tags: [Gold, Revenue]
    endorsement: Certified
  - name: lh_gold_revenue
    type: Lakehouse
    owner: "@your-org/fin-data"
    description: "Gold materialized lake views for revenue reporting: daily net revenue by product, region and currency, with a date dimension."
    tags: [Gold, Revenue]
    endorsement: Certified
```

Merge it. In prd, challenge 09's workflow applies the descriptions and tags. In dev, `apply_catalog.py` skips the workspace, and challenge 02's `provision_items.py` applies the new tag from `items/`. Endorsement stays manual: in prd the certifier certifies both items in the portal, because a deploy doesn't carry endorsement ([challenge 08](../08-deployment-pipelines/challenge.md), Task 9), and challenge 05 certified them in dev. The pipeline checks endorsement, and lists the lakehouse as unchecked if the scan returns no `endorsementDetails` for it.

The quality rule becomes a constraint on the gold view. In `items/dev-fin-revenue/nb_gold_mlv_revenue.py` from challenge 05, add `net_amount_present` after `known_region` in the constraint list of `gold.fact_revenue`:

```sql
(
    CONSTRAINT known_region CHECK (region IS NOT NULL) ON MISMATCH DROP,
    CONSTRAINT net_amount_present CHECK (net_amount IS NOT NULL) ON MISMATCH DROP
)
```

Each refresh then drops the rows with an empty `net_amount`, and the lineage view shows how many it dropped ([Learn](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/data-quality)). `SUM` skips empty values, so an invoice with an empty amount doesn't make its gold row empty; the total just leaves it out. The constraint catches only groups in which every invoice amount is empty. To catch each empty invoice amount, check `net_amount` before aggregation, in challenge 02's `nb_silver_clean_revenue`, which writes `lh_silver_revenue.revenue.invoices` one row per invoice. Merge the change and promote it to `prd-fin-revenue` as in challenge 08. To change a view's constraints, you run its `CREATE OR REPLACE` statement ([Learn](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/create-materialized-lake-view)), so run the notebook once in `prd-fin-revenue`. In a Copilot CLI session:

```text
/spark-cli In the prd-fin-revenue workspace, run the notebook nb_gold_mlv_revenue once, then count the rows in lh_gold_revenue.gold.fact_revenue where net_amount is null, and the rows in lh_silver_revenue.revenue.invoices where net_amount is null.
```

The gold count is 0. The silver count is the number of invoices whose amount the totals leave out; record it in `pilot.md`. For a rule that must stop the refresh instead, use `ON MISMATCH FAIL`: "If you define both DROP and FAIL actions in an MLV, the FAIL action takes precedence" ([Learn](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/data-quality)).

**Consumer (AC-04).** Create a Viewer group and add the test user. From a terminal:

```bash
az ad group create --display-name grp_fabric_prd_fin_viewer --mail-nickname grp_fabric_prd_fin_viewer
az ad group show --group grp_fabric_prd_fin_viewer --query id -o tsv
az ad user show --id fin-reader-test@contoso.com --query id -o tsv
az ad group member add --group grp_fabric_prd_fin_viewer --member-id <object-id-of-fin-reader-test>
```

Add the group to `access/prd-fin-revenue.yaml` from challenge 04:

```yaml
  - principalType: Group
    identifier: <object-id-of-grp_fabric_prd_fin_viewer>
    displayName: grp_fabric_prd_fin_viewer
    role: Viewer
    expiresOn: null
```

If the file doesn't exist yet, create it in full:

```yaml
workspace: prd-fin-revenue
allowRemovals: false
workspaceIdentity: false
bindings:
  - principalType: Group
    identifier: <object-id-of-grp_fabric_prd_fin_admin>
    displayName: grp_fabric_prd_fin_admin
    role: Admin
    expiresOn: null
  - principalType: Group
    identifier: <object-id-of-grp_fabric_prd_fin_member>
    displayName: grp_fabric_prd_fin_member
    role: Member
    expiresOn: null
  - principalType: ServicePrincipal
    identifier: <object-id-of-the-provisioner-service-principal>
    displayName: gh-fabric-workspace-provisioner
    role: Admin
    expiresOn: null
  - principalType: Group
    identifier: <object-id-of-grp_fabric_prd_fin_viewer>
    displayName: grp_fabric_prd_fin_viewer
    role: Viewer
    expiresOn: null
```

Viewers can "Read Lakehouse and Data warehouse data and shortcuts with T-SQL through TDS endpoint (ReadData)" ([Learn](https://learn.microsoft.com/fabric/fundamentals/roles-workspaces)). Grant the role through the file rather than by sharing the item: "Sharing an item does not necessarily grant permission to query the underlying OneLake data" ([Tech Community](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422)).

If OneLake security is on for `lh_gold_revenue` and its SQL analytics endpoint uses User's identity access mode, as challenge 10 sets up for `lh_sales`, ReadData isn't enough: a Viewer reads table data only through a OneLake security role ([Learn](https://learn.microsoft.com/fabric/onelake/security/sql-analytics-endpoint-onelake-security)). In that case, add `grp_fabric_prd_fin_viewer` to a role that reads `gold.fact_revenue`, in `onelake-security/prd-fin-revenue/lh_gold_revenue.yaml` as challenge 10 does for `lh_sales`. The role doesn't reach the SQL analytics endpoint while a service principal owns the lakehouse, or while its owner has no Admin, Member or Contributor role in `prd-fin-revenue` ([Learn](https://learn.microsoft.com/fabric/onelake/security/troubleshoot-onelake-security-for-sql-analytics-endpoints)). If a service principal owns `lh_gold_revenue`, a member of `grp_fabric_prd_fin_admin` takes it over before the read tests: in the lakehouse's settings, on the **About** tab, select **Take over** ([Learn](https://learn.microsoft.com/fabric/fundamentals/item-ownership-take-over)).

After the merge, in a Copilot CLI session:

```text
Use list_workspace_roles to check that grp_fabric_prd_fin_viewer is a Viewer of the prd-fin-revenue workspace.
```

Workspace access changes take effect the next time the user signs in to Fabric ([Learn](https://learn.microsoft.com/fabric/fundamentals/give-access-workspaces)). If OneLake security is on, a change to the members of a group in a OneLake security role takes about an hour, and engines with their own cache can take another hour ([Learn](https://learn.microsoft.com/fabric/onelake/security/data-access-control-model)). Sign in again as the test identity before each read test. If a read fails soon after a change, retry later before you record a failure; with OneLake security on, allow up to two hours.

> **Preview** (checked 2026-12-01): Fabric Data Warehouse MCP server, which `/sqldw-cli` uses to run T-SQL — [Learn](https://learn.microsoft.com/fabric/data-warehouse/data-warehouse-mcp-server). GA route: run the query in the SQL query editor on the SQL analytics endpoint, signed in to Fabric as the same identity.

**Read tests (AC-03 to AC-05).** Run the same query as each identity: a member of `grp_fabric_prd_fin_admin`, `fin-reader-test@contoso.com` and `no-access-test@contoso.com`. Sign in as that user with `az login --tenant <tenant-id> --allow-no-subscriptions`, then in a Copilot CLI session:

```text
/sqldw-cli Run SELECT TOP 5 * FROM gold.fact_revenue against the SQL analytics endpoint of lh_gold_revenue in prd-fin-revenue.
```

Record each identity, the time and the result in `transition/pilot/denied-read.md`. The first two get rows, and `no-access-test@contoso.com` gets an error. AC-03 also shows that the endpoint exposes the materialized lake view. If the producer's read fails, fix that first: until it works, a refused read proves nothing about access.

Don't use `onelake_get_principal_access` as evidence. It "can report canRead: false even when the same caller can read the item" ([Learn](https://learn.microsoft.com/fabric/onelake/onelake-hosted-mcp)).

> **Preview** (checked 2026-12-01): Fabric Data Warehouse MCP server, which `/sqldw-cli` uses to run T-SQL — [Learn](https://learn.microsoft.com/fabric/data-warehouse/data-warehouse-mcp-server). GA route: run the query in the SQL query editor on the SQL analytics endpoint, signed in to Fabric as the same identity.

**Use case (AC-06).** Signed in as `fin-reader-test@contoso.com`, in a Copilot CLI session:

```text
/sqldw-cli Run SELECT region, SUM(net_amount) AS net_amount FROM gold.fact_revenue GROUP BY region against the SQL analytics endpoint of lh_gold_revenue in prd-fin-revenue.
```

It returns one row per region. The `known_region` constraint drops rows without a region, so none is empty.

**Close the pilot.** Run the audit prompt again and save the answer as `transition/pilot/after.md`. Fill in the Result column of `pilot.md`, then add a `## Retirable` section that lists only the Purview objects whose criteria passed. The guidance is explicit: "Retire a Purview dependency only after documented acceptance criteria pass." If every criterion passed, the list holds the Revenue subdomain, the Revenue reporting data product, `fact_revenue`, `sm_gold_revenue`, the quality rule and the access policy set. Leave out the three glossary terms and Revenue amount, which depend on the G-02 bridge, and Corporate Finance, which has other subdomains. The challenge stops at the list; retiring objects in Purview is a separate change.

## Success criteria

- [ ] `purview_export` holds all 27 tables of the synthetic export, and `transition/inventory.csv` has a row for every construct your organization uses, including those the export doesn't contain.
- [ ] Every inventory row has a bucket and a source, and every row outside `move now` names a gap in `transition/gaps.md` with an owner role and a decision.
- [ ] `scripts/validate_transition.py` passes on `main` and failed the pull request with the `wait` row.
- [ ] `transition/raci.md` has exactly one A per activity and names roles, not people.
- [ ] `transition/pilot/pilot.md` records a result for AC-01 to AC-06, including the refused read for `no-access-test@contoso.com`, and its retirable list holds only objects whose criteria passed.

## Stretch goals

> **Preview** (checked 2026-11-28): Unified Catalog REST API — [Learn](https://learn.microsoft.com/rest/api/purview/unified-catalog-api-overview). GA route: none; stretch task.

- **Check the totals.** API version 2026-03-20-preview adds Count APIs for critical data elements, data products, OKRs and terms. Compare their totals with your inventory to confirm the export is complete.
- **Map IDs.** Disaster recovery for Unified Catalog is manual: Support enables a Classic Purview account in a paired region, and you copy governance data to it with the BCDR APIs. Nothing restores into Fabric. "Because the secondary account generates new identifiers, you must maintain a mapping between primary and secondary GUIDs" ([Learn](https://learn.microsoft.com/purview/unified-catalog-disaster-recovery)). Keep `transition/id-map.csv` with each pilot object's Purview ID, name and Fabric item ID, matched by name.
- **Plan the waves.** Write `transition/waves.md` with every remaining domain in a wave, each with an owner role and an end date before 2027-11-12.

## MCP tips

- Core MCP covers workspaces, workspace roles, items, folders, capacities, OneLake shortcuts, OneLake data access roles and workspace OneLake settings ([Learn](https://learn.microsoft.com/rest/api/fabric/articles/mcp-servers/core-remote/tools-core-mcp-server)). Its `search_catalog` tool calls Catalog Search, which is in Preview ([Learn](https://learn.microsoft.com/rest/api/fabric/core/catalog/search)). `get_item` and `get_workspace` correspond to Get Item and Get Workspace, whose responses include an item's tags and sensitivity label and a workspace's domain ID. No Core MCP tool applies tags or sensitivity labels or lists domains, and no MCP tool covers tenant settings, Fabric admin APIs, external shares, network, Git integration or Fabric policies.
- The hosted OneLake MCP server's endpoint URL sets a default item, but every tool also takes optional `workspaceId` and `itemId` parameters to target another item, and OneLake checks your permissions on each call ([Learn](https://learn.microsoft.com/fabric/onelake/onelake-hosted-mcp)). Its table tools read metadata only. `onelake_get_table_config` takes `tableName`; omit `schemaName` for `dbo` rather than sending `null`.
- "OneLake evaluates the caller's permissions for each operation. Connecting an agent doesn't grant it additional data access."
- Don't use `onelake_get_principal_access` as an authorization gate. Test access with a real read as the real identity.

## Skills tips

- `/sqldw-cli` runs T-SQL through the Fabric Data Warehouse MCP server, which is in Preview ([Learn](https://learn.microsoft.com/fabric/data-warehouse/data-warehouse-mcp-server)). Its tool name ends in `execute_query` and can carry a prefix, such as `fabric-sqlendpoint-execute_query`. The tool takes the workspace ID and, for a lakehouse, the ID of the SQL analytics endpoint, not the lakehouse: Get Lakehouse returns it as `properties.sqlEndpointProperties.id`. Without the tool, the Skill falls back to a TDS client. The GA route is the SQL query editor ([Learn](https://learn.microsoft.com/fabric/data-warehouse/sql-query-editor)).
- `/spark-cli` runs notebooks and Spark SQL in a workspace.
- `/onelake-catalog-cli` audits catalog metadata. Use its read-only audit modes, as in challenge 09, and ask for the same columns in `before.md` and `after.md` so the two compare line by line.

If the skills aren't installed, run these from a terminal:

```bash
copilot plugin marketplace add microsoft/skills-for-fabric
copilot plugin install fabric-skills@fabric-collection
```

## Repository files

This challenge reuses the synthetic export in `data/purview-export/` and the loader notebook in this folder, and extends these files in the repo root:

- `domains/dom-plt-data.yaml` (`sdm-plt-shared` subdomain)
- `access/prd-fin-revenue.yaml` (Viewer binding)
- `catalog/prd-fin-revenue.yaml` (`lh_gold_revenue` entry); in dev, `catalog/dev-fin-revenue.yaml` and the `tags` of the two gold files in `items/dev-fin-revenue/`
- `.github/workflows/validate.yml` (transition step)

It adds:

- `workspaces/sbx-plt-purview-assess.yaml`
- `access/sbx-plt-purview-assess.yaml` (real export only)
- `scripts/validate_transition.py`
- `transition/sql/inventory.sql` and `transition/sql/holders.sql`
- `transition/inventory.csv`, `transition/gaps.md` and `transition/raci.md`
- `transition/pilot/pilot.md`, `before.md`, `after.md` and `denied-read.md`

## References

- [Purview data governance overview](https://learn.microsoft.com/purview/data-governance-overview)
- [Unified Catalog self-serve analytics](https://learn.microsoft.com/purview/unified-catalog-self-serve-analytics)
- [Unified Catalog disaster recovery](https://learn.microsoft.com/purview/unified-catalog-disaster-recovery)
- [Unified Catalog REST API](https://learn.microsoft.com/rest/api/purview/unified-catalog-api-overview)
- [From Purview Data Governance to the Fabric OneLake catalog](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422)
- [A next step in the evolution of the Microsoft data governance strategy](https://techcommunity.microsoft.com/blog/microsoft-security-blog/a-next-step-in-the-evolution-of-the-microsoft-data-governance-strategy/4572227)
- [Get started with data governance in Fabric](https://learn.microsoft.com/fabric/governance/get-started-with-fabric-governance)
- [Domains](https://learn.microsoft.com/fabric/governance/domains)
- [Tags](https://learn.microsoft.com/fabric/governance/tags-overview)
- [Endorsement](https://learn.microsoft.com/fabric/governance/endorsement-overview)
- [Lineage](https://learn.microsoft.com/fabric/governance/lineage)
- [Information protection in Fabric](https://learn.microsoft.com/fabric/governance/information-protection)
- [Roles in workspaces](https://learn.microsoft.com/fabric/fundamentals/roles-workspaces)
- [OneLake security for SQL analytics endpoints](https://learn.microsoft.com/fabric/onelake/security/sql-analytics-endpoint-onelake-security)
- [Give users access to workspaces](https://learn.microsoft.com/fabric/fundamentals/give-access-workspaces)
- [How OneLake security controls data access](https://learn.microsoft.com/fabric/onelake/security/data-access-control-model)
- [OneLake MCP server (hosted)](https://learn.microsoft.com/fabric/onelake/onelake-hosted-mcp)
- [Core MCP server tools](https://learn.microsoft.com/rest/api/fabric/articles/mcp-servers/core-remote/tools-core-mcp-server)
- [Get Item](https://learn.microsoft.com/rest/api/fabric/core/items/get-item)
- [Get Workspace](https://learn.microsoft.com/rest/api/fabric/core/workspaces/get-workspace)
- [Catalog Search (Preview)](https://learn.microsoft.com/rest/api/fabric/core/catalog/search)
- [Update Item](https://learn.microsoft.com/rest/api/fabric/core/items/update-item)
- [Materialized lake views](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)
- [Spark SQL reference for materialized lake views](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/create-materialized-lake-view)
- [Data quality in materialized lake views](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/data-quality)
- [Skills for Fabric](https://github.com/microsoft/skills-for-fabric)
- [Fabric roadmap](https://roadmap.fabric.microsoft.com)
