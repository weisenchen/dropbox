# Managing Devin Organization Units Effectively

**An Administrator's Operating Guide — verified against docs.devin.ai (September 2026)**

**Created:** October 4, 2026
**Version:** 1.0
**Scope:** Devin Enterprise administrators who own organization design, membership, cost, and environment governance. Complements `DEVIN_ORG_ADMIN_COMPLETE_GUIDE_2026.md` (setup walkthrough) and `DEVIN_ENTERPRISE_GOVERNANCE_MODEL_2026_EN.md` (governance pillars) — this paper focuses on the **organization unit as the primary operating boundary**.

---

## 1. Executive Summary

In Devin Enterprise, an **organization** is not a folder — it is a self-contained operating unit with four hard boundaries:

| Boundary | What it means |
|---|---|
| **Environment** | Each org has its own environment configuration layered on the enterprise blueprint, built into a snapshot that every session in that org boots from |
| **Repository access** | Repos are granted to the **organization**, and every member of that org can reach every org repo — access is not per-user |
| **Membership** | Users can belong to multiple orgs, but permissions are scoped per org |
| **Billing** | Each org has its own ACU limits and usage tracking → natural cost center |

**Six operating principles that follow from this model:**

1. **Map one org to one team boundary** — ideally one GitHub/GitLab team, one IdP group, one budget line. This single decision drives access, cost allocation, and environment inheritance.
2. **Grant repos at org level, never per person.** If two teams need the same repo, they belong in the same org — or you accept that repo sharing means access sharing.
3. **Make IdP groups the source of truth** for membership and roles (SSO + SCIM), not manual invites.
4. **Put shared configuration in the enterprise blueprint by default**; keep org blueprints for genuinely team-specific tooling.
5. **Cap cost with the budget tree + per-budget user tiers**, not with ad-hoc nagging.
6. **Operate on a cadence**: weekly environment health, monthly cost review, quarterly access audit.

---

## 2. The Org Unit Model

### 2.1 Hierarchy

```
Enterprise Account
├── Organization A (E-commerce Platform)
│   ├── Members: full-stack devs, PMs
│   └── Repos: web-app, mobile-app, api-service, shared-components
├── Organization B (Analytics Platform)
│   ├── Members: data engineers, backend devs
│   └── Repos: data-pipeline, analytics-api, reporting-dashboard
└── Organization C (Infrastructure & Security)
    ├── Members: platform engineers, security engineers
    └── Repos: infrastructure, deployment-scripts, security-tools
```

Enterprises can have **unlimited organizations**. Access flows: **Enterprise Admin** creates orgs, grants repo permissions, manages enterprise settings → **Org Admins** invite members and manage their org → **Members** run sessions within their org.

### 2.2 The recommended mapping

| GitHub Team | Devin Organization | IdP Group | Budget line |
|---|---|---|---|
| `ecommerce-platform` | E-commerce Platform | `product-ecommerce` | Product / E-commerce |
| `analytics-platform` | Analytics Platform | `product-analytics` | Product / Analytics |
| `payments-team` | Payments Platform | `product-payments` | Product / Payments |
| `platform-infra` | Infrastructure | `eng-platform` | R&D / Platform |

### 2.3 Decision framework

| Question | Guidance |
|---|---|
| How are teams organized today? | Mirror existing team boundaries. Teams that collaborate daily on the same codebase should share an org. |
| Which repos does each team need? | Group by **shared repo access**, not by job title. All org members get all org repos. |
| How do you budget? | Orgs are cost centers — align them with the way finance already allocates spend. |
| How big should an org be? | 5–50 members works well. Below ~3, the org adds overhead without isolation value; above ~50, repo access becomes too broad and per-user limits too coarse. |

### 2.4 Anti-patterns

| Anti-pattern | Why it fails | Fix |
|---|---|---|
| One giant org for the whole company | Everyone can read every repo; cost attribution impossible; environment is lowest-common-denominator | Split by team + repo access |
| One org per person | No shared environment value, budget tree becomes unmanageable, snapshots multiply | Orgs per team, per-user limits for individual control |
| One org per repository | Explodes org count, duplicates blueprints, fragments budgets | Org = team; repo blueprints handle per-repo setup |
| Orgs that don't match IdP groups | Manual membership drift, no clean offboarding | Re-map orgs to IdP groups, enable SCIM |

