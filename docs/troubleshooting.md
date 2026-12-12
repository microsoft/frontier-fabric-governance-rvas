# Troubleshooting

Causes and fixes for errors you may hit in the challenges. For MCP errors, start with [Check that it works](mcp-and-skills.md#check-that-it-works): it calls the endpoint without your MCP client and lists the protocol errors. If your error isn't here, open a pull request that adds it.

## MCP servers and Skills

### `401` from the `fabric` server

The token expired, or you signed in with an account outside the tenant. Sign in again with an account in the tenant. In a Copilot CLI session:

```text
/mcp auth fabric
```

If that doesn't help, remove the server and add it again:

```bash
copilot mcp remove fabric
copilot mcp add --transport http fabric https://api.fabric.microsoft.com/v1/mcp/core
```

`copilot mcp remove` only removes servers in `~/.copilot/mcp-config.json`. If `copilot mcp list` shows `fabric` under Workspace, edit the repository's `.mcp.json` or `.github/mcp.json` instead. In VS Code, open **Chat: Open Customizations** > **MCP Servers** and choose **Uninstall** from the server's **...** menu, or delete its entry from the file that defines it. Then add it again as [Install](mcp-and-skills.md#install) describes.

### A tool can't find a workspace

`WorkspaceNotFound` or `EntityNotFound` means the ID is wrong or your role doesn't let you see the workspace. Tools take IDs, not names: ask the agent to run `list_workspaces` and use the `id` it returns. Role tools take Entra object IDs, not email addresses.

### A Skill says a tool or server isn't available

The Skill expects an MCP server your client hasn't loaded. `copilot mcp list` shows your servers grouped by where they're configured: User, Workspace, Plugin and Builtin. To list your Skills, in a Copilot CLI session:

```text
/skills list
```

Then check these:

- The `fabric-skills` plugin doesn't add the Core MCP Server. Add `fabric` as in [Install](mcp-and-skills.md#install).
- APM without `-g` writes the servers to `.mcp.json` in the folder you ran it in. Copilot CLI loads that file only in a trusted folder, and `copilot -p` skips it in an untrusted one. Trust the folder, or install again with `-g`.
- The local Fabric MCP Server needs Node.js 22 or later. It reads `--namespace` and `--read-only` when it starts, so restart it or start a new session after you change them.

### `search_catalog` doesn't find an item

> **Preview** (checked 2026-12-12): Catalog Search API, which the Core MCP `search_catalog` tool calls — [Learn](https://learn.microsoft.com/rest/api/fabric/core/catalog/search). GA route: List Items, which returns descriptions and tags.

`search_catalog` returns only items you can read, and it matches only display names, workspace names and descriptions. Learn says new and updated entries can take a couple of minutes to appear ([catalog search overview](https://learn.microsoft.com/rest/api/fabric/articles/onelakecatalog/overview)), but the `onelake-catalog-cli` skill warns that the index can lag up to 24 hours. Check that you can open the item, and search for a word from its name or description. To confirm a change you just made, read the item with `get_item`. Don't gate a pull request on a search hit.

### Hosted OneLake MCP tools fail

> **Preview** (checked 2026-12-12): Hosted OneLake MCP — [Learn](https://learn.microsoft.com/fabric/onelake/onelake-hosted-mcp). GA route: the local Fabric MCP Server's onelake tools, or the Core MCP Server for shortcuts and data access roles.

Start with what [Hosted OneLake MCP](mcp-and-skills.md#hosted-onelake-mcp) says a connection needs. Then check these:

- Initialization returns `404`: confirm the item, the environment and the endpoint's availability before you configure the agent.
- Initialization works, but a tool fails: "A name-addressed URL can initialize successfully but fail when a tool uses its URL context." Put the workspace and item IDs in the URL, and use names only as tool arguments.
- The server rejects the token: request one for the Azure Storage audience, `https://storage.azure.com/`. A Fabric API token doesn't work.
- A tool rejects its arguments: leave out optional strings such as `path` and `prefix` instead of sending `null`.
- `onelake_get_principal_access` returns `canRead: false`: it "can report canRead: false even when the same caller can read the item". Test the read itself, as that identity.

## Sign-in and permissions

### `AADSTS700213` or `AADSTS70021` in the Azure login step (OIDC)

Entra has no federated credential whose subject matches the token GitHub sent. Matching is case-sensitive, and the error shows the subject GitHub sent ([Breaking changes, August 2024](https://learn.microsoft.com/entra/identity-platform/reference-breaking-changes#august-2024)). Compare it with the subjects on the app:

```bash
APP_ID=$(az ad app list --display-name gh-fabric-workspace-provisioner --query "[0].appId" -o tsv)
az ad app federated-credential list --id "$APP_ID" --query "[].subject" -o tsv
```

Each workflow needs its own credential, with a subject that ends like this:

| Workflow | Subject ends with |
|---|---|
| `validate.yml` | `:pull_request` |
| `drift.yml` | `:ref:refs/heads/main` |
| `provision.yml` | `:environment:production` |

A job that uses an environment sends the environment name instead of the branch ([OpenID Connect reference](https://docs.github.com/en/actions/reference/security/oidc#filtering-for-a-specific-environment)). If the subject GitHub sent starts with `repo:<owner>@<owner-id>/`, the repository uses [immutable subject claims](https://docs.github.com/en/actions/reference/security/oidc#immutable-subject-claims), and every credential needs that prefix. Fix or add the credentials as in [Add the federated credentials](setup.md#add-the-federated-credentials).

A new or changed credential takes a short time to propagate, and sign-ins in that window can fail with `AADSTS70021`. Wait a few minutes and rerun the job ([Time for federated credential changes to propagate](https://learn.microsoft.com/entra/workload-id/workload-identity-federation-considerations#time-for-federated-credential-changes-to-propagate)).

The `validate` login step continues on error, so with `LIVE_CHECKS=true` a failed sign-in shows up later as [`live check skipped`](#live-check-skipped).

### `AADSTS700016` in the Azure login step

The tenant has no app with that client ID. Check the `AZURE_CLIENT_ID` and `AZURE_TENANT_ID` repository variables against the values you [recorded](setup.md#record-your-values).

### Sign-in works, but a call returns 401 or 403

The scripts stop and print the call, the status, the error and a hint about what's missing. The service principal needs:

| Call | What the service principal needs |
|---|---|
| Any Fabric call | Its group in the tenant setting "Service principals can call Fabric public APIs" |
| Create Workspace | Its group in "Service principals can create workspaces, connections, and deployment pipelines" and in **Create workspaces**, and Contributor permissions on the capacity |
| Assign To Capacity | The Admin role on the workspace and Contributor permissions on the capacity |
| Update Workspace, Add Workspace Role Assignment, Apply Workspace Tags (Preview) | The Admin role on the workspace |
| Admin List Workspaces and List Workspace Access Details (Preview), in `drift.py` | Its group in "Service principals can access read-only admin APIs", and no Power BI or Fabric API permissions that need admin consent |
| Microsoft Graph groups (`validate.py` live checks) | `GroupMember.Read.All` or `Group.Read.All`, with admin consent |
| Microsoft Graph users (`provision.py`) | `User.Read.All`, with admin consent |

A tenant setting change can take up to 15 minutes to apply. [What the service principal holds](identity-model.md#what-the-service-principal-holds) explains each grant. Don't fix a 403 by making the service principal a Fabric administrator or a capacity administrator.

### Exit codes

| Script | Exit code | Meaning |
|---|---|---|
| `validate.py` | 0 | Every manifest passes the blocking rules. Warnings don't change the exit code. |
| `validate.py` | 1 | At least one manifest fails a blocking rule. |
| `validate.py` | 2 | A live check returned 401 or 403, so validation stopped and no manifest has a result. |
| `provision.py` | 0 | No manifest failed. Lines with `warn:` don't change the exit code, so read the log. |
| `provision.py` | 1 | At least one manifest failed: search the log for `ERROR processing`. The other manifests were still processed. |
| `provision.py` | 3 | A call returned 401 or 403. The run stopped at that manifest. |
| `drift.py` | 0 | No drift. |
| `drift.py` | 1 | The script crashed. Read the traceback in the job log. |
| `drift.py` | 2 | Drift found. The workflow opens an issue. |
| `drift.py` | 3 | A call returned 401 or 403, so the check didn't run. |

## Fabric REST

### `429` or `exhausted retries`

Fabric limits how many calls a caller can make. `_request` in `scripts/_fabric.py` makes up to five attempts on 429, 502, 503 and 504. Between attempts, it waits as long as `Retry-After` says, up to an hour, or without it 2 seconds, doubling each time. If the fifth attempt fails too, the error says `exhausted retries` and gives the last status. List Tags allows 25 requests a minute, and each admin workspace API allows 200 requests an hour. Wait and rerun. Route any call you add through `_request`.

### The workspace name is taken

Workspace names must be unique ([Create a workspace](https://learn.microsoft.com/fabric/fundamentals/create-workspaces)). `provision.py` looks for the name only among workspaces the service principal has a role on. If someone else's workspace has the name, the script tries to create it, and the log shows `ERROR processing` with the error Fabric returned. Rename the manifest and its file, or have an Admin of that workspace add the service principal as Admin. The next run then updates the workspace's description and capacity, and adds the missing owners and tags.

### `not in approvedCapacities` or `could not resolve the capacity ID`

The manifest's `capacity` must be an entry in `approvedCapacities` in `rules/policy.yaml`. `provision.py` uses that entry's `capacityId` unless it's empty or a placeholder. Next it tries the `FABRIC_CAPACITY_ID` variable, then a capacity whose name matches the entry. List Capacities only returns capacities the caller is an administrator or contributor of, so the name lookup needs the [Contributor permissions](setup.md#give-the-group-contributor-permissions-on-each-capacity).

Put the real capacity IDs in `rules/policy.yaml`, and copy the file to `api/policy.yaml`, which must stay identical. In a lab, you can set `FABRIC_CAPACITY_ID` instead: it applies to every entry whose `capacityId` is empty or a placeholder.

### The workspace stays on its old capacity

Assign To Capacity is asynchronous: Fabric accepts the request and moves the workspace afterward ([Assign To Capacity](https://learn.microsoft.com/rest/api/fabric/core/workspaces/assign-to-capacity)). A `warn: assignToCapacity:` line in the log means the request failed and the run went on. A move to a capacity in another region fails while the workspace holds items that can't move between regions ([Capacity reassignment restrictions](https://learn.microsoft.com/fabric/admin/portal-workspace-capacity-reassignment#restrictions-on-moving-workspaces-around)). `drift.py` doesn't compare capacities, so check the workspace in Fabric. Challenge 03 extends `provision.py` to fail the run when a capacity assignment fails, and `drift.py` to compare capacities.

### An owner isn't added

Look for these lines in the provision log:

- `warn: could not resolve UPN … to object ID, skipping`: Microsoft Graph found no user with that user principal name. Check the spelling, or use the user's object ID.
- `warn: role assignment failed for …`: Fabric rejected the assignment. The message after it says why.

`provision.py` only adds missing role assignments, so a run can't lock anyone out. It doesn't change a role someone already holds or remove anyone. `drift.py` reports those differences until you fix them in Fabric.

If the manifest changes an owner's role, the script tries to add that owner again with the new role, because it compares principal and role together. If Fabric refuses, the log shows `warn: role assignment failed for …`. The script never calls Update Workspace Role Assignment, so change the role in Fabric.

### A tag isn't applied

`warn: tag '…' isn't a tenant tag or a tag of this workspace's domain; skipping it` means no tag with that name is in scope. `provision.py` looks for a tenant tag first, then a tag of the workspace's domain. It doesn't assign domains, so a domain tag applies only once the workspace is in that domain. For a workspace in a subdomain, it also skips the parent domain's tags, although Fabric offers them in the subdomain's workspaces ([Define tags](https://learn.microsoft.com/fabric/governance/tags-define)). After challenge 03's Task 4, `resolve_tag_ids()` also accepts the parent domain's tags: it reads the subdomain's `parentDomainId` with the admin [Get Domain](https://learn.microsoft.com/rest/api/fabric/admin/domains/get-domain) API. The warning then says the tag "isn't a tenant tag or a tag of this workspace's domain or its parent domain".

A Fabric administrator creates tenant tags, and a Fabric or domain administrator creates domain tags ([Define tags](https://learn.microsoft.com/fabric/governance/tags-define)). A workspace takes up to 10 tags ([Apply tags](https://learn.microsoft.com/fabric/governance/tags-apply)). With `LIVE_CHECKS=true`, `validate.py` warns about unknown tags before the merge. `provision.py` never removes tags, and `drift.py` reports missing and extra tags.

### The workspace has no sensitivity label

That's expected. Labels apply to items, Fabric has no workspace label API, and the scripts don't apply the manifest's `sensitivityLabel`. [Keep the service principal out of admin roles](setup.md#keep-the-service-principal-out-of-admin-roles) lists the ways to label the items.

## GitHub

### A job stays queued

All three workflows run on a self-hosted runner with the label `fabric-gov`. Check that one is online under **Settings** > **Actions** > **Runners**. A `provision` job that's waiting for review needs a required reviewer of the `production` environment to approve it.

### `validate` doesn't run, or its required check stays pending

`validate` runs only when a pull request changes `workspaces/`, `rules/`, `schemas/`, `scripts/` or `.github/workflows/validate.yml`. After challenge 03, a change to `domains/` or `capacities/` starts it too, and with `LIVE_CHECKS=true` it also runs `apply_domains.py --dry-run`. After challenge 08, a change to `pipelines/` or `fabric/` starts it too. GitHub keeps a skipped required check pending ([Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushpull_requestpull_request_targetpathspaths-ignore)), so a pull request that changes only other files needs someone allowed to bypass the rule to merge it. See [Configure the repository](setup.md#configure-the-repository).

### `validate` reports "No workspace manifests changed in this PR"

The workflow checks the manifests a pull request adds or changes. If the pull request changes `rules/`, `schemas/` or `scripts/` (`FULL_RUN_PREFIXES` in `scripts/validate.py`), or `git diff` against the base branch fails, it checks every manifest. You get this message when the pull request adds or changes no manifest and changes nothing in those folders, for example when it only deletes a manifest or edits the workflow. After challenge 03, `FULL_RUN_PREFIXES` includes `domains/`, and the report lists the domain and capacity files on every run, so this message no longer appears. To check every manifest anyway, run this with the virtual environment from [`ModuleNotFoundError`](#modulenotfounderror):

```bash
.venv/bin/python scripts/validate.py
```

### `provision` or `drift` never runs

Under **Actions**, select the workflow, and if it's disabled, choose **Enable workflow**. `provision` runs when a push to `main` changes `workspaces/`, `rules/`, `scripts/` or its workflow file, or when you run it from **Actions**. After challenge 03, a push that changes `domains/` or `capacities/` starts it too, and it runs `apply_domains.py` before `provision.py`. Scheduled runs use the workflow file on the default branch, and in a public repository GitHub disables them after 60 days without repository activity ([Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)).

### A new drift issue every day

`drift` opens a new issue each day it finds drift, and never updates or closes an earlier one. It counts every active workspace in the tenant that has no manifest as unmanaged, and every managed workspace the service principal has no role on as not visible. In a shared tenant, set the repository variable `DRIFT_UNMANAGED_PATTERN` to a regular expression that matches your managed names, such as `(prd|stg|dev|sbx)-.*`. Only workspaces whose whole name matches it then count as unmanaged ([One-time setup](setup.md#configure-the-repository)). Without it, drift reports the tenant's other workspaces every day. If the pattern isn't a valid regular expression, `drift.py` exits 1 without a report. To bring a workspace under management, have one of its Admins add the service principal as Admin, then merge a manifest for it. After you fix the drift, run **drift** from **Actions** and close the old issues.

### A pull request merged without code owner review

A branch protection rule or ruleset must require review from Code Owners. GitHub skips invalid lines in `CODEOWNERS`, owners need write access, and teams must be visible ([About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)). List the errors:

```bash
gh api repos/{owner}/{repo}/codeowners/errors
```

### A push that changes `.github/workflows/` is refused

GitHub refuses it when your token lacks the `workflow` scope. If Git signs in with the GitHub CLI, add the scope:

```bash
gh auth refresh --scopes workflow
```

With a fine-grained personal access token, give it the Workflows permission with read and write access.

## Scripts

### `ModuleNotFoundError`

The scripts need the packages in `scripts/requirements.txt`. The workflows install them. Locally, create a virtual environment and run the scripts from it:

```bash
python3 -m venv .venv
.venv/bin/pip install -r scripts/requirements.txt
.venv/bin/python scripts/validate.py
```

### `live check skipped`

With `LIVE_CHECKS=true`, a live check that fails for a reason other than 401 or 403 becomes this warning, and validation goes on. Usually the sign-in failed. In CI, read the log of the "Azure login (OIDC, optional live checks)" step. Locally, sign in with `az login --allow-no-subscriptions`, or leave `LIVE_CHECKS` unset: it's `false` by default.

### `group … not found in Entra`

With `LIVE_CHECKS=true`, `validate.py` looks up each group owner in Microsoft Graph by object ID, and blocks the manifest when Graph doesn't find it. A display name doesn't work, and neither does the placeholder `44444444-4444-4444-4444-444444444444` in the sample manifest. Replace it with the object ID of a real group, as in the [Smoke test](setup.md#smoke-test). To look up a group's object ID by its name, here `grp_fabric_dev_plt_admin`:

```bash
az ad group show --group grp_fabric_dev_plt_admin --query id -o tsv
```

## Catalog metadata

### Update Item rejects the service principal

Update Item supports a service principal only "When the item type in the call is supported" ([Update Item](https://learn.microsoft.com/rest/api/fabric/core/items/update-item)), and Learn names no error code for the other types. Set the description in the portal to the manifest's text. `apply_catalog.py` and `provision_items.py` write only what changed, so the next run skips the item, and drift stays clean. Add each item type that rejects the service principal to this entry, as challenge 09's Task 3 asks.

### An endorsement finding doesn't clear

No API writes endorsement. Either correct the manifest's `endorsement`, or change the item's endorsement in its settings in the portal. Promoting needs write permission on the item, and certifying also needs authorization from a Fabric administrator ([Endorsement](https://learn.microsoft.com/fabric/fundamentals/endorsement-promote-certify)). If nobody on your team can certify, a Fabric administrator can authorize you in the Certification tenant setting, or delegate certification setup to domain administrators ([Enable item certification](https://learn.microsoft.com/fabric/admin/endorsement-certification-enable)). A lakehouse without `endorsementDetails` is listed as unchecked, which isn't drift. After the fix, run **drift** from **Actions** and close the old issues, as in [A new drift issue every day](#a-new-drift-issue-every-day).

### Govern shows old numbers, or isn't there

A Fabric administrator's view refreshes once a day. An item owner's view refreshes each time Govern opens, and **Refresh** gets the latest data ([Govern](https://learn.microsoft.com/fabric/governance/onelake-catalog-govern)). Govern isn't available when Private Link is activated, and it doesn't support guest users. There, use the `onelake-catalog-cli` report in `catalog/reports/`.

## OneLake security

### A read test doesn't match the roles

Role changes take about 5 minutes to apply, and changes to a group's members about an hour. Engines with their own cache can take another hour ([Data access control model](https://learn.microsoft.com/fabric/onelake/security/data-access-control-model)). Wait that long, then check these ([Troubleshoot OneLake security for SQL analytics endpoints](https://learn.microsoft.com/fabric/onelake/security/troubleshoot-onelake-security-for-sql-analytics-endpoints)):

- The test user is a Viewer of the workspace, has no other access to the lakehouse, and is in the groups your test expects. Admins, Members and Contributors bypass the roles.
- A user, not the service principal, owns the lakehouse, and that user is an Admin, Member or Contributor. To take it over, open the lakehouse's settings and select **Take over** on the **About** tab. You need read and write permissions on the lakehouse ([Take over item ownership](https://learn.microsoft.com/fabric/fundamentals/item-ownership-take-over)).
- The SQL analytics endpoint uses User's identity access mode. New endpoints start in delegated identity mode, so an Admin or Member switches each one: open the endpoint, then **Security** > **View data access mode** > **Data access mode settings** > **User's identity access mode** > **Apply**.
- No role member is a mail-enabled group or a distribution list. OneLake security on the SQL analytics endpoint doesn't support them.
- Nobody renamed a table outside the manifest or edited the endpoint's `OLS_` roles.

### `PreconditionFailed`, or "OneLake security roles changed outside Git"

Someone changed the roles in Fabric outside Git, so `apply_onelake_security.py` didn't apply the manifest and exited 2, and the workflow opened the issue from `onelake-security-report.md`. With `PreconditionFailed`, the change came after the script read the roles, so the report can miss it. Select **Re-run all jobs** on the run that opened the issue: the rerun reads the roles again and opens a new issue that shows the change. Then either:

- Keep the change: add it to the manifest and merge. The run after that merge reports it once more, because it compares the live roles with the manifest's previous version. The live roles already match the manifest, so close that issue too.
- Undo it: run **onelake-security** from **Actions**. A manual run has no previous commit, so it skips that comparison and writes the manifest's roles.

Then close the workflow's issues, and any nightly drift issue that reported the same change.

### `apply_onelake_security.py` stops on 401 or 403

Writing roles needs Reshare on the item, so the service principal must be an Admin or Member of the workspace, as [challenge 10](../challenges/10-onelake-security-as-code/challenge.md)'s prerequisites say. For other causes, see [Sign-in works, but a call returns 401 or 403](#sign-in-works-but-a-call-returns-401-or-403).

### `DataAccessRoleChangeRestrictedByPolicy`

The tenant's "Manage OneLake data access roles" policy doesn't let the caller change the data access roles on this item ([Create Or Update Data Access Roles](https://learn.microsoft.com/rest/api/fabric/core/onelake-data-access-security/create-or-update-data-access-roles)). A retry won't help. Ask your Fabric administrator which callers the policy allows.

### Roles disappeared after the first apply

The bulk call deletes every role the request leaves out. Add the missing roles to the manifest from challenge 10's Task 1 export, and merge. With `keepDefaultReader: true`, the script copies the live `DefaultReader` role, so it can't bring back a deleted one. Users who relied on `DefaultReader` lose data access even with ReadAll, so give them a role in the manifest.

## Network

### `apply_network.py` exits 3, or the policy won't apply

Exit 3 means a call returned 401 or 403. Setting the policy needs the Admin role on the workspace ([Set Network Communication Policy](https://learn.microsoft.com/rest/api/fabric/core/workspaces/set-network-communication-policy)). Then check these:

- The three tenant settings under Advanced networking are on. The inbound setting is off by default and can take up to 15 minutes to apply.
- The workspace is on an F SKU capacity, not a trial.
- `Microsoft.Network` is re-registered on your Azure subscription.
- The workspace holds only item types that outbound access protection supports. You can't turn it on otherwise ([Outbound access protection](https://learn.microsoft.com/fabric/security/workspace-outbound-access-protection-overview)).

If the write fails because the ETag changed, someone edited the policy after the script read it. Find out what they changed before you rerun **network** from **Actions**: the rerun replaces their edit with the manifest.

### `RequestDeniedByInboundPolicy`, or you're locked out

> **Preview** (checked 2026-12-12): Set Firewall Rules API — [Learn](https://learn.microsoft.com/rest/api/fabric/core/workspaces/set-firewall-rules). GA route: set the rules in the portal under Workspace settings > Inbound networking.

Inbound `Deny` can also block the pipeline's own calls from the self-hosted runner. Add the runner's public IP to the rules, or set the rules in the portal and keep the manifest as the record. The runner can still fix the policy, because the communication policy API "remains accessible from public networks, even if public access to the workspace is blocked", although tenant-level network restrictions still apply ([Private links support](https://learn.microsoft.com/fabric/security/security-workspace-level-private-links-support)). If a bad IP rule locks you out, Learn says to "use the API to update IP firewall rules" ([IP firewall](https://learn.microsoft.com/fabric/security/security-workspace-level-firewall-overview)).

### A read from outside the allowed network still works

The firewall rules apply only while inbound is `Deny`, so check the live policy first. Denying public access can take up to 30 minutes to take effect, so retry for that long before you record a failed test ([Set up private links](https://learn.microsoft.com/fabric/security/security-workspace-level-private-links-set-up)).

### Sessions start slowly, or `pip install` fails

Both are expected with outbound access protection. It turns off starter pools, so sessions take about 3–5 minutes to start, and Spark can't reach PyPI. Download the wheel files and their dependencies on another machine, and upload them to the environment as custom libraries, which Learn recommends, or host a PyPI mirror. JFrog Artifactory and Azure Artifact Feed connections aren't supported in workspaces with outbound access protection ([Manage libraries with outbound access protection](https://learn.microsoft.com/fabric/data-engineering/environment-manage-library-with-outbound-access-protection)).

### `audit_external_shares.py` exits 2 or 3

Exit 2 means a share isn't in `network/external-shares.yaml`. Add the shares you approve to the file, and revoke the others. Learn warns that "A revoked external data share can't be restored" ([Manage external data sharing](https://learn.microsoft.com/fabric/governance/external-data-sharing-manage)).

Exit 3 means a call returned 401 or 403. Learn says: "To use this API, enable the External data sharing admin switch for the calling principal" ([List External Data Shares](https://learn.microsoft.com/rest/api/fabric/admin/external-data-shares-provider/list-external-data-shares)). For the service principal, add `sg-fabric-workspace-provisioner` to the "External data sharing" tenant setting, and check that the group is in "Service principals can access read-only admin APIs" and "Service principals can access admin APIs used for updates". The External data sharing setting also lets the service principal create shares. If it shouldn't, have a Fabric administrator run the audit instead.

## Tenant settings

### 403 after a tenant settings apply

If the apply took `sg-fabric-workspace-provisioner` out of a setting it needs, the job removed its own access. A Fabric administrator adds the group back under **OneLake catalog** > **Govern** > **Configurations** > **Tenant settings**, or **Settings** > **Admin portal** > **Tenant settings** where Govern isn't available. Then fix `tenant/settings.yaml` to match. A tenant setting change can take up to 15 minutes to apply ([About tenant settings](https://learn.microsoft.com/fabric/admin/about-tenant-settings)). Before you merge a change, check the plan comment for changes to the group's own settings. For other 403s, see [Sign-in works, but a call returns 401 or 403](#sign-in-works-but-a-call-returns-401-or-403).

## Fabric policies

> **Preview** (checked 2026-12-12): Fabric policies and the policy set APIs — [Learn](https://learn.microsoft.com/fabric/governance/fabric-policies-overview). GA route: Task 7 of [challenge 12](../challenges/12-tenant-settings-policies-as-code/challenge.md).

### Policies aren't available

Fabric policies aren't available in West Europe, North Europe or West US. On a capacity in those regions, do challenge 12's Task 7 instead. Elsewhere, check that a Fabric administrator turned on the Policies tenant setting, and that it includes the capacity admin if it's limited to security groups.

### The skill can't create the policy set

Create it in the portal: in `sbx-plt-policies`, select **New item** > **Policy set**, and set **Policy set scope** to **A capacity**. You can't change the scope later. Then let the skill add the rule.

### The policy set isn't enforced

A new policy set stays inactive until the capacity admin activates it, and "Git doesn't support activation" ([Fabric policies REST API](https://learn.microsoft.com/fabric/governance/fabric-policies-rest-api)). The service principal can't activate it either, because it isn't a capacity admin. In the set's **Status** menu, select **Active** and then the capacity, or call the [Activate Policy Set API](https://learn.microsoft.com/rest/api/fabric/policyset/activation/activate) with the capacity's ID as `capacityId`. A capacity has one active set, and the API replaces an active set only with `allowReplace=true`; the default is false. The Policies Center, under **OneLake catalog** > **Govern**, shows the active set. Changes take up to 15 minutes to apply.

### A policy blocks the wrong items

Rule values are API item types, not portal names: a pipeline is `DataPipeline` ([Policy set definition](https://learn.microsoft.com/rest/api/fabric/articles/item-management/definitions/policyset-definition)). Once a policy has rules, it blocks every item creation that no rule allows. Changes take up to 15 minutes to apply. Before you change a rule, find the denied operation in the Fabric audit logs.

## Purview transition

### The load notebook stops on a table

The error names the table. Check that every CSV file from `data/purview-export/` is in the `purview-export` folder under `Files` in `purview_export`, and that `purview_export` is the notebook's default lakehouse. If you changed either while a session was running, restart the session. `custom_access_use_case` is empty by design. A complete load ends with "Loaded 27 of 27 tables."

### The real export doesn't arrive, or doesn't load

> **Preview** (checked 2026-12-12): Solution integrations, the Purview portal page where self-serve analytics is set up — [Learn](https://learn.microsoft.com/purview/unified-catalog-self-serve-analytics). GA route: the synthetic export in `data/purview-export/`.

A Data Governance Administrator sets up the real export. If it doesn't arrive or doesn't load, check these:

- Managed private endpoints: "Publishing Unified Catalog metadata to a Fabric workspace isn't supported in Fabric tenants with Managed Private Endpoints enabled." Learn's workaround is a Fabric tenant without them.
- Only governed assets: "Purview only publishes governed assets data."
- The Purview managed identity is a Contributor on `sbx-plt-purview-assess`, through `access/sbx-plt-purview-assess.yaml`.
- The export lands under `Files` as Delta Parquet, one PascalCase folder per table under `DomainModel`. Don't run the notebook on it: under `Tables`, create a OneLake shortcut to each table folder you need.
- Before you run `inventory.sql` and `holders.sql`, check each table's columns and change the names in both scripts.
- A deleted and re-created asset gets a new ID, so match assets across exports by name.

### A read test fails after an access change

Workspace access changes take effect the next time the user signs in to Fabric ([Give access to workspaces](https://learn.microsoft.com/fabric/fundamentals/give-access-workspaces)), so sign in again as the test identity. With OneLake security on, allow up to two hours, as in [A read test doesn't match the roles](#a-read-test-doesnt-match-the-roles). If the producer's read fails too, fix that first: until it works, a refused read proves nothing about access.
