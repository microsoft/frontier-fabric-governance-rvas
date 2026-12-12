# Delivery Guide — Agentic Governance Blueprint for Fabric

> **Audience:** facilitators, coaches, customer-engagement leads, and event
> organizers who are running this blueprint as a workshop, RVAS (Real Value Acceleration Solutions), or guided
> customer engagement.
>
> **Participant-facing instructions live in
> [`challenges/`](../challenges/).** This document is everything *around* the
> challenges: timings, pre-flight, coaching, judging, and how to evolve the
> blueprint after each delivery.

---

## 1. What this blueprint is (and isn't)

The **Agentic Governance Blueprint for Fabric** is an agent-assisted governance
framework of repeatable templates, checks, and guided exercises for building a
PR-driven Fabric control plane from an empty tenant. Reuse it across customers
and improve it through delivery feedback.

- Use it as a 1-day immersion, a 2-day RVAS, a multi-week customer
  engagement, or self-paced enablement.
- Use it to codify a customer's standards, generate their first auditable
  artifacts, and seed a long-lived governance repo they own.
- Don't use it as a CTF. Coaching the *why* matters more than withholding
  the *how*.

## 2. Delivery formats

Pick the format that matches the customer's goals and experience. Every
format reuses the same `challenges/` content; only scope and timing change.

| Format | Duration | Audience | Coverage | Notes |
|---|---|---|---|---|
| **Express demo** | 90 min | Execs, architects | Walk through 00 + 01 already-provisioned | No hands-on; live narration of an existing PR + run |
| **1-day immersion** | 6–7 hrs | Platform + data engineers | 00 → 01 → pick **two** of 02, 03, 04, 11, and 12 (12 needs 03) | Skip Capstone; finish with a guided demo |
| **2-day RVAS** | 12–14 hrs | Mixed teams of 3–5 | 00 → 01 → four or five of 02–05, 07, 08, 11, and 12, split across sub-teams in dependency order → Capstone | Default format; judging + prizes optional |
| **Multi-week engagement** | 5–9 weeks | Customer platform team | Every challenge, in a real tenant, on real workloads | Coach attends weekly working sessions; ends with the customer's own private copy |
| **Self-paced enablement** | rolling | Individuals | Any subset | Async coach Q&A |

> **Rule of thumb:** every team needs Challenge 00 done **before** the clock
> starts on the actual workshop. Don't burn workshop time on tenant + identity
> setup unless that's the *only* learning objective.

## 3. Pre-event checklist (organizer / coach)

Complete this checklist **2 weeks before** delivery to reserve workshop time
for the challenges.

### 3.1 Tenant + identity

- [ ] An F SKU, F2 or larger, not a trial. `approvedCapacities` names two
      capacities, one for sbx, dev, and stg and one for prd; in a lab, both
      can be the same capacity (see [`docs/setup.md`](setup.md)).
