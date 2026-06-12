# SatelliteHR — Role-by-Role Walkthrough & Audit Guide

A clickable tour of the prototype for every role, written against the Phase-1 BRD.
Use it to audit each screen, report bugs, and see exactly what each persona can and
cannot do. For every sidebar item you get: **what it does**, **how it works**, and a
**critique** (⚠ = candidate bug / rough edge, ◇ = honest design note).
After each role: **what the BRD says this role should have that we don't**.

- **Where:** https://satellitehr.polished-mud-fefe.workers.dev (or `npm run dev` → http://localhost:5173)
- **Switching roles:** the user switcher, top-right. There is no real login by recorded
  decision — the switcher *is* the auth story. Company context is the second picker.
- **Resetting the world:** Anita → Platform Tools → Reset & seed. Restores pending
  approvals, the stuck workflow, the expiring passport, everything.
- **Reporting a bug:** note persona + company + page + steps. Every API response carries
  a `_debug` trace (handler, SQL, rule evaluations) visible in the dev panel — include it
  if the bug is data-related.

### How access works (30 seconds)

Authority comes only from **access grants** (user × scope × role). A role is a permission
bundle; the sidebar hides anything your permission set can't open, and the API enforces the
same permissions again server-side. "Manager" is **not** a grant — managerial power derives
from live manager assignments (you see approvals because the route resolved to you).
Custom roles (Wave 4) let a company compose extra bundles from a curated catalog.

### The cast

| Role | BRD role (§5) | Demo persona | Lands on |
|---|---|---|---|
| Employee | Employee – Standard | Priya Sharma, Kabir Bose, Ishaan Verma, Meera Pillai | My start page (ESS home) |
| Manager | Department Head / People Manager | Arjun Nair (manager), Devika Menon (director) | ESS home |
| HR administrator | Company HR Administrator | Sandhya Iyer (MERSW), Rohan Joshi (MERFD), Tanvi Kulkarni (ZNLY) | Dashboard |
| Company owner | Company Super Administrator | **nobody seeded** (see gaps) | — |
| Portfolio manager | Portfolio Manager | Vikram Mehta (Northstar, all 3 companies) | Dashboard |
| Group viewer | Group Reporting Viewer | Farida Khan (Meridian Group: MERSW + MERFD) | Dashboard |
| Platform admin | Platform Super Administrator | Anita Rao | Dashboard (after picking a company) |

---

## 1 · Employee (Priya Sharma)

Sidebar: **Dashboard · Inbox · My Profile · Directory · Org Chart · Leave · Attendance ·
Announcements · Policy documents · Feedback · Assets · Letters**