---

## 3. Roles & Access Control

### 3.1 Default roles (all plans with multi-user)

| Role | Can do |
|---|---|
| **Member** | Start sessions; view/contribute to most org resources (knowledge, playbooks, secrets, snapshots) |
| **Admin** | All member rights + billing, integrations, membership, org-level settings |
| **DeepWiki Only** | Access limited to DeepWiki and Ask Devin |

### 3.2 Enterprise role split

| Role | Key permissions |
|---|---|
| **Enterprise Admin** | Full enterprise settings; create orgs; invite to orgs; connect source repos; manage billing; manage budgets |
| **Organization Admin** | Invite members to their org; manage that org's resources |
| **Member** | Run sessions inside their org |

### 3.3 Custom roles (RBAC)

Enterprise plans can define **custom roles** with fine-grained permissions, at two scopes:

- **Organization-level roles** — apply only inside the assigned org (e.g., a "Reviewer" who can read but not change secrets).
- **Account-level (enterprise) roles** — apply across every org; users automatically inherit the corresponding org permissions everywhere.

Only Enterprise Admins (or holders of **Manage Account Membership**) can configure roles. Roles can be **auto-assigned from SSO IdP groups**, which is the only way this scales.

**Permissions worth knowing:**

| Permission | Grants |
|---|---|
| `Manage Account Membership` | Create/assign custom roles, manage membership at scale |
| `ManageIPWhitelist` | View/change enterprise IP access lists |
| `Manage security profiles` | Create/bind security profiles (separate from general settings) |
| `View organization metrics` | Devin Insights / Devin Coach analytics |
| `Manage enterprise settings` | Guardrails and other enterprise-wide settings |

**Practice:** least privilege by default; three or four roles is usually enough (Admin, Developer, Reviewer, Read-only). Review role assignments quarterly against actual usage.

---

## 4. Identity Lifecycle (SSO + SCIM + IdP groups)

### 4.1 SSO

Supported IdPs: **Okta, Microsoft Entra ID, SAML, OIDC (generic)**. SSO is available on Teams and Enterprise. Use unified login so org membership follows identity, not invite emails.

### 4.2 SCIM 2.0

SCIM provisions **users** (create/read/list/update/deactivate/delete) and **groups** (create/read/list/update/delete) from your IdP in real time:

- Users are created before first login; no invite needed.
- Deactivating a user in the IdP removes enterprise membership **immediately**; reactivating restores it.
- SCIM-pushed groups appear as IdP groups → map them to enterprise roles and org access exactly like SSO-synced groups. Renaming a SCIM group in the IdP **preserves** its role/org mappings.

> ⚠️ **Turn off just-in-time (JIT) provisioning when using SCIM.** Otherwise groups re-sync on every login and conflict with SCIM pushes.

### 4.3 Group → org → role mapping

1. Create IdP groups per team (`product-ecommerce`, `eng-platform`, …).
2. Map each group to one org (and optionally an org role).
3. Map groups to budget **usage tiers** so cost limits follow team membership automatically.
4. Let SCIM keep it in sync; keep manual invites only for break-glass cases.

### 4.4 Onboarding / offboarding checklist

| Step | Onboarding | Offboarding |
|---|---|---|
| 1 | Add user to team IdP group | Remove from all team IdP groups |
| 2 | SCIM creates the account | SCIM deactivates the account |
| 3 | Verify org membership + role | Verify org memberships revoked |
| 4 | Verify tier/budget assignment | Confirm personal secrets/sessions are not reused |
| 5 | Point to org knowledge + playbooks | Rotate any shared secret the person could read |
| 6 | First session with a playbook | Review their open sessions; hand off or close |

**Audit trail:** keep a monthly report of members without IdP group coverage (manual invites are drift), and admins whose enterprise role exceeds their job function.

---

## 5. Environment Management per Org

### 5.1 Blueprint tiers

| Tier | Holds | Rule of thumb |
|---|---|---|
| **Enterprise blueprint** | Runtimes, security tooling, corporate certificates, internal CLIs, proxy config, shared registry auth | **Default home for anything that applies — or could apply — to all orgs.** It is fine to install more than every org uses |
| **Organization blueprint** | Team-specific tools and config that should not leak to other orgs | Only what is genuinely team-specific |
| **Repository blueprint** | Per-project dependencies, maintenance commands, repo knowledge | `npm install`, `uv sync`, lint/test commands |

