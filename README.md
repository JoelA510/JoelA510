<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Joel Abraham. Operations, logistics, compliance, and systems automation." width="840">
</picture>

I work in international shipping and trade compliance at Omron Robotics & Safety Technologies. I research export and import classifications, maintain JD Edwards item data and author controlled shipping documents. My personal software projects include AI Advocate and SquadLogic, both of which use Supabase PostgreSQL.

- LinkedIn: https://linkedin.com/in/joel-abraham-cv
- Portfolio: https://secureyour.tech
- Email: hire.joel.abraham@gmail.com

---

## Focus areas

| Area | What I work on |
|---|---|
| Export and import classification | Schedule B for U.S. exports, HTSUS for U.S. imports, ECCN/EAR99 research and license/NLR and SME determinations |
| Shipping systems | JD Edwards, RFgen and label-printing workflows |
| Operational tools | Change-logged Excel lookup and update tools, carton selection and shipping-document requirements |
| Project databases | Supabase PostgreSQL in AI Advocate and SquadLogic |
| Software development | AI-directed development with project-specific tests and review |

---

## How I build: AI-led, and structured

Agents write most of the code in these projects. My part is deciding what gets built, writing the rules it is built under, and refusing to trust a check until I have seen it fail. I am not claiming unaided coding. The claim is that the engineering is real: the plan, the constraints, the gates, and the review are mine to own.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/process-dark.svg">
  <img src="assets/process-light.svg" alt="How a change ships: define the work, agree a plan, build, run checks, review, then merge under repository rules. Failed checks return to the build step." width="840">
</picture>

What separates this from prompting until something looks right:

| Unstructured | What these repositories require | Where it is written |
|---|---|---|
| Prompt until it looks right | A written plan is agreed before a large change | [`prompts/plan-change.md`](https://github.com/JoelA510/agent-ready-template/blob/main/prompts/plan-change.md) |
| "Tests pass" | A new check is shown failing on a planted defect before it is trusted | [`AGENTS.md`](https://github.com/JoelA510/agent-ready-template/blob/main/AGENTS.md) |
| "It works" | Every claim is labeled statically reviewed, executed, or fully validated | [`AGENTS.md`](https://github.com/JoelA510/agent-ready-template/blob/main/AGENTS.md) |
| The author reviews its own work | A separate adversarial review before merge | [`prompts/review.md`](https://github.com/JoelA510/agent-ready-template/blob/main/prompts/review.md) |
| Rules live in a chat window | Rules live in the repository, one file read by every agent | [ADR 0007](https://github.com/JoelA510/agent-ready-template/blob/main/docs/adr/0007-agents-md-with-claude-import.md) |
| Guess when unsure | A compliance value is never inferred, and a blank is never treated as zero | [FormWaypoint `AGENTS.md`](https://github.com/JoelA510/FormWaypoint/blob/main/AGENTS.md) |

These rules are packaged in [agent-ready-template](https://github.com/JoelA510/agent-ready-template). FormWaypoint and SquadLogic take their workflow from it; AI Advocate and Helmets Clash predate it and carry their own written rules.

Most of these projects sit on a boundary where a confident wrong answer is expensive: physical operations against systems of record, public clients against protected data, automation speed against auditability. The rule that falls out, and the one FormWaypoint is built around, is that a system handling regulated data should refuse to guess.

The limits, stated plainly: no external security review has been conducted on any of these projects.

---

## Featured projects

Select a header to open its repository.

<a href="https://github.com/JoelA510/FormWaypoint">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-formwaypoint-dark.svg">
  <img src="assets/card-formwaypoint-light.svg" alt="FormWaypoint: export-document preparation" width="840">
</picture>
</a>

FormWaypoint prepares export documentation from invoice and packing-list information. It checks document totals and classification fields before producing unsigned carrier paperwork for a qualified person to review.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/formwaypoint-flow-dark.svg">
  <img src="assets/formwaypoint-flow-light.svg" alt="FormWaypoint workflow: read invoice and packing-list data, check totals and prepare unsigned carrier paperwork." width="840">
</picture>

<details>
<summary>Details: stack, scope, and verification</summary>

- Repo: https://github.com/JoelA510/FormWaypoint (MIT)
- Download (Windows): https://formwaypoint.secureyour.tech/
- Stack: TypeScript, React, Vite, Tailwind, `pdfjs-dist` / `pdf-lib`, IndexedDB, Vitest, Tauri 2 desktop shell
- Inputs and carriers: three CIPL formats in; Nippon Express USA and CEVA Logistics SLI forms out, with continuation sheets for long shipments. FedEx Ship Manager and UPS WorldShip are served by a generated keying sheet rather than an import file, because per-installation import maps fail silently or transpose values.
- Validation: checks Schedule B entries against the Census concordance and reconciles quantities, weights and values with the source totals.
- Dangerous goods by air: classifies lithium batteries from the operator's own answers (nothing starts pre-answered) and prepares a Shipper's Declaration for a qualified person to check and sign. That output is marked unverified: its figures come from course materials rather than the licensed IATA DGR, it has not been used for a real consignment, and downloads stay disabled until the operator acknowledges this.
- What it refuses to do is the design: it never assigns EAR99 because no ECCN appeared, never assigns NLR because EAR99 was chosen, never converts an HTSUS number into a Schedule B number, never adopts a classification from a historical filing, never infers country of origin or hazmat/routed-export status, never treats a blank as zero, and never applies a signature. An export declaration is signed under penalty; a form that looks complete and is wrong is the worst thing this tool could produce.
- Verification: the repository includes automated tests for parsing, reconciliation and carrier output.

</details>

<a href="https://github.com/JoelA510/AIAdvocate">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-ai-advocate-dark.svg">
  <img src="assets/card-ai-advocate-light.svg" alt="AI Advocate: privacy-first legislative tracking app" width="840">
</picture>
</a>

Production Expo/Supabase application for survivor-focused California legislation, built for the nonprofit Love Never Fails. Plain-language bill summaries in English and Spanish, representative lookup, vote history, and outreach tooling.

<details>
<summary>Details: stack, scope, and verification</summary>

- Live: https://www.ai-advocate.org/
- Repo: https://github.com/JoelA510/AIAdvocate
- Stack: Expo Router, React Native, Supabase, PostgreSQL, Edge Functions, pg_cron, pgvector, i18next, OpenAI summaries and embeddings
- Data sources: as of November 2026, bill text, status, and history come from the California Legislature's public data archive, read by ranged requests into a 1+ GB zip from inside Edge Function limits. LegiScan is the fallback and OpenStates supplies legislators and votes.
- Database: Supabase PostgreSQL. The project repository documents its access controls.
- Privacy: no name, email, or account is collected. What is stored (saved bills, reactions, vote-alert subscriptions, and a push-notification token for users who allow notifications) is tied to an anonymous session. An address or ZIP typed into representative lookup goes to a geocoding provider and is not tied to the session.
- Engineering value: scheduled ingestion with daily health alerting, vote syncing, bilingual summarization, semantic search, verification SQL, and a documented release process

</details>

<a href="https://github.com/JoelA510/SquadLogic">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-squadlogic-dark.svg">
  <img src="assets/card-squadlogic-light.svg" alt="SquadLogic: youth sports scheduling platform" width="840">
</picture>
</a>

Turns a youth recreational league's registration export into balanced teams and conflict-aware practice and game schedules, with field management, scores and standings, and printable reports. It is an administrator's tool by design: coaches and families do not sign in, and it stores no birthdates or guardian contacts.

<details>
<summary>Details: stack, scope, and verification</summary>

- Live: https://squadlogic.secureyour.tech/
- Repo: https://github.com/JoelA510/SquadLogic
- Stack: React, Vite and Supabase PostgreSQL.
- Operational value: replaces spreadsheet-heavy scheduling with structured import, generation, review, and publishing. A published game is pinned, so regenerating the schedule never moves it, and a game that cannot be placed is surfaced as time-TBD with a reason rather than dropped.
- The repository documents scheduling behavior and its regression checks.

</details>

<a href="https://github.com/JoelA510/agent-ready-template">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-agent-ready-template-dark.svg">
  <img src="assets/card-agent-ready-template-light.svg" alt="agent-ready-template: the process the other projects are built under" width="840">
</picture>
</a>

A project template for AI-driven development: agents write most of the code, and the template supplies the process, checks, and structure that keep that work honest. One half is process (prompts, workflow skills, ADRs, a definition of done, and a standards catalog that scores a repository), delivered into other repositories by a script that updates only the files the target has not edited. The other half is an interface starter: design tokens and accessible React primitives in one Storybook.

<details>
<summary>Details: stack, scope, and verification</summary>

- Repo: https://github.com/JoelA510/agent-ready-template (MIT)
- Storybook: https://joela510.github.io/agent-ready-template/
- Stack: TypeScript, React, Radix UI, Tailwind CSS, Style Dictionary, Storybook, Vitest, Playwright, axe-core
- What is in it: 11 workflow skills (plan, root-cause, adversarial review, pre-PR, verify, and others), 58 standards across 10 stack packs, 25 ADRs, and 49 UI components
- The rule that matters: a check is not trusted until it has been shown failing on a planted defect. Agents must also label every claim as statically reviewed, executed, or fully validated.
- Verification: 1,398 tests pass in a clean checkout (November 2026)
- Status: v1.1.0 (November 2026), which added a decision ledger whose evidence is re-checked on pull requests. FormWaypoint and SquadLogic take their workflow skills from it. Its trial runs, including the ones where its own scorecard was wrong, are logged in the repository.

</details>

<a href="https://github.com/JoelA510/helmets-clash-web">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-helmets-clash-dark.svg">
  <img src="assets/card-helmets-clash-light.svg" alt="Helmets Clash: browser strategy game prototype" width="840">
</picture>
</a>

Turn-based fantasy hex-strategy game that runs entirely in the browser: 2-4 seats (human or AI), four asymmetric factions, procedural maps with deterministic seeds, autosave, and replay support.

<details>
<summary>Details: stack, scope, and verification</summary>

- Live: https://helmets-clash.secureyour.tech/
- Repo: https://github.com/JoelA510/helmets-clash-web
- Status: prototype
- Stack: React, TypeScript, Vite, Tailwind CSS, Vitest, Playwright, axe-core
- Engineering value: typed game core decoupled from the view layer; agents work from task packets against a living spec, ADRs, and a development log

</details>

---

## Operations track record

| Work | Detail |
|---|---|
| Classification | Determine Schedule B for U.S. exports and HTSUS for U.S. imports. Research ECCN/EAR99 and provide Section 232 semiconductor and Section 122 Chapter 99 determinations to customs brokers. |
| ERP item data | Completed mass uploads that added 21,443 descriptions, standardized 5,529 tariff-code formats and applied 217 documented corrections across approximately 66,000 classifiable items. |
| Individual review | Separately researched and reclassified 1,090 parts. Measured weights were recorded for 737 of those parts. |
| Documents and shipping | Authored controlled commercial-invoice and shipping-authorization forms. File EEI to AES through FedEx and process international shipments. |
| Systems and continuity | Authored JD Edwards document requirements, reviewed output before release and supported manual labeling during a print-service outage. |
| Legacy automation | An AS/400 month-end billing process went from two workers spending 16 person-hours to a single five-hour review. |

---

## Technical toolkit

| Category | Tools and practices |
|---|---|
| Project databases | Supabase PostgreSQL in AI Advocate and SquadLogic |
| Operational data | JD Edwards item-data remediation, change-logged Excel tools, weights and carton selection |
| Shipping | RFgen, parcel and freight workflows, Schedule B for exports, HTSUS for imports and EEI filing |
| Documentation | Controlled shipping forms, a draft outbound-shipping work instruction and a Schedule B decision-register operating-model specification |

---

## Current target roles

I am most aligned with roles that combine operations knowledge, systems thinking, reporting, and automation:

- Operations Analyst
- Logistics / Trade Compliance Analyst
- Business Systems Analyst
- Technical Operations Specialist
- ERP/WMS Analyst
- Inventory Control Analyst
- Quality / Hardware Lifecycle / RMA Coordinator
- IT Support / Junior Systems Administrator
- GRC Analyst or SOC Tier 1, when the role values an operations/compliance background

---

## Selected certifications

- Dangerous Goods: Lithium Cells & Batteries (Labelmaster Services; DOT 49 CFR, IATA/ICAO and IMDG).

---

## Security

Report security or privacy concerns about this profile through its
[security policy](https://github.com/JoelA510/JoelA510/blob/main/SECURITY.md).
Featured applications have their own reporting policies in their repositories.