| Page | What it does / how it works | Critique |
|---|---|---|
| Dashboard (`/`) | Employees get the **ESS home**: leave balances, my requests with live status, who my manager is, latest announcements. Everything an employee usually emails HR about. | ◇ Solid. The "no engagement" fallback card reads well too. |
| Inbox | Approvals routed **to me** plus **My tasks** (asset receipts, policy read-confirms, checklist items). Priya seeds with one open asset-receipt task. Acting writes audit + notifies the requester. | ◇ Good. ⚠ Approvals and tasks are two stacked lists — once both grow, this needs filters/grouping. |
| My Profile | Self-service: edit phone/email/emergency contact (audited in your name); locked fields raise a change request that notifies HR with your note; **email preference** (every time / daily digest / off); read-only view of my policy plans — deliberately without the why-traces. | ◇ Matches BRD 6.16. ⚠ Custom fields ("Work mode", "T-shirt size") don't appear here — HR sees them on my profile but I can't. |
| Directory | Card search of everyone in my company (name/role). Group-role holders search across companies; employees don't. | ◇ Fine. No photos (initials only), no saved searches/export — see gaps. |
| Org Chart | Reporting tree built live from manager assignments — never drawn by hand. | ◇ Still wears its "Preview" pill. No department view, no zoom/export (BRD 6.21.2). |
| Leave | "My leave" tab: balances per type (accrued/used/available), request list, apply drawer — day counts skip weekends + my holiday calendar; min-notice and max-run rules enforced with plain errors. "Team calendar" tab: month grid of who's off around me. | ◇ The engine underneath is the deepest part of the product. ⚠ >5-day requests now route manager → HR (Wave 4) — the apply drawer doesn't warn you about the extra step. |
| Attendance | Punch in/out on the simulated clock; month grid (present/absent/leave/holiday); overtime beyond my shift; "Fix a missed day" → manager approval flips the cell. | ◇ Covers BRD 6.18 web capture + exceptions. |
| Announcements | Targeted company news; "needs acknowledgment" posts show a confirm button. | ◇ Good. |
| Policy documents | Policies targeted at me; read → "I've read this — confirm". Outstanding ones also sit as Inbox tasks, re-reminded every 3 days, manager told after 7. | ◇ Strong BRD 6.11 coverage for the required-ack type. |
| Feedback | Raise anything with an optional **"keep my name out of it"**; follow the conversation; see the outcome note. HR genuinely cannot see who an anonymous submitter is (the audit log keeps the truth). | ◇ One of the best plain-language flows. |
| Assets | ⚠ **Employees see the entire company asset register** — every laptop and who holds it. Read-only (no buttons), but this is an HR screen leaking to everyone. Should show *my* assets only. | Bug candidate #1. |
| Letters | ⚠ **Broken for employees**: the page renders but the API needs `engagement:read`, so it errors. Employees can't request or even see their own letters. | Bug candidate #2 — either hide it from the employee sidebar or build "my letters". |

**Missing for this role vs the BRD:**
- **My documents** — HR tracks document records (passport, visa, expiry) on my profile, but ESS gives me no way to see my own (BRD 6.16.3, 6.22).
- **My letters** — no self-service view or request flow for certificates (BRD 6.28.5 "in-app access").
- **Comp-off** leave type and optional-holiday election aren't modeled (BRD 6.17.2).
- Profile **photo** (directory/BRD 6.21.1) — initials only everywhere.
- "Employee – Limited Access" variant doesn't exist (custom roles could approximate it).

---

## 2 · Manager (Arjun Nair)

Same sidebar as an employee — by design. Managerial power arrives through routing, not menus.