**Knowledge is additive across tiers** — Devin sees enterprise + org + repo knowledge. Use enterprise for company standards, org for team conventions, repo for project commands.

### 5.2 Rollout health page

The Enterprise **Rollout** page is the single pane for environment health:

| Metric | Meaning |
|---|---|
| Organizations | Count in the enterprise |
| Healthy environments | `healthy / total` — orgs whose latest build fully succeeded |
| Unconfigured organizations | No repos configured and no org-level config |
| Needs attention | Configured orgs with failing/partial builds or no usable snapshot |

Per-org columns: configured repos, latest build (**Success / Partial / Failed**), and a **No snapshot** badge for orgs falling back to the base image.

### 5.3 Phased adoption

1. **Validate the enterprise baseline** — build the enterprise blueprint, confirm a real session boots and can use the tools.
2. **Add org + repo configuration** — start with two or three representative orgs, then expand.
3. **Monitor build health** — after each phase, investigate missing blueprints, partial/failed builds, consecutive failures, stale builds. A passing build is a checkpoint, not proof: run a real session on a representative repo.

### 5.4 Build pinning policy

Pin only for: an in-flight critical release, active debugging, or immediate rollback after a regression. **Never pin to avoid fixing a broken blueprint** — pins don't expire, and only builds **less than 7 days old** can be pinned. A forgotten pin silently freezes an org on a stale environment.

### 5.5 Common org architectures

| Pattern | Blueprint strategy |
|---|---|
| Monorepo org | Enterprise blueprint for shared tooling; repo blueprint with subshells per project |
| Multi-repo org (microservices) | Shared tooling + registry config in the **org** blueprint; repo blueprints only for maintenance/knowledge |
| Shared infrastructure org | Enterprise base + org blueprint with Terraform/kubectl/cloud CLIs; other orgs don't get them |
| Isolated project orgs | Enterprise base still applies; org blueprint only for truly unique tooling |

---

## 6. Cost Governance (ACU)

### 6.1 What you are charged for

ACUs accrue from work Devin actually performs: number and complexity of actions (planning, context gathering, execution, browser, code execution) plus VM time. **Sleeping sessions consume nothing** (auto-sleep after 5 minutes idle by default). Windows sessions cost ~9% more than Linux; macOS currently has no surcharge (promotional).

**Cost drivers to coach:** task complexity, prompt specificity, codebase/context size, number of files touched, session runtime, conversation length, and amount of back-and-forth.

### 6.2 The budget tree

```
Account budget (root, monthly ACU cap)
├── Engineering budget
│   ├── Payments org
│   └── Search org
└── Marketing budget
    └── Content org
```

Rules that matter operationally:

- Up to **three levels deep**; every org belongs to **exactly one** budget; new orgs land under the Account budget unless you choose otherwise.
- Usage counts toward **every ancestor**. When any budget on the path is exhausted, that whole branch stops.
- **Child limits may sum above the parent** — the parent still caps the combined total.
- **The monthly window starts on your billing-phase day**, not the 1st. A temporary limit replaces the budget cap for the current window only.

**When a budget runs out:** new sessions cannot start, running sessions sleep, CLI/Desktop requests are blocked; users see "Increase your organization's usage limit." Usage resumes next window or when an admin raises/temporarily raises the limit.

### 6.3 Per-user limits: tiers, IdP mappings, overrides

- Each budget with a linked org has its **own tiers plus a default tier**.
- A tier sets a **monthly ACU allocation per member** (not a shared pool).
- Map IdP groups to tiers so membership changes adjust limits automatically.
- Tier resolution order: **explicit assignment → highest-priority IdP-mapped tier → default tier**.
- **Per-member overrides**: temporary (until end of cycle) or permanent.
- **Delegation**: share a budget with a team lead; they can create child budgets and set limits, but cannot raise the shared budget's own limit.

### 6.4 Cost operating rhythm

| Frequency | Action |
|---|---|
| Weekly | Top-10 consumers by org and by user; sessions with unusually high ACU per merged PR |
| Monthly | Budget utilization vs plan; re-tier anyone consistently at >90% or <20%; review temporary overrides |
| Quarterly | Re-baseline tiers from three billing cycles of data; check org-to-budget mapping still matches the org chart |