- [ ] Notebooks started interactively or through the API don't queue: when
      the capacity's Spark VCores are all in use, a new run fails with HTTP
      430. Challenges 02, 05, 08, 11, and 13 run notebooks this way, so on a
      small shared capacity have teams take turns, or use a larger SKU
      ([Learn](https://learn.microsoft.com/fabric/data-engineering/spark-job-concurrency-and-queueing)).
- [ ] One SPN per team, or one shared SPN with federated credentials for
      each team's copy ([Federated credentials](identity-model.md#federated-credentials)).
      An app takes at most 20 federated credentials. Each copy needs three,
      and Challenge 08 adds a fourth, so a shared SPN covers at most six
      teams, or five if they run Challenge 08
      ([Learn](https://learn.microsoft.com/entra/workload-id/workload-identity-federation-considerations)).
      Unless everyone who can push is trusted, pick one of the options in
      [Pull request runs](identity-model.md#pull-request-runs).
- [ ] A Fabric administrator turned on the [`docs/setup.md`](setup.md) tenant
      settings for the SPN's security group, and a capacity admin gave the
      group Contributor permissions on each capacity. Allow ≥ 15 min before
      you smoke-test, and up to an hour for Challenge 06's AI settings.
- [ ] The SPN is never a Fabric administrator or a capacity admin, and is in
      no sensitivity label publishing policy
      ([What it never gets](identity-model.md#what-it-never-gets)).
- [ ] People booked: a Fabric administrator with the sensitivity labels in
      their publishing policy, a capacity admin for each capacity, a
      Privileged Role Administrator or Global Administrator for Microsoft
      Graph admin consent, and a compliance administrator for Challenge
      03's label and DLP tasks.
- [ ] One tenant per team, or a shared tenant with unique workspace names
      (see [The workspace name is taken](troubleshooting.md#the-workspace-name-is-taken))
      and `DRIFT_UNMANAGED_PATTERN` set. In a shared tenant, Challenge 12
      runs plan-only and Challenge 11 keeps tenant-level Private Link off.

### 3.2 GitHub

- [ ] A GitHub Enterprise Cloud org that allows Copilot CLI. Each team works
      in its own private copy of this repo (Challenge 00 § Task 1).
- [ ] Repo variables `AZURE_TENANT_ID` and `AZURE_CLIENT_ID`, plus the
      optional ones in [`docs/setup.md`](setup.md) (e.g.,
      `FABRIC_CAPACITY_ID`, `LIVE_CHECKS`, `DRIFT_UNMANAGED_PATTERN`).
- [ ] `production` environment created with required reviewers, and its
      deployments limited to `main`.
- [ ] A ruleset on `main` (Challenge 00 § Task 9): a required PR, Code
      Owners review, the `validate` status check, and no force pushes.
- [ ] The `fabric-gov` self-hosted runner online, the workflows enabled
      under **Actions**, and the CODEOWNERS team replaced.

### 3.3 Per-participant prerequisites

Send participants **one week ahead**:

- [ ] Microsoft Entra ID account in the event tenant (or guest invite).
- [ ] GitHub Copilot CLI installed, with a Copilot plan that allows it. VS
      Code with GitHub Copilot can also use the MCP servers.
- [ ] Node.js 22+, Python 3.12+, Git, Azure CLI, and GitHub CLI installed
      locally.
- [ ] The `fabric` MCP server added and signed in, and `fabric-local` added
      with `az login` done (see [`docs/mcp-and-skills.md`](mcp-and-skills.md)).
- [ ] The `fabric-skills` plugin installed. Teams doing Challenge 07 also
      install `powerbi-authoring`.
- [ ] Smoke-test prompts from Challenge 00 § Task 8 all return useful answers.

### 3.4 Coaching capacity

| Cohort size | Recommended coaches |
|---|---|
| 1 team (3–5 people) | 1 coach |
| 2–3 teams | 1 coach + 1 floater |
| 4–6 teams | 2 coaches + 1 floater |
| 7+ teams | 1 coach per 3 teams + 1 lead facilitator |

Coaches should have completed Challenges 00, 01, and the challenges they will
shepherd at least once.

### 3.5 Materials to have on hand

- [ ] Latest copy of [`docs/troubleshooting.md`](troubleshooting.md) open in a tab.
- [ ] [`docs/glossary.md`](glossary.md) printed or open for newcomers.
- [ ] Shared chat channel for the event (Teams / Slack / Discord).
- [ ] Feedback form link (see § 8).
- [ ] Optional: prize / certificate template for the Capstone winners.

## 4. Sample agendas

Agendas assume Challenge 00 is **complete** before day 1.

### 4.1 One-day immersion (6.5 hrs of content + breaks)

| Time | Block | Notes |
|---|---|---|
| 09:00 | Kickoff + Blueprint overview | 15 min slides, 15 min repo walkthrough |
| 09:30 | Challenge 01 — Workspace as code | Everyone does this |
| 11:30 | Break | |
| 11:45 | Pick one of: 02 / 03 / 04 / 11 | Coach assigns based on customer pain |
| 13:00 | Lunch | |
| 14:00 | Pick another of: 02 / 03 / 04 / 11 / 12 (12 needs 03) | Coach assigns based on customer pain |
| 16:30 | Show & tell (10 min/team) | No formal judging |
| 17:00 | Retro + feedback form | |

### 4.2 Two-day RVAS (default)

**Day 1**

| Time | Block |
|---|---|
| 09:00 | Kickoff, team formation, blueprint overview |
| 09:30 | Challenge 01 (all teams) |
| 11:30 | Break |
| 11:45 | Challenges 02 and 03 split across sub-teams, OR 04 OR 11 (team choice) |
| 13:00 | Lunch |
| 14:00 | Challenge 05 (needs 02 and 03) OR 04 OR 11 OR 12 (team choice; 12 needs 03) |
| 16:00 | Break |
| 16:15 | Stretch goal sprint OR start Capstone planning |
| 17:00 | Day 1 retro |

**Day 2**

| Time | Block |
|---|---|
| 09:00 | Standup — what's blocking each team |
| 09:30 | Challenge 08 (needs 05) OR 07 (team choice) |
| 12:00 | Lunch |
| 13:00 | Capstone build |
| 16:00 | Demos (10 min/team, see § 6) |
| 17:00 | Judging + awards + retro + feedback form |

Challenge 06 needs 08, so it doesn't fit in two days. Offer it as a follow-up.

### 4.3 Multi-week customer engagement

| Week | Focus |
|---|---|
| 0 | Pre-flight (§ 3); kickoff call |
| 1 | Challenges 00 + 01 in customer tenant |
| 2 | Challenge 02 (items) + Challenge 03 (domains/capacities) |
| 3 | Challenge 04 (RBAC) + Challenge 11 (network guardrails) |
| 4 | Challenge 05 (medallion) on a real customer use-case + Challenge 10 (OneLake security) |
| 5 | Challenge 07 (audit + observability) + Challenge 12 (tenant settings) |
| 6 | Challenge 08 (promotion pipelines) |
| 7 | Challenge 06 (data agent) + Challenge 09 (catalog metadata) |
| 8 | Challenge 13 (Purview Data Governance transition) |
| 9 | Capstone — production cutover of one real workload; retro; handover |

## 5. Per-challenge facilitator cards

> Durations are **median wall-clock** assuming 2–3 motivated engineers with
> Challenge 00 complete. Halve for solo experts, double for first-timers.

### Challenge 00 — Setup
- **Difficulty:** Medium · **Duration:** 120–150 min · **Dependencies:** none
- **Coach watch-outs:**
  - If Azure sign-in fails with `AADSTS700213` or `AADSTS70021`, compare the
    subject in the error with the federated credentials. Matching is
    case-sensitive, and repos with immutable subjects use the
    `repo:<owner>@<owner-id>/<repo>@<repo-id>` prefix (see
    [Sign-in and permissions](troubleshooting.md#sign-in-and-permissions)).
  - Tenant settings take **up to 15 min** to propagate; participants will
    re-run and assume they broke things.
  - Anyone who can push a branch can make `validate` sign in as the SPN, so
    keep each copy private and limit who can push
    ([Pull request runs](identity-model.md#pull-request-runs)).
  - The Microsoft MCP Server for IT Admins is an optional stretch goal. It
    finds users and groups by name and runs as the signed-in user, never the
    SPN ([IT Admins server](mcp-and-skills.md#optional-microsoft-mcp-server-for-it-admins)).
- **Done when:** the § Task 8 smoke-test prompts called tools from both MCP
  servers, the smoke-test PR passed `validate`, and a manual drift run signed
  in through OIDC and opened a drift issue.

### Challenge 01 — Workspace as code
- **Difficulty:** Foundational · **Duration:** 90–120 min · **Dependencies:** 00
- **Coach watch-outs:**
  - Don't let teams skip the deliberate-failure task (§ Task 2); it shows
    how validation blocks a bad request.
  - Drift detection requires participants to make an out-of-band change in the
    portal; some will be reluctant to "break" things. Encourage it.
  - Drift matches workspaces to manifests by name and writes no marker. In a
    shared tenant, set `DRIFT_UNMANAGED_PATTERN` so other teams' workspaces
    don't show as unmanaged.
- **Done when:** `dev-plt-myteam-playground` and `dev-plt-sample-hello` exist
  with the role assignments in their manifests; a drift report listed the
  three portal changes and the fix cleared them; and a merged PR retired
  `dev-plt-decom-test`.

### Challenge 02 — Items as code
- **Difficulty:** Medium · **Duration:** 150–210 min · **Dependencies:** 00, 01
- **Coach watch-outs:**
  - Item kinds have different naming regexes; participants often start with one
    and forget to parameterize.
  - Use the local MCP `docs_item-definitions` tool for payload schemas
    rather than reconstructing them from web search.
  - Skills generate code; **manifest stays the source of truth**. Watch for
    teams treating Skill output as authoritative.
  - A shortcut's authentication mode can't change once it exists (§ Task 7).
- **Done when:** the items exist with the descriptions, tags, and labels in
  their manifests; the deliberate failures fail validation; a second run
  writes nothing; and a tag removed in the portal shows as drift until a
  `provision.yml` run restores it.

### Challenge 03 — Domains, capacities and sensitivity labels
- **Difficulty:** Medium · **Duration:** 180–240 min · **Dependencies:** 00, 01
- **Coach watch-outs:**
  - The SPN calls the domain and scanner APIs through the two admin API
    tenant settings; it's never a Fabric administrator. Verify before
    starting.
  - Label-promotion CODEOWNERS rule is easy to mis-scope — review the path
    glob with the team.
  - People apply labels (§ Task 5), not the SPN. Book a Fabric administrator
    with the labels in their publishing policy, and a compliance
    administrator to map label names to IDs.
  - § Task 2 needs a capacity admin of each capacity.
- **Done when:** `prd-fin-revenue` on `contosononprodf2` fails
  `capacity-allowed-for-env`; a portal domain move or label removal makes
  drift exit 2 and open an issue; and a `prd-*.yaml` change can't merge
  without a `fabric-security` approval.

### Challenge 04 — Access & RBAC lifecycle
- **Difficulty:** Medium · **Duration:** 150–210 min · **Dependencies:** 00, 01
- **Coach watch-outs:**
  - Group-first vs User-by-exception is the whole challenge. If teams default
    to User principals, redirect early.
  - JIT break-glass is a core task (§ Task 5): the `break-glass` label sets a
    24-hour `expiresOn`, and within an hour of expiry the assignment is gone
    and a PR removes the binding.
  - The SPN's Microsoft Graph application permissions resolve UPNs. The
    Microsoft MCP Server for IT Admins is optional and runs as the signed-in
    user.
- **Done when:** a PR that adds a User Admin to a workspace whose manifest
  says `environment: prd` is blocked; the review workflow opens a PR for an
  expiring binding; and a break-glass assignment is gone within an hour of
  expiry.

### Challenge 05 — Medallion architecture bootstrap
- **Difficulty:** Medium-High · **Duration:** 240–330 min · **Dependencies:** 00, 01, 02, 03
- **Coach watch-outs:**
  - Notebook runs fail with HTTP 430 when the capacity's Spark VCores are all
    in use; on a small shared capacity, have teams take turns (see § 3.1).
  - Ask the `e2e-medallion-architecture` Skill only for the layers you need,
    and for files only.
  - `semantic-model-authoring` comes with `fabric-skills`; this challenge
    doesn't need `powerbi-authoring`.
  - A person certifies the gold items (§ Task 6), because no API writes
    endorsement. Decide before the event who can certify.
- **Done when:** bronze, silver, and gold hold data and gold refreshes at
  04:00 UTC; `sm_gold_revenue` was created from the repo's files and reads
  gold in Direct Lake mode; both gold items are Certified and labeled
  Confidential; and drift flags an endorsement mismatch until they're
  certified again.

### Challenge 06 — Fabric data agent governance
- **Difficulty:** High · **Duration:** 210–300 min · **Dependencies:** 00, 01, 02, 03, 04, 05, 08
- **Coach watch-outs:**
  - This challenge has the **strictest prereq chain** — confirm 05 and 08 are
    done, so the gold layer is in `prd-fin-revenue`.
  - Agree the banned phrases with the customer *before* the event; teams add
    them to `rules/agent/banned_phrases.yaml` in § Task 3.
  - Needs a paid F2+ or P1+ capacity, with sources in the same region as the
    agent's capacity. AI tenant settings take up to an hour to apply, and the
    cross-geo settings are needed only outside the EU data boundary and the
    US.
  - Purview DSPM stretch goal requires Purview integration set up — flag as
    advanced.
- **Done when:** the agent is published and shared with
  `sg-fin-revenue-agent-users`, and a test account in the group gets answers
  from every declared source; `agents/evidence/` holds the example questions
  and the refusal, and a dated review of the AI tenant settings (§ Task 7);
  and drift reports the throwaway agent as unmanaged.

### Challenge 07 — Audit & observability
- **Difficulty:** High (densest Skills usage) · **Duration:** 390–480 min · **Dependencies:** 00, 01
- **Coach watch-outs:**
  - Five Skills plus the Core MCP across eleven tasks — pace accordingly.
    Some teams will only finish § Task 1 to § Task 3.
  - The webhook (§ Task 3) needs `gh` with admin rights on the team's copy.
    There's no fallback, so check before the event.
  - Needs an Azure subscription for the Function app and key vault, plus
    Azure Functions Core Tools.
  - Activator rules use change conditions. A state condition such as
    **Is greater than** sends an email every hour (§ Task 8).
  - § Task 10 and § Task 11 need a Fabric administrator and a capacity admin,
    and the Capacity Metrics app needs a Power BI license.
  - With both plugins installed, a warning about `powerbi-modeling-mcp` is
    expected ([Skills for Fabric](mcp-and-skills.md#skills-for-fabric)).
- **Done when:** a PR in the team's copy shows up in `pr_events()`, and the
  three rejected `provision` runs sent an email within the hour.

### Challenge 08 — Deployment pipelines
- **Difficulty:** Medium-High · **Duration:** 300–420 min · **Dependencies:** 00, 01, 02, 03, 05
- **Coach watch-outs:**
  - Requires a manifest per stage: dev from Challenge 02, stg from Challenge
    05, and prd from Challenge 03 § Task 3. Many teams arrive with only dev.
  - Rollback is a core task (§ Task 7): revert the merge on `main` and
    promote the revert. There's no `revert/prd` label, and data doesn't roll
    back.
  - The promote workflow runs on `pull_request_target` with
    `types: [labeled]`; participants often expect `pull_request`.
- **Done when:** `promote/stg` deploys only the declared items to stg;
  `promote/prd` waits for a production reviewer; and after a promoted
  revert, stg and prd hold the earlier definitions.

### Challenge 09 — OneLake catalog metadata
- **Difficulty:** Medium · **Duration:** 120–180 min · **Dependencies:** 00, 01, 02, 03, 05
- **Coach watch-outs:**
  - The tag APIs allow 25 requests a minute.
  - No API writes endorsement, so decide before the event who certifies.
  - Each drift run opens a new issue; close them after a clean rerun.
  - Govern isn't available when Private Link is activated; the Skill's
    report is the view there.
- **Done when:** a merge sets descriptions and tags with no portal clicks;
  removing certification in the portal opens an Endorsement finding; and the
  coverage report shows no governed item without a description or a tag.

### Challenge 10 — OneLake security as code
- **Difficulty:** High · **Duration:** 180–240 min · **Dependencies:** 00, 01, 02, 04
- **Coach watch-outs:**
  - A user, not the SPN, owns `lh_sales`, and its SQL analytics endpoint uses
    User's identity access mode.
  - Roles restrict only Viewers and users with item Read, so the test
    identity must be a Viewer.
  - Use security groups that aren't mail-enabled.
  - § Task 5 needs the tenant setting that lets apps external to Fabric
    access OneLake data.
- **Done when:** a merge updates the roles on `lh_sales` with no portal
  clicks; a role edited in the portal makes the next apply stop and open a
  `drift/onelake-security` issue; and the denied-read test passes.

### Challenge 11 — Network exfiltration guardrails
- **Difficulty:** High · **Duration:** 180–240 min · **Dependencies:** 00, 01
- **Coach watch-outs:**
  - Needs an F SKU, not a trial, and lab workspaces only.
  - Re-register `Microsoft.Network` on the Azure subscription before
    starting.
  - In the protected workspace, Spark sessions take about 3–5 min to start
    and PyPI installs fail.
  - Don't turn on tenant-level Private Link in a shared tenant (§ Task 7).
- **Done when:** a merge sets the workspace's network policy and each network
  PR gets a plan comment; and `docs/network-design.md` records the tenant
  Private Link decision and who runs the external share audit.

### Challenge 12 — Tenant settings and policies as code
- **Difficulty:** Medium · **Duration:** 120–180 min · **Dependencies:** 00, 01, 03
- **Coach watch-outs:**
  - Run plan-only in a shared tenant.
  - § Task 6 or § Task 7 needs a lab-only capacity, with a capacity admin on
    the team.
  - Fabric policies aren't available in West Europe, North Europe, or West
    US; there, do § Task 7 instead of § Task 6.
  - The Copilot defaults changed on 2026-12-08, and standalone Power BI
    Copilot retires on 2027-01-15 (§ Task 5, Preview).
- **Done when:** a merged `tenant/settings.yaml` change updates the setting,
  or posts a plan in plan-only mode; and a portal change opens a drift issue
  with a Tenant settings finding.

### Challenge 13 — Purview Data Governance transition assessment
- **Difficulty:** High · **Duration:** 180–240 min · **Dependencies:** 00, 01, 02, 03, 04, 05, 09
- **Coach watch-outs:**
  - Start with the synthetic export (27 CSV files). A real export is set up
    on Purview's Solution integrations page, which is Preview; the
    synthetic export is the GA route.
  - The pilot needs the silver and gold layers with data in
    `prd-fin-revenue`; without them, pilot in `dev-fin-revenue`.
  - The certifier needs write permission on both gold items and must be in a
    security group named in the certification setting.
  - Only a real export needs the Data Governance Administrator role.
- **Done when:** `purview_export` holds the 27 tables of the synthetic
  export; every inventory row has a bucket and a source; and
  `scripts/validate_transition.py` passes on `main`.

### Capstone — End-to-end integration
- **Difficulty:** Integration · **Duration:** 240–360 min · **Dependencies:** any 5+
- **Coach watch-outs:**
  - Limit scope: ask teams to pick **any 5+ challenges** and stop.
  - The judging rubric ([`challenges/capstone/challenge.md`](../challenges/capstone/challenge.md))
    is the source of truth — use it as the demo checklist too.
  - The 10-minute demo is a hard limit. Practice ahead.
- **Done when:** a single PR (or short stacked series) exercises the team's
  chosen challenges and all rubric criteria can be demoed live.

## 6. Demo logistics (RVAS format)

Allocate **10 minutes per team**: 7 min demo + 3 min Q&A. Judges score against
the Capstone rubric in real time.

**Required demo content** (every team):

1. The original PR open in GitHub.
2. The sticky validate comment (passing).
3. The provision run with environment approval timestamp.
4. The Fabric portal showing the live resources.
5. The Governance Health report, if the team did Challenge 07.
6. (If they did Challenge 06) the agent answering a sample question.
7. (Optional) an injected drift event with the detector catching it.

**Stage management tips:**

- Pre-share screens; don't waste demo minutes hunting for windows.
- Coach the closer to read the rubric out loud as they hit each item.
- Time-box hard. If the buzzer goes, the next team starts.

## 7. Coaching playbook

1. **Coach the *why*, not the *how*.** The goal is for teams to understand
   the trade-off (e.g., "why CODEOWNERS *and* environment gate?"), not to
   type faster.
2. **Push teams to the agent first.** If a team is stuck writing a payload,
   ask "did you try the local MCP `docs_*` tool for that item kind?" before
   handing them the answer.
3. **Encourage the deliberate-failure task in every challenge.** Watching a
   policy block a bad PR is more memorable than watching a good PR pass.
4. **Surface the audit trail.** Every action a team takes should leave a
   trace: PR, sticky comment, workflow run, drift issue. Show teams where to
   find it.
5. **Time-box stretch goals.** If a team is behind on the main task,
   redirect them away from stretch goals.

**De-escalation patterns:**

| Symptom | First thing to try |
|---|---|
| `401` from the `fabric` MCP server | Run `/mcp auth fabric`; if that fails, remove and re-add the server. |
| `AADSTS700213` or `AADSTS70021` | Compare the subject in the error with the federated credentials; matching is case-sensitive. |
| 403 from Fabric REST in workflow | Read the hint the script prints; tenant settings take up to 15 min. Never make the SPN a Fabric or capacity administrator. |
| `429 Too Many Requests` | The retry in `scripts/_fabric.py` is already handling it; wait. |
| "Skill not available" | Add the `fabric` server (`fabric-skills` doesn't add it), trust the folder, and restart the session. |
| `drift` never runs | Enable it under **Actions**, and check the `fabric-gov` runner is online. |
| A new drift issue every day | In a shared tenant, set `DRIFT_UNMANAGED_PATTERN`. After fixing the drift, run **drift** and close the old issues. |

Full catalog in [`docs/troubleshooting.md`](troubleshooting.md).

## 8. Post-delivery — feedback and iteration

Use PRs to turn delivery feedback into fixes, new requirements, and
customer-specific adaptations.

### 8.1 Collect feedback

At the end of every delivery, capture:

- Per-challenge: difficulty rating (1–5), time taken, what blocked them.
- Cross-cutting: best moment, worst moment, what was missing.
- Net-new asks: scenarios the customer hit that no challenge covers.
- Bugs in the blueprint itself (broken links, stale screenshots, policy gaps).

Use a single feedback form (Forms / Google Forms / GitHub Discussions —
whatever the org standard is) and link it from the closing slide.

### 8.2 Triage feedback into the inbox

Within **5 business days** of the event, the lead facilitator opens a single
**delivery retro PR** that:

1. Adds a `deliveries/<yyyy-mm-dd>-<customer-or-event>.md` file capturing:
   - Format used and headcount.
   - Which challenges were attempted / completed.
   - Aggregated ratings and quotes.
   - The triaged feedback items (see § 8.3).
2. References each net-new item as a GitHub issue (one per actionable
   feedback item) so they can be tracked independently.

### 8.3 Turn feedback into challenges (or challenge changes)

Feedback maps to one of four PR types. Use the type as the PR title prefix.

| Prefix | Meaning | Examples |
|---|---|---|
| `fix:` | Bug or doc rot in an existing challenge | Broken link in 03; outdated screenshot in 07 |
| `enhance:` | Sharpen an existing challenge | Add a new policy rule to 01; clearer success criteria in 04 |
| `adapt:` | Customer-specific variant kept alongside the original | A "regulated insurance" variant of 06 that makes its Purview review of data agent use a required task |
| `feat:` | Brand-new challenge | A "Data Mesh federated governance" challenge for tenants using multiple domains |

> **Every PR that adds or changes challenge content must keep the contract
> defined in [`README.md`](../README.md) § "Contributing back":** each
> challenge demonstrates ≥ 1 MCP server **and** ≥ 1 Skill, and policy / schema
> changes need CODEOWNERS review.

### 8.4 New-challenge checklist

For a customer request handled through a `feat:` PR, the new challenge folder
(`challenges/<NN>-<slug>/`) must include:

- [ ] `challenge.md` following the existing template — Outcome, Why, Learning
      objectives, Prerequisites, Tasks, Success criteria, Stretch goals,
      MCP tips, Skills tips, References.
- [ ] Difficulty + duration estimate added to § 5 of this guide.
- [ ] Dependencies listed in § 5 of this guide, and the challenge added to its
      stage in the README learning-path diagram.
- [ ] At least one MCP tool reference and one Skill reference.
- [ ] At least one deliberate-failure task (a PR that should be blocked).
- [ ] Troubleshooting entries added to [`docs/troubleshooting.md`](troubleshooting.md)
      for the new failure modes you anticipate.
- [ ] An entry in `deliveries/<yyyy-mm-dd>-*.md` documenting which customer
      delivery sourced the challenge.

### 8.5 Adapted-challenge checklist

`adapt:` PRs sit **alongside** the original (don't overwrite it). Layout:

```
challenges/
  06-data-agent-governance/
    challenge.md                       ← canonical
    variants/
      insurance-regulated/
        challenge.md                   ← adapted; references canonical for shared bits
        rules-overlay.yaml             ← additional policy on top of rules/policy.yaml
```

A variant must:

- [ ] Open with a one-paragraph "When to use this variant" framing.
- [ ] Reference the canonical challenge for setup, prereqs, and shared tasks.
- [ ] List only the *delta* tasks, success criteria, and rules.
- [ ] Be tagged in the front-matter (or first heading) with the customer or
      industry it was sourced from, e.g. `variant: insurance-regulated`.

### 8.6 Cadence

| Cadence | Action |
|---|---|
| **After every delivery** | Retro PR with `deliveries/<date>-*.md` + issues |
| **Monthly** | Lead facilitator triages open feedback issues into `fix` / `enhance` / `adapt` / `feat` PRs |
| **Quarterly** | Review § 5 durations + difficulty ratings against the latest deliveries and update |
| **Annually** | Re-evaluate the learning-path graph in the README — are the challenges still the right shape? |

## 9. Suggested feedback questions

Drop these into your feedback form verbatim if useful:

1. Which challenges did you attempt? Which did you complete?
2. Rate each attempted challenge 1–5 on difficulty, 1–5 on clarity, 1–5 on
   business relevance.
3. How long did each challenge take? (in 30-minute buckets)
4. What was the single most useful idea you're taking back to your team?
5. What did you *want* the blueprint to cover that it didn't?
6. Where did the agent (MCP / Skills / Copilot) save you the most time? Where
   did it get in your way?
7. If you had one PR's worth of time to improve the blueprint, what would
   you change?

## 10. References

- [`README.md`](../README.md) — project front door and learning-path diagram
- [`docs/challenges-overview.md`](challenges-overview.md) — customer-facing visual tour of the challenges
- [`docs/setup.md`](setup.md) — one-time operator runbook
- [`docs/identity-model.md`](identity-model.md) — OIDC, federated credentials, SPN scopes
- [`docs/mcp-and-skills.md`](mcp-and-skills.md) — Fabric MCP + Skills install and usage
- [`docs/workspace-approval-workflow.md`](workspace-approval-workflow.md) — Challenge 01 design reference
- [`docs/troubleshooting.md`](troubleshooting.md) — shared error catalog
- [`docs/glossary.md`](glossary.md) — Fabric + governance terminology
- [`docs/persona-training-plan.md`](persona-training-plan.md) — challenge order, Learn training, and certifications by persona
- [`challenges/`](../challenges/) — the participant-facing challenges