| Surface | What it does / how it works | Critique |
|---|---|---|
| Inbox (approvals) | Leave/probation/attendance-fix cards resolved to me by relationship ("primary manager of Priya"). Each card: requester, details, balance-after, deadline timer with "due in Xh — then goes to Devika". Sitting on it = reminders at 50/75%, escalation past me at 100% (I'm notified it moved). Parallel groups show "2 of 2 still to agree" / "first decision wins". | ◇ The resolved-via line ("Arjun via primary manager of Priya") is the explainability law made visible. |
| Inbox → My team's running requests | Read-only table of my reports' in-flight requests and who they're waiting on. | ⚠ This is the only team view a manager gets — see gaps. |
| Leave → Team calendar | Month grid of my team's approved leave + holidays. | ◇ Good for approve-or-not decisions. |
| Delegation widget (Inbox) | Hand my approvals to someone for a date window; live items redirect; both names stay on the record. | ◇ BRD 6.12.3 covered. |

**Missing for this role vs the BRD:**
- **A team roster page** — "view assigned team members" (BRD 5.6) has no home; the manager
  can't open a report's profile (that needs `engagement:read`). Today they manage people
  they can't look at.
- **Performance workflows** (BRD 5.6, 6.15) — absent across the product (see cross-cutting).
- **Probation: Extend** — the manager card offers approve/reject only; BRD 6.15.2 wants
  Confirm / **Extend** / Initiate Separation. Today a rejection just… leaves the person on
  probation, with no follow-up state. ⚠
- **Initiate lifecycle actions** — transfers/exits are HR-only; BRD lets managers initiate.
- **Shift swap approvals** (BRD 6.18.2) — shift swapping isn't modeled.

---

## 3 · HR Administrator (Sandhya Iyer)

Sidebar adds: **Reports · Employees · Recruitment · Policies · Workflows · Company Setup ·
Import & export · Audit** (plus everything the employee sees).

| Page | What it does / how it works | Critique |
|---|---|---|
| Dashboard | Live company numbers: headcount, on leave today, pending approvals, probation due, joiners, **documents expiring**, headcount by team, latest announcements. | ◇ Good morning-glance. No drill-down clicks from the stat cards (BRD 6.23.2). |
| Reports | Ten canned reports (headcount, joiners/leavers, leave liability, probations due, policy-ack compliance, overtime, grievances, expiring documents…), parameter knobs, CSV download. | ◇ Real and useful. No ad-hoc builder, no scheduled email delivery, no saved views (BRD 6.23.3/4). |
| Inbox | Same as everyone + workflow **needs-attention** notifications land here. | ◇ Fine. |
| Employees | The register: search/filter (status, team, **custom-field values**), Add-employee wizard (PAN dedup that *links* a returning person instead of duplicating; policies auto-assign on hire; onboarding checklist fans out). Profile tabs: Profile (+custom fields card), Policies ("why this plan?" with full provenance), Leave, **Documents** (expiry-tracked records), History (as-of viewer + audit timeline). Lifecycle verbs: confirm, transfer (future-dated, applies itself), change manager (effective-dated), notice/exit (asset warning + exit checklist). | ◇ The golden thread. ⚠ Wizard collects custom fields but not documents — first passport entry is a second trip. |
| Directory / Org Chart / Leave / Attendance | As employee, plus: Leave gains **Register** (all requests; direct-approve and balance-adjust, both demanding a written reason) and **Holidays** tabs; Attendance gains the employee picker and the **Shifts** panel (catalog + assignment). | ◇ HR override powers all audit correctly (BRD 6.17.4 / 6.18.7). |
| Recruitment | Pipeline kanban (drag stages, click for full story: notes, interviews + scorecards, offer) and Open roles (requisitions with candidate/hired counts). Offers route through the real engine (department head, 72h); accepted offers **convert** through the same dedup'd hire flow. | ◇ End-to-end per BRD 6.13. Missing: requisition *approval* workflow (they create as open), reference checks, offer letter templates. |
| Policies | Per-domain tabs (Leave plans, Holiday calendars, Probation plans, Approval schemes) + **Documents**. Plans: versioned, drafts, activate moves everyone with history; simple builders alongside raw JSON. Rules: ordered first-match targeting with **Simulate before Apply** showing exactly who changes. | ◇ Law 4/5 are the product's spine and they demo beautifully. ⚠ Rule conditions don't include custom fields (recorded stretch goal). |
| Workflows | Approval schemes builder (now with parallel approvers, quorum, plain-language conditions), **Running** monitor with SLA bars, **Needs attention** queue with reassign-with-reason, Delegations table. | ◇ BRD 6.25 fully demonstrated, including Wave-4 parallel/conditional. |
| Company Setup | Departments/Grades trees (n-level), Positions, Locations (+ **Share with group**), Org roles (HR partner / department head with a resolution-preview widget), Checklists (joining/exit templates), **Extra fields** (custom fields), **Access roles** (read-only for HR — see critique). | ◇ Dense but each tab is small. ⚠ HR can *see* Access roles but mutating needs `grants:write`, which no seeded company user holds — only Anita can actually use the role editor (BRD 5.5 puts this on Company Super Admin, who isn't seeded). |
| Import & export | Paste/upload CSV → **preview verdicts** (create/link/error per row, PAN dedup catches) → all-or-nothing commit through the live hire service → **undo by batch**. Balance adjustments likewise. Exports: 5 entity CSVs + one ZIP archive. | ◇ The rollback story is genuinely rollback-safe. Missing: master-data imports (departments/locations), attendance import, XLS/JSON formats (BRD 6.24.1/2). |
| Audit | The permanent logbook: filter by entity/action, before/after diffs, request grouping. Every mutation in the product lands here in the same batch that wrote it. | ◇ Law 8. Strongest compliance surface in the prototype. |

**Missing for this role vs the BRD:**
- **Performance module** (BRD 6.15.1, 5.6) — no goals/reviews/evaluation workflows at all.
- **Probation Extend** outcome (6.15.2) — see manager section.
- **Exit clearance as parallel-by-function workflow** (6.15.4) — we fan out an exit
  *checklist* instead; close in spirit, no per-function sign-off gates.
- **Announcement scheduling/expiry** (6.14.2) — publishes now, never expires.
- **Policy ack types & due dates** (6.11.3/4) — only "required with 3d/7d cadence";
  no optional/read-only types, no fixed/hire-relative due dates, no transfer-triggered re-ack.
- **Letters** (6.28) — render-only with two templates; no approval workflow, PDF output,
  versioning, reissue, or distribution tracking.
- **Attendance capture** beyond web punch (6.18.1) — no biometric/API/CSV import; no
  rosters or shift-swap; statutory working-hours config deliberately report-level.
- **HR's own ESS** — Sandhya has an HR-Manager employment record, but her grant bundle
  lacks `self:read`/`leave:self`: no My Profile, and "My leave" only half-works. ⚠ Seed
  should give HR admins an `employee_self` grant too — they're employees in real life.
- Custom fields cover **employees only** — BRD 6.26.1 also wants companies, locations,
  departments, groups, positions; type list and regex masks are slimmer than 6.26.3/4.

---

## 4 · Company owner (Company Super Administrator) — ⚠ unheld role

The role exists in the permission catalog (everything HR has **plus** `grants:write` and
`company:settings`) and the Access-roles UI is built for it — but **no seeded persona holds
it**, so its two unique powers (the role editor, the group-reporting opt-in toggle) are only
demonstrable as Anita. Recommendation: seed one (e.g., promote Devika or add a "Meridian
Software Owner" persona). The BRD's other tenant roles — **Company IT/Security Admin** and
**Finance/Compliance Viewer** — don't exist as built-ins; the custom-role editor can
approximate the viewer (audit:read + reports:read + directory:read) but not the IT admin
(SSO/MFA config doesn't exist — auth was descoped by decision).

---

## 5 · Portfolio manager (Vikram Mehta)

Sidebar: **Dashboard · Reports · Portfolio · Inbox · Employees · Directory · Org Chart ·
Leave · Attendance · Recruitment · Announcements · Policy documents · Feedback · Assets ·
Letters · Policies · Import & export**

| Page | What it does / how it works | Critique |
|---|---|---|
| Portfolio | One card per company he covers — headcount, on-leave, pending approvals, probation due — the cross-company morning glance. | ◇ BRD 4.2 in one screen. |
| Context switching | The company picker swaps his entire working context with no re-login; every page re-scopes. This is BRD objective #7/8 working end-to-end. | ◇ Try it: same Employees page, three different companies. |
| Employees / Recruitment / Leave / Attendance / Import & export | Full HR-grade operations inside whichever company he's switched to (`engagement:read/write`, `leave:read`). | ◇ Matches "Portfolio HR Operations". |
| Reports | The catalog plus the **"All my companies"** toggle → consolidated tables with a Company column — but **only companies that opted in** (Zenley won't appear until someone flips it, and both the flip and every consolidated run are audited). | ◇ This is the §B governance story; show it off. |
| Policies | Read-only (`policy:read`): he can see every company's plans and rules but not edit. | ⚠ BRD 5.3 says portfolio managers "enforce standardization across portfolio companies" — with no `policy:write` and no template-push tooling, he can observe drift but not fix it. |

**Missing for this role vs the BRD:**
- **Workflows monitor** — no `workflow:read`, so he can't see Running/Needs-attention or
  reassign in companies he operates. Odd for an operations role. ⚠
- **Standardization tooling** (5.3) — nothing to compare or push policies across his
  portfolio; templates are platform-only.
- **Audit access** — he can hire and fire but can't read the audit log of his companies.
- BRD's **Portfolio HR Operations** and **Portfolio Read-Only/Auditor** sub-roles don't
  exist as distinct bundles (Vikram is all three at once).

---

## 6 · Group viewer (Farida Khan)

Sidebar: **Dashboard · Reports · Portfolio · Inbox · Directory · Org Chart · Attendance ·
Announcements · Policy documents · Feedback · Assets · Letters**

| Page | What it does / how it works | Critique |
|---|---|---|
| Directory | Her headline feature: **cross-company search** across the Meridian group, with company labels on every card. | ◇ BRD 6.21.4 working. |
| Reports | Full catalog + consolidated toggle across opted-in group members. | ◇ Right-sized for "leadership visibility". |
| Portfolio | Same cards as Vikram, scoped to her group. | ◇ Fine. |
| Dashboard | She lands on the **operational company dashboard** of whichever company she's switched into. | ◇ Defensible (counts only), but "no transactional rights" leadership roles might better land on Portfolio. |
| Attendance | ⚠ Near-empty husk: she has no engagement (no punch row) and no `engagement:read` (no employee picker) — an empty grid with no explanation. | Bug candidate #3: hide it or explain it for engagement-less users. |
| Feedback | ⚠ The "Share feedback" button is offered but submitting fails — grievances need an engagement. | Bug candidate #4: same class as #3. |
| Assets / Letters | Same issues as the employee row: full asset register visible; Letters errors. | See bugs #1/#2. |

**Missing for this role vs the BRD:** nothing major beyond the husk-pages above — Group
Reporting Viewer is honestly the best-covered role. The BRD's **Group Company
Administrator** (defines group relationships, approves sharing) has no UI — groups are
seed-defined and location-sharing is initiated from the *owning* company's HR, with no
group-admin approval step (BRD 5.4, 6.3.2). ◇ Recorded as deliberate simplification.

---

## 7 · Platform admin (Anita Rao)

Sidebar adds: **Companies · Templates · Platform Tools** (and Audit reads across tenants).
Per your instruction, no gap-listing for the platform view — walkthrough + critique only.

| Page | What it does / how it works | Critique |
|---|---|---|
| Companies | Tenant list + **Add a company** wizard (name, jurisdictions) — provisioning stamps the starter pack so a new company can hire on day one. Per-company overview: structure counts, plan chips ("from template", ★ default), suspend/restore, **group-reporting opt-in** toggle. | ◇ Law 7 visible. Suspend genuinely locks everyone out except platform. |
| Templates | The platform starter-pack: per-domain template payloads that get **copied** (never linked) onto new companies. | ◇ Edit a template, provision a new company, see the change; existing companies untouched. |
| Audit | Cross-tenant log with `audit:read:all`. | ◇ Includes `acting_as` rows whenever Anita works inside a company without an explicit grant — the BRD's audited-impersonation idea in miniature. |
| Platform Tools | The demo cockpit: simulated clock (+1h/+1d/+4d — SLAs, accruals, digests, expiry warnings all obey it), scheduler tick with a result log, invariants check, entity counts, **email outbox**, reset & seed. | ◇ Time travel is the single best demo trick in the product. |
| Everything else | In a company context Anita has `*` — every HR screen works, every action audited as acting-as-platform. | ◇ Also the only persona who can use the Access-roles editor and the opt-in toggle today (see §4). |

---

## 8 · Cross-cutting: BRD Phase-1 modules vs the prototype

| BRD module (§3.1) | Status | One-line critique |
|---|---|---|
| A · Authentication | **Descoped by decision** | Switcher-as-auth; SAML/AD/O365/MFA/passwords deliberately skipped for the prototype. |
| A · RBAC | **Strong** | Grants-only authority + custom roles; missing: platform sub-roles, IT/finance tenant roles, formal impersonation (acting-as covers the audit half). |
| A · Audit | **Strong** | Immutable, same-batch, before/after, request-grouped; record-level history on profiles; no retention tiers. |
| B · Portfolio / Group / Companies | **Strong** | Context switching, portfolio cards, opt-in consolidated reporting (audited), shared locations; no commercial/subscription packaging, no archival/export-on-exit fees model (archive ZIP exists). |
| C · Org & master data | **Strong** | Jurisdictions catalog, n-level departments/groups, positions, locations + sharing; departments lack a designated-head field (org roles play that part). |
| D · Employees | **Strong** | Person≠user≠employee, dedup, effective-dated managers (primary/dotted/acting), lifecycle verbs; statutory fields (UAN/ESIC/PF) absent — flagged as Phase-II-ish despite BRD 6.9.7. |
| E · Policy mgmt + distribution | **Strong / partial** | Versioned, effective-dated, simulate-then-apply targeting; distribution lacks ack-types, due-date config, AND-logic + individual targeting. |
| F · Workflow engine | **Strong** | Sequential + parallel (all/any) + conditional + SLA + escalation + delegation + reassign, all audited. Business-hours SLAs not modeled (clock-hours only). |
| G · Talent acquisition | **Good** | Requisition → pipeline → scorecards → offer workflow → dedup'd conversion; no requisition approvals, reference checks, offer letters. |
| G · Lifecycle | **Good / partial** | Onboarding/exit checklists, probation workflow, future-dated transfers; **no performance module**, no probation-extend, no inter-company transfer. |
| G · Tasks/checklists | **Good** | Templates → auto-instantiated tasks with resolved assignees; no manual ad-hoc checklist launch UI (trigger 'manual' exists in data only). ⚠ |
| G · Letters | **Shallow (known)** | Two templates, live merge fields, print CSS; no PDF/approvals/versioning. |
| G · ESS | **Strong** | Landing page, profile self-edit, change requests, leave, policy inbox, feedback; gaps: own documents, own letters, custom fields. |
| G · Leave | **Strong** | Plans/balances/accrual via simulated clock, calendars, HR overrides with reasons; comp-off and encashment absent. |
| G · Attendance | **Good** | Web punch, shifts, overtime, correction workflow; no rosters/swaps/biometric/import. |
| G · Feedback & grievance | **Strong** | Anonymous-capable, masked threads, status flow, audit keeps the truth. |
| G · Assets | **Good** | Full lifecycle + acknowledgments + exit warning; no transfer-between-employees transaction, no condition assessment; ⚠ register visible to all roles. |
| G · Directory/org chart | **Good** | Cross-company search for group roles; no photos, saved searches, exports, privacy controls. |
| H · Documents | **Metadata-only by decision** | Expiry tracking + warnings + report; no files (recorded descope). |
| H · Import/export | **Good** | Dry-run/commit/rollback, archive ZIP; scope is employees+balances, CSV only. |
| H · Custom fields | **Good** | Platform+company scopes, validation, filters, exports; employees-entity only, no workflow/rule integration. |
| I · Reporting | **Good** | 10 canned + consolidated + CSV; no dashboards-with-drilldown, ad-hoc builder, scheduling, statutory registers. |
| I · Notifications | **Good** | In-app + email mirror with per-user preference and daily digest, demo outbox; no branding/templating UI, no Teams/WhatsApp. |

## 9 · Bug list to verify first (found while writing this)

1. **Assets page shows the whole register to every role** — scope it to "my assets" for
   employees/managers, full register for HR. (`/assets`, any employee persona)
2. **Letters page errors for anyone without `engagement:read`** — employees, group viewers.
   Hide it from their sidebar or build "my letters". (`/letters` as Priya/Farida)
3. **Attendance is an empty husk for engagement-less personas** (Farida, Anita outside a
   company) — needs an explanatory empty state.
4. **Feedback submit fails for engagement-less personas** — button shouldn't be offered.
5. **HR admins have no self-service** despite holding employment records — add
   `employee_self` grants to Sandhya/Rohan/Tanvi in the seed.
6. **Nobody holds company_super** — the Access-roles editor and opt-in toggle are
   platform-only in practice; seed an owner persona.
7. **Probation rejection is a dead end** — engagement stays on probation forever; BRD wants
   Extend / Initiate Separation outcomes.
8. **Org Chart still says "Preview"** although it renders real data — either improve it
   (dept view, export) or keep the pill and say why.
9. **Manual-trigger checklists** exist in data but have no "launch checklist" UI.
10. **Long-leave conditional step is invisible at apply time** — the employee learns about
    the HR step only after the manager approves.