**Levers, in order of impact:** (1) scope and prompt quality, (2) fewer/larger sessions instead of many tiny ones, (3) Devin Coach prompt prechecks, (4) tiers/limits, (5) budget caps.

---

## 7. Security Controls per Org

### 7.1 Secrets

Secrets cascade **enterprise → organization → repository**, with more specific scopes taking precedence; personal, session, and Bot-level secrets also exist.

| Scope | Use for |
|---|---|
| Enterprise | Internal registry tokens, corporate proxy auth, shared service keys |
| Organization | Team deployment keys, team-specific API tokens |
| Repository | Per-project API keys and service accounts |

**Hygiene:** never put secrets in YAML (they leak into logs/build artifacts); rotate regularly (takes effect on next build); use descriptive names; audit which secrets exist and who can read them; prefer a dedicated `devin@company.com` account for shared logins.

### 7.2 Security profiles

A profile is a reusable bundle of restrictions, scoped to an org or the enterprise, bound in a hierarchy: **enterprise default → org default → automation pin → session selection**. Sessions resolve their profile at boot and each wake/reboot — edits don't retroactively change a running session.

| Restriction | Options |
|---|---|
| Network policy | Allowlist of hostnames (`*.github.com`, `registry.npmjs.org`); everything else blocked |
| MCP access | Allowlist of MCP servers; optional **Devin MCP read-only** |
| Git access level | **Read-only** (clone/fetch only) or **Full** (push + PRs) |
| GitHub CLI token | Remove `gh` token entirely from the machine |

**Enforcement levels:** *Recommended* (a default others can override) vs *Mandatory* (a floor — lower levels can only tighten). Use **Mandatory read-only git + tight network allowlist** for sensitive orgs (payments, infra); Recommended elsewhere.

### 7.3 Other enterprise controls

| Control | Notes |
|---|---|
| **AI Guardrails** | Enterprise-wide only (cannot vary by org). Actions: `log_only`, `warn_user`, `block_message`; targets prompt injection and data exfiltration; every trigger is logged with user, rule, action, session link |
| **IP access lists** | CIDR allowlist enforced for API (401) and webapp; managed via Enterprise API v3; requires `ManageIPWhitelist`. Add all office/VPN egress ranges before enabling |
| **Attribution filtering** | Checks generated code against public code before writing; Enterprise only, not self-serve (contact `support@cognition.ai`) |
| **SSO enforcement** | Prerequisite for group-based org access; pair with SCIM and JIT off |

---

## 8. Operating Cadence & KPIs

### 8.1 Cadence

| Cadence | Checklist |
|---|---|
| **Weekly (30 min)** | Rollout page: healthy %, failed/partial builds, unconfigured orgs · budget burn vs pace · blocked sessions (budget or environment) |
| **Monthly (60 min)** | Org membership drift (members without IdP groups) · role assignment review · top ACU consumers · temporary overrides expiring · guardrail events triage |
| **Quarterly (half day)** | Org structure vs org chart · budget/tier re-baseline · secret inventory + rotation · security profile bindings · pilot a new Devin capability in one org |

### 8.2 KPIs

| KPI | Definition | Healthy signal |
|---|---|---|
| Environment health | Orgs with latest successful build ÷ total orgs | > 90% |
| Budget utilization | ACU used ÷ budget limit, per org | 60–85% (room to absorb spikes) |
| Cost efficiency | ACU per merged PR | Stable or falling quarter over quarter |
| Session success | Sessions ending in a merged PR or completed task | Rising trend, org by org |
| Time to first PR | Session start → first PR opened | Falling |
| Blocked work | Sessions stopped by budget/environment | Near zero; spikes = mis-sized limits |
| Prompt quality | Devin Coach suggestion acceptance rate | Rising |
| Access hygiene | Members without IdP group coverage | 0 |

---

## 9. 30 / 60 / 90-Day Rollout Plan

| Phase | Goals | Deliverables |
|---|---|---|
| **Days 1–30: Pilot** | Prove the model in 1–2 orgs | Enterprise blueprint + one org blueprint healthy · SSO live · SCIM syncing · budget + tiers for the pilot · 5–10 playbooks · baseline KPIs |
| **Days 31–60: Scale** | Add orgs by team boundary | Org blueprint per team · IdP group → org → tier mappings · security profiles bound (mandatory for sensitive orgs) · weekly health review ritual |
| **Days 61–90: Optimize** | Cost and quality | Tier re-baseline from real usage · Devin Coach enabled · guardrails tuned · quarterly audit calendar · exec dashboard from Consumption + Rollout pages |

---

## 10. Common Pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Repo access granted per person | Inconsistent access, audit pain | Move to org-level repo grants |
| Org per person/repo | Org sprawl, duplicated blueprints | Re-org to team boundaries; use repo blueprints |
| Manual invites alongside SCIM | Membership drift, stale admins | Turn off JIT; make IdP the source of truth |
| Shared config copied into every org blueprint | Every change is N edits, drift appears | Move to enterprise blueprint |
| Pinning builds to hide a broken blueprint | Silent stale environments | Fix the blueprint; pin only <7 days, with an expiry reminder |
| Budgets with no user tiers | One power user consumes the pool | Add tiers + IdP group mappings |
| Guardrails expected per org | Confusion when settings are global | Guardrails are enterprise-wide; use security profiles for per-org restrictions |
| Security profiles edited mid-session | Changes appear not to work | Profiles resolve at boot/wake — restart the session |
| Secrets in blueprint YAML | Leaks in logs/artifacts | Use the secrets UI; rotate |
| No cost review cadence | Budget surprises at month end | Weekly top-10 + monthly utilization review |

---

## 11. Quick Reference

| Task | Where |
|---|---|
| Create orgs | Enterprise Settings → Organizations → Create organization |
| Enterprise membership / roles | Enterprise Settings → Membership (Members · Roles tabs) |
| Org membership | Org Settings → Membership |
| Budgets / tiers | Enterprise Settings → Usage policies → Budgets / Usage tiers |
| Consumption | Enterprise Settings → Consumption · Org Settings → Analytics (Consumption tab) |
| Environment health | Enterprise Settings → Rollout |
| Environment config | Settings → Environment → Blueprints |
| Secrets | Settings → Resources → Secrets (org/personal) · repo blueprint (repo scope) |
| Security profiles | Org: Settings → Customization → Security profiles · Enterprise: Enterprise settings → Security profiles |
| Guardrails | Settings → Guardrails (Manage enterprise settings) |
| IdP groups / SSO / SCIM | Enterprise Settings → Security & access |
| Devin Coach / Insights | Settings → Devin Insights (Coach tab) |
| Session cost | Session Insights |

---

## 12. Sources

- Organizations: https://docs.devin.ai/enterprise/getting-started/organizations
- Enterprise getting started: https://docs.devin.ai/enterprise/getting-started/get-started
- Invite your team / roles: https://docs.devin.ai/product-guides/invite-team
- Custom roles & RBAC: https://docs.devin.ai/enterprise/security-access/custom-roles
- IdP groups: https://docs.devin.ai/enterprise/security-access/idp-groups
- SCIM: https://docs.devin.ai/enterprise/security-access/scim
- SSO guide: https://docs.devin.ai/enterprise/security-access/sso/guide
- Enterprise billing & ACUs: https://docs.devin.ai/admin/billing/enterprise
- Budgets: https://docs.devin.ai/admin/billing/budgets
- Usage: https://docs.devin.ai/admin/billing/usage
- Enterprise user limits & tiers: https://docs.devin.ai/enterprise/features/usage-policies
- Environment management: https://docs.devin.ai/enterprise/environment-management/overview
- Environment best practices: https://docs.devin.ai/enterprise/environment-management/best-practices
- Rollout health: https://docs.devin.ai/enterprise/environment-management/rollout
- Secrets: https://docs.devin.ai/product-guides/secrets
- Security profiles: https://docs.devin.ai/product-guides/security-profiles
- AI Guardrails: https://docs.devin.ai/enterprise/features/ai-guardrails
- IP access lists: https://docs.devin.ai/enterprise/security-access/ip-access-lists
- Attribution filtering: https://docs.devin.ai/enterprise/features/attribution-filtering
- Devin Coach: https://docs.devin.ai/enterprise/features/devin-coach
- Security at Cognition: https://docs.devin.ai/admin/security
