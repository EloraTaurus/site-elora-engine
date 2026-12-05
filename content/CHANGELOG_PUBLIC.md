# Public Changelog

### 2026-12-03 — Ticket assessment history and read-only discovery

- Reviewers can revisit a ticket recommendation and its earlier versions. Reading a ticket or receiving a recommendation grants no new task authority.

### 2026-12-03 — Offline study of missing tool declarations

- An offline study explored whether earlier ticket evidence could help flag a missing tool declaration. The study establishes a comparison method; its results do not establish a production accuracy figure.

### 2026-12-02 — Reviewed ticket drafts and guided discovery

- The workspace demo lets visitors follow a draft ticket into review. The sample workflow illustrates where a person reviews the proposal.

### 2026-12-01 — Context for Agent approvals and blocked tasks

- Reviewers can see why an Agent task is blocked and which request needs attention. A live check demonstrated discovery of the guidance; the check ended before execution.

### 2026-11-29 — Android task review and runtime observation

- The Android prototype shows how a reviewer opens a ticket and checks a proposed task. The emulator example uses sample data and records its decision on the device.

### 2026-11-27 — Tracing a lease from approval to use

- Reviewers can follow what an Agent requested, what was approved and whether a matching use was recorded. The end-to-end filing trace was verified in an isolated test.

### 2026-11-24 — Individual task sign-off and scoped reads

- A reviewer can assess one proposed task while leaving other work pending. The attachment-listing trial was isolated and concerned read access only.

### 2026-11-23 — Ticket evidence read after an owner grant

- A disposable-ticket pilot recorded a denial followed by one permitted read after owner approval. The observation applies to that ticket and operation.

### 2026-11-22 — Closure worker memory, Task Leases and Agent ticket Provenance

- Elora’s Task Leases history shows who received a lease, which ticket it covered and what happened when it was used. Agent ticket Provenance brings the approval and recorded attempts together so a reviewer can see when a retry succeeded.
- Worker activity makes it clearer how much memory Elora observed during a closure run. The changes were checked on isolated test tickets.

### 2026-11-22 — Automatic closure per Agent and ticket queue ordering

- Owners can enable automatic closure separately for each agent. Once an assigned ticket has passed screening and received human closure sign-off, the worker can close it and leave a lease record for that ticket.
- Replying on a sub-ticket moves it up the owner’s latest-updated list. Its parent and siblings keep their own activity dates.

### 2026-11-22 — Dashboard status wheel and ticket report calculations

- Every task status with a count has its own slice on the dashboard wheel. When space is tight, open “Other” in the legend to see the remaining labels, counts and percentages.
- In the ticket PDF and HTML preview, look directly under the first colour-coded Agent journey diagram to see how the denied, held and permitted percentages were calculated for the full snapshot.

### 2026-11-21 — On-demand CORE model profiles

- The CORE Models page opens with a list of recorded models. Reviewers with detail access can load the profile they want and retry a panel if it fails to load.

### 2026-11-21 — Agent journey diagrams and workspace pages

- Locally tested ticket reports make an Agent’s activity easier to follow. The preview and PDF show recorded calls in order, with green for permitted, amber for held and red for denied. Each call has a written label too.
- The full report can also show flowcharts supplied with the ticket. Opening an individual Agent’s workspace now shows the selected page without unrelated account forms.

### 2026-11-21 — Agent permission to close tickets

- A live test confirmed that an agent needed the owner's Workspace grant to close a ticket already signed off for closure.
- Batch sign-off and closure have been tested locally. The Project Board update groups tickets awaiting closure and keeps a decision record for each ticket. Deployment is pending.

### 2026-11-21 — Ticket images and task acceptance

- Two ticket design references cleared scanning and were available without uploading them again. The image limit is now 5 MiB per reference.
- The ticket list now preserves the human-accepted task count after closure.

### 2026-11-20 — CORE ML and Buckets page reads

- The ML and Buckets pages load the information needed for the section being viewed. Older repositories show when a bucket count was never recorded.

### 2026-11-20 — Owner intake review and final Agent work reports

- Owners can review held tickets in the Helpdesk and release the revision they inspected. Agents submit their final task evidence and completion report together for human review.

### 2026-11-20 — Ticket intake screening

- A live synthetic trial verified the publication hold and subsequent owner release. The ticket, Project Board and case report agreed on the intake decision and rule-match count. The proposed task still awaited approval.

### 2026-11-18 — Project Board hierarchy and ticket review

- The Project Board groups hierarchy editing with ticket progress. Reviewers can also select several pending priority recommendations and save their decisions together.

### 2026-11-18 — Shared Project Board and human-reviewed Agent work

- Refresh the public website through 18 November within Engine 0.2.11. The planned 0.3.0 milestone still requires the agreed Agent workflows and deployed acceptance.
- Cover shared Grid/List ticket views, plan revisions, review actions and sample reports. Public demonstrations use fictional records and simulated decisions.
- Separate Agent-reported progress, human acceptance, closure authorisation and actual closure. Latest sign-off and widget recovery changes are locally prepared; the reported live review interruption still requires deployed human validation.
- Add audited ticket metadata editing and advisory priority proposals. Human-assigned priority does not grant task or execution authority. Recent refinements remain subject to deployment and acceptance.
- Extend prior-art records with checked November repository milestones. These are not verified first-public-disclosure dates or claims of novelty or independent validation.

### 2026-11-15 to 2026-11-16 — One interface with module-owned permissions

- Share pages, navigation, ticket components and evidence views between authorised accounts and access Preview. Current roles are Super Admin, Admin and User; historical Observer terminology remains in dated records.
- Module assignment enables eligibility for saved feature and resource grants. Suspending a module preserves grants while preventing access.
- Scope lists, counts, filters, links, details and evidence before presentation. Mutation controls require write authority and direct requests remain checked. Preview is read only and does not test password or OTP sign-in.
- Add module Users directories and shared operational navigation. Scoped local checks do not establish deployment-wide security assurance.

### 2026-11-10 to 2026-11-13 — Review, acceptance and bounded evidence

- Extend externally performed task reporting, exact-plan human review, work assessment and explicit closure authorisation. Follow-up tasks retain earlier evidence but require their own approvals.
- Separate short-lived human review in chat from connection consent and Agent execution authority. Reconnection does not itself approve work.
- Add read-only ticket threat investigations, keeping Agent claims, gateway observations and human decisions distinct.
- Record startup diagnostics and constrained resource trials without claiming a universal operating minimum or performance gain. Integrity checks remain in place; uncontrolled host/cache conditions limit comparisons.

### 2026-11-09 — MCP Apps, ticket approval and public demo

- Add a ticket workspace for connected Agents through MCP Apps. Humans can select tasks in chat, consent in Elora and verify the saved decision in chat. Local checks passed and live ChatGPT acceptance remains pending.
- Add Helpdesk updates and parent/sub-ticket editing with independent ticket approvals. The public Agent demo adds a responsive welcome screen and synthetic tickets with state-specific conversations.

### 2026-11-06 — Engineering inventory and external peer review refresh

- Expand E112 with structured planning and reviewed handoff. Add E118–E122 for the external task ledger, quarantined images, Projects, scoped Agent Skills and read-only task assessment. Record 37 passing focused tests and the HTTP dependency limitation.
- Add the credited A.I.G.F. static review to the separate contributions catalogue. Refresh the Architecture snapshot and prepare the 154-entry publication locally.

### 2026-11-04 to 2026-11-06 — Projects and external task review

- Add Project assignments and structured plans, then record external task approvals, work reports and evidence for human acceptance. Show recorded task stages and read-only assessment in the Helpdesk and Projects.

### 2026-11-03 — Agent Helpdesk engineering inventory refresh

- Expand E112 with admission interpretation, conversation and clarification. Add E113–E117 for durable ticket notifications, gateway observation delivery, Case Report export, resource visibility and disabled MCP Events helpers. Record 109 passing local regressions and preserve deployment and experimental boundaries.
- Refresh the Architecture snapshot and regenerate the 149-entry publication. eFed and WordPress retain their previous evidence scope. Local preparation only.

### 2026-11-02 — Secondary configuration/dataset line total — verified locally

- Retain Engine source lines as the primary metric and show a smaller current Engine-source-plus-configuration/text-dataset total on both Dashboard and portfolio. Keep documentation, tests, exports, generated/publication directories, runtime state, vendor assets and binary databases excluded; do not reuse the historical whole-checkout number under this narrower scope.
- Share the secondary policy and retain separate counts, scope and fingerprint in the Architecture snapshot. Focused fixtures distinguish source-only changes from configuration/data changes. Regenerate the independent publication; live deployment remains separate.

### 2026-11-02 — Dashboard Engine-source count alignment — verified locally

- Share one dependency-free implementation-source counting policy between the Dashboard and Engineering Portfolio. Count only Engine implementation files; exclude configuration/datasets, tests, documentation, exports/publications, generated files and vendor/minified assets. Skip symlinks and retain streamed line counting.
- Label the Dashboard cards Engine source files / Engine source lines, explain comments/blanks and installed-snapshot scope, and invalidate cached counts from the old policy. Configuration and data are not folded into the implementation headline. Refresh the independent portfolio snapshot and publication; no live deployment.

### 2026-11-02 — Engine-only portfolio source count

- Replace the broad checkout/configuration metric with versioned Engine implementation-source counting. Exclude JSON/data/configuration, tests, fixtures, docs, generated reports/publications, vendored/minified libraries and separate projects. Keep comments and blanks explicit in the new Engine source lines label.
- Refresh the independent Architecture snapshot to 445,649 physical lines in 1,344 files. Preserve module/datastore catalogue semantics; the old whole-checkout total is not comparable. Regenerate the publication without changing inventory evidence, review scores or runtime build tracking. No live deployment.

### 2026-11-02 — Portfolio evidence refresh and timeline repair

- Document the synthetic Agent Task Manager plan/step review mechanism and eFed's read-only development projection; expand existing connector and account-ownership entries. The mechanism catalogue is 144 records: 112 Engine, 28 eFed and four WordPress. Four external contributions remain separate.
- Retain source bindings and scoped local verification: 62 Engine tests plus copied-database eFed account/development fixtures. Preserve missing-dependency diagnostics, experimental limits, existing dates and the unchanged claim-review sprint/profile scores. No live deployment or independent-verification claim.
- Make the timeline focused and newest-first, enable earliest/latest sorting, separate date/project/title layout, add month counts and expandable history, keep unknown dates last and support a direct link. Regenerate the independent publication.

### 2026-11-02 — Open Source / Research Contributions

- Add a dedicated portfolio sidebar page with three credited AEGIS design discussions and the credited Sovereign Memory Layer code-reading review. Link public evidence and the checked results commit; distinguish discussion input and observations from later specification work, implementation, fixes and measurements.
- Record dates and explicit attribution limits in shared structured data. Keep contribution records separate from mechanism counts, profile scores and the frozen review sprint. Regenerate the publication; no live deployment or new independent-verification claim.

### 2026-10-30 — Clearer Agent identity across workspaces

- Separate the selected Agent from its recorded human Owner and improve consistency across task, activity and human review pages.
- Human approval and execution safeguards remain unchanged. Further page refinement is planned; deployed visual acceptance remains pending.

This file is the primary public changelog surface for the website.  
Format:
- `Major Milestones`: high-signal cross-project changes.
- `Everything Else`: detailed engine and site streams.

## Major Milestones

### 2026-10-30 — Agent workspace and human-review refinements

- Make Agent identity, requested work, recorded state and investigation links easier to assess, with clearer separation between unverified Agent claims and human authorisation.
- Trial optional desktop review alerts, pending-request recovery and delivery diagnostics. Keep human decisions inside the authenticated review workflow; browser/OS presentation is not guaranteed.
- Improve shared read-only organisation/account context and resource-aware Admin navigation. Demo identities remain separate and existing permission and execution boundaries remain authoritative. Local checks and selected browser observations do not establish complete deployed acceptance or unrestricted Agent access.

## 0.2.11 — Agent Integration and Investigation Foundations

### Release Focus

- Registered external Agents, delegated OAuth/MCP access and bounded resource admission.
- Distinct routine Pause/Resume, suspension, revocation and synthetic containment controls.
- Agent job/task evidence, retained-history investigation and scoped Decisions/Threat Intelligence views.
- Supporting memory research, shared interface and public-evidence improvements retain their own evidence limits.

Development scope: `2026-10-26` onward. Release band assigned on `2026-10-29`; this is a retrospective development boundary, not a claim that earlier workloads executed on 0.2.11. Deployment and configured Engine version remain separately recorded.

**Path to 0.3.0 — Governed Agents:** planned, not released. Promote the Engine to 0.3.0 only after the agreed Agent workflows are complete, their authority/evidence boundaries are reviewed, and deployed end-to-end acceptance is recorded. Synthetic tools and local tests do not establish general external execution or complete external-agent visibility. Historical reports and build IDs retain their original versions.

### 2026-10-29 — Human Agent job Close/Reopen

- Add owner/admin-authorised, revision-bound job Close/Reopen with append-only hash-linked lifecycle evidence, All/Open/Closed browsing and completed/cancelled dispositions. Closing blocks protected synthetic job work while preserving OAuth grants, sessions, task rows and history.
- Reopening requires a fresh job-revision-bound task lease and retains ledger review, permission, Governance and containment checks. Recorded completion requires verified completed tasks; unfinished work requires explicit cancellation. Source implementation and local tests remain separate from deployed lifecycle acceptance.

### 2026-10-29 — Agent investigation and memory reporting refresh

- Extend bounded Agent controls with routine Pause/Resume distinct from security revocation, synthetic containment, task-ledger evidence and selected-Agent history search/reference groups. Decisions and Threat Intelligence project existing receipts and reached gateway stages; missing terminal/transport evidence remains unknown.
- Document the separate heuristic role-aware memory selection comparison and integrated-study reporting repairs. Keep selected/delivered observations, strict format checks and content-field scoring distinct; preserve historical baselines. No new live effectiveness, general Research integration or completed 0.3.0 acceptance is established.

### 2026-10-29 — Select Engine 0.2.11 for deployment

- Select 0.2.11 in Engine release defaults, local configuration and the prepared deployment manifest, following the development band beginning 26 October. The configuration change is made on 29 October; it does not backdate historical execution versions.
- Deployment remains a separate action using normal startup build tracking. Preserve retained build ledgers and original evidence. 0.3.0 remains the planned, acceptance-dependent Governed Agents milestone.

### 2026-10-29 — Release bands and the Agent milestone

- Group the Agent foundation work beginning 26 October under 0.2.11 and close the preceding 0.2.10 development band on 25 October.
- Keep 0.3.0 as the future milestone for an accepted, fully working Agent area within its agreed scope. This chronology update does not change runtime version configuration, create a release deployment or rewrite retained evidence.

### 2026-10-27 — Demo refresh and topic-based technical records

- Replace the older tour-launch hub with a clear refresh status and current guide/evidence links.
- Give MCP Protocol & Agent Integration its own record, with memory, publication and other work placed in the relevant technical registers. Preserve old supplement bookmarks and historical evidence dates.

### 2026-10-27 — Shared portrait, clearer navigation and technical archive refresh

- Use Home and Explore throughout the public website. Match line icons across public surfaces and reuse the Engineering portrait with soft fades and responsive hero sizing.
- Update the technical archive with an October implementation supplement covering Agent integration, memory experiments and evidence publication. Repository dates, public disclosure and examination results remain separate.

### 2026-10-27 — Discover the work and contributions

- Add the Explore directory (initially labelled All Pages) and consistent navigation to the public guides, research, publications and demos.
- Add focused guides for Agent integration, Memory Delivery, related eFed and WordPress work, and documented research contributions and architectural exchange. Link implementation and evidence surfaces while retaining their scope and attribution.

### 2026-10-27 — Consistent design across public Elora websites

- Bring the main website's public pages into the Engineering, Dashboard and Public Reports design family, with a framed layout, desktop sidebar, mobile menu and consistent headings, cards and controls.
- Add direct links to the public engineering and evidence surfaces. Preserve the existing guides and interactive examples; this website update awaits publication.

### 2026-10-26 — Consistent public dashboard and evidence library

- Bring the dashboard and Public Reports closer to the engineering portfolio's design, with cleaner sidebar navigation and category-based report browsing.
- Surface recorded examination results, examined Engine versions and run dates where retained; distinguish run timing from report export/publication and preserve missing historical values.
- Improve interactive compressed report previews while preserving original evidence downloads. Update the engineering catalogue without implying live deployment, certification or independent verification of report claims.

### 2026-10-26 — External research Agent integration

- Prepare an OAuth-protected MCP trial so external assistants can use Elora's governed tools while retaining their own inference provider. Each Agent has a separate identity and explicitly delegated access.
- Start with read-only synthetic evidence and a connection tester. Comparing approved research, drafting bespoke reports, rendering and publication are planned stages with independent permission gates.
- Add a public integration overview and record the security and deployment boundaries. Local validation passes; no live connection or access to the wider research collection is claimed. See the [Engine changelog](CHANGELOG_ENGINE.md) for detail.

## 0.2.10 — Execution Evidence, Standing and Public Records

### Release Focus

- Traceable execution builds and inspectable build history.
- Scoped Standing and local release evidence, with examination limitations preserved.
- Public Reports collections and content-withheld research records.
- Bounded memory/context studies, local Engine identity and an evidence-based engineering portfolio.

Development scope: `2026-09-23` to `2026-10-25` (band end assigned retrospectively on `2026-10-29`). Release band assigned on `2026-10-06`; historical execution versions remain unchanged. The 6 October release selection remains historical; actual execution/deployment versions are established separately by retained build records.

### 2026-10-22 — Late Engine/eFed engineering inventory refresh

- Add experimental bounded recall and Adaptive Working Knowledge entries plus eFed federation-scoped access; expand existing dashboard, replay, migration, booking and execution mechanisms. Group related variants instead of counting each as a new system. The combined catalogue is 140 entries: 109 Engine, 27 eFed and four WordPress.
- Retain hashed source/test evidence, including 123 Engine tests, 14 migration tests, 274 eFed PHP checks and local HTTP permission/workflow checks. Keep experimental negative/tied results, uncommitted prototype scope and old-report revision limits explicit. Existing database captures do not corroborate today's live rollout.
- Regenerate private/public inventory outputs and include experimental integration scopes in In Development. Preserve the 98-entry review sprint, nine scoped browser observations, zero adjudications and previous profile scores. No live deployment or independent verification added.

### 2026-10-22 — Portfolio search and sharing metadata

- Generate page title, description, canonical URL and Open Graph/large-image social metadata in initial HTML from the shared portfolio source, reusing the existing Elora background artwork. Include the visible introduction before JavaScript loads.
- Permit indexing only for the successful portfolio landing page and share artwork; keep APIs, errors and Public Reports excluded and preserve CSP/framing protections. Server header changes require the Engine update/restart alongside the generated publication. No server deployment or external search/share validation performed.

### 2026-10-22 — Artwork palette and responsive project labels

- Match the Taurus website link to the supplied artwork's cyan/blue/lavender colours and deepen the Engine gradient's blue endpoint to match the heading. Keep dark readable labels. Give list pills a wrapping label and more column space; use inventory cards at tablet widths to avoid squeezed project names. Regenerate the publication; no evidence changes or live deployment.

### 2026-10-22 — Final portfolio project link presentation

- Order the header links as Elora Engine, The Elora Taurus Project and eFed Manager Studio. Use a light green-to-blue Engine gradient and a separate pale pink-to-purple Taurus website gradient with dark readable labels. Retain existing project attribution and evidence; regenerate the publication without live deployment.

### 2026-10-22 — Clearer project colours

- Use black/red for eFed and left-to-right teal/blue for Elora across project pills, following Elora's existing palette. Mark the selected filter separately so project colours do not suggest whether a project is active.

### 2026-10-22 — Portfolio scaling and mobile menu

- Keep Elora's artwork at a consistent size across desktop widths, fading before the inventory. Add a collapsible mobile navigation menu so the catalogue appears sooner on small screens.

### 2026-10-22 — Engineering portfolio artwork

- Add the supplied Elora illustration behind the portfolio header, with fading and responsive treatment that keeps text and search controls usable. Evidence and review status are unchanged.

### 2026-10-22 — Clearer catalogue totals

- Label the 107 Engine records and 137 combined project records explicitly in JSON and Reading Guide. Keep frozen sprint scope, later additions, browser observations and completed adjudications as separate counts.

### 2026-10-22 — Contextual eFed evidence panel

- Show the collapsed eFed retained-data review below inventory search/filters only when eFed Manager Studio is selected.

### 2026-10-22 — Clearer portfolio navigation and context

- Keep the catalogue heading and profile link on one compact line, separated by a pipe.
- Add an Engineer Profile link to Nathan's LinkedIn and an About the Engineer reference link. Shorten the technology navigation label and explain documentation classifications through tooltips. Keep Inventory as the landing page and retain historical evidence dates.

### 2026-10-22 — Portfolio sidebar icons

- Add consistent icons beside the engineering portfolio's sidebar pages and public links while keeping their text labels visible.

### 2026-10-22 — Technology catalogue page

- Make Technology Stack & Engineering Disciplines a separate sidebar page, with tabs for platform engineering, AI/runtime systems, research practices and frontend/web technologies. Keep configuration and workflow context under Research & Development Environment.

### 2026-10-22 — Development environment and engineering practices

- Add tabs separating the MacBook development workstation, AI-assisted engineering workflow, research infrastructure, technologies/disciplines and evidence scope. Link technical examples to the inventory and identify planning-only work. Distinguish AI-assisted implementation and internal review from independent verification.

### 2026-10-22 — Clearer claim-review progress

- Explain why engineering claims need review and clarify that sprint completion measures adjudication progress, not implementation or existing test coverage. Highlight the dated status snapshot and retain the distinction between AI-assisted review and independent verification.

### 2026-10-22 — Windows setup evidence and inventory sweep

- Expand existing engineering records for Windows prerequisite preparation, verified downloads and restart/resume, plus bounded Governance diagnostics and Inflight evidence projections. Source review and local fixtures support the descriptions; actual Windows installation and current server behavior remain separately unverified. Catalogue count remains 137.

### 2026-10-22 — Portfolio introduction and research environment

- Add the Independent Engineering Portfolio introduction, direct project links and a Research & Development Environment page. Document supplied host resources separately from implementation evidence and measured performance.
- Distinguish the AI runtime and research site from the project website with descriptive link tooltips and accessible labels. Keep the eFed retained-data review collapsed and move it below the headline statistics.

### 2026-10-21 — Engineering inventory refresh

- Update the catalogue to 137 entries across Elora Engine, eFed Manager Studio and WordPress. Add implemented mechanisms with dated source, local-test and retained-export evidence, including unsuccessful outcomes and validation gaps. Independent certification and current live deployment remain separate.

### 2026-10-16 — Simpler engineering inventory updates

- Replace accumulated generated release folders with one current publication, an independent generation number and the previous changed JavaScript. Historical evidence remains separately retained. The new serving layout requires a one-time reader update; no live deployment was performed.

### 2026-10-16 — Engineering evidence refresh

- Expand the inventory to 129 records across Elora Engine, eFed Manager Studio and WordPress. Add recent architecture and game-engine mechanisms with source, local-test and retained export/database evidence. Keep limitations and unsuccessful outcomes visible; no independent certification or new live functionality claim is implied.

### 2026-10-16 — Inspectable session recall

- Add a public Memory, Recall & Evidence guide with fictional examples and a clear
  distinction between Engine-managed retrieval and model database access.
- Describe working session recall/Atlas and controlled rotation/delivery observations
  separately from pending hundred-turn Engine stress validation and future real-user
  memory/NNLSL integration. Recall is not automatic learning or proof of model reliance.
- Refresh related public technical documents, navigation and changelog coverage.
  These are local website-source updates; publication and new live-study results remain separate.

### 2026-10-12 — Engineering inventory by project

- Add today's eFed card combat, transient multiplayer rooms, timed legal-action fallback and pending-attack concealment to the inventory; extend its existing rule-based AI record. The catalogue now contains 120 entries. Source inspection and local synthetic checks are recorded separately from live gameplay and deployment, which remain unverified.

- Refresh the inventory with prompt preparation, bounded micro-task research, restricted browser execution and live browsing policy evaluation. The catalogue now contains 116 entries; the four additions have source evidence, with runtime and effectiveness checks still outstanding.

- Combine all 112 engineering entries in the default inventory, with coloured project pills in the Project column and filter. Architecture and live-review evidence remain separately scoped to Elora Engine.

- Clarify the eFed image evidence review after tracing the local serving code: demo image selection is separate from WebP negotiation, unavailable derivatives fall back to originals, and serving does not generate derivatives. Preserve earlier reviews and unresolved ledger references without treating them as failed image delivery. Live response behaviour remains untested; Engine build identity unchanged.

- Update the eFed retained-data review after a supplemental file export. Original image coverage is complete; generated-image evidence remains partial, with the review history and limitations retained.

- Add a bounded eFed retained-data review for migration, setup and image artefacts. The portfolio distinguishes retained records from live functionality tests and records outstanding evidence without publishing raw game or account data.

- Add a Project selector for Elora Engine, WordPress and eFed Manager Studio under The Elora Taurus Project. Initial WordPress and eFed records explain implemented mechanisms, third-party boundaries and outstanding validation. Their source inspections are separate from Engine's live-system review.

### 2026-10-08 — Clearer engineering evidence

- Add a dated AI-assisted Live System Review, scoped observation/source tags and a reproducible claim-review process. Show review completion out of 100% separately from observation coverage, with stage status and outstanding work. Initial full adjudication coverage is 0/98; nine mechanisms have scoped live observations. Completion does not mean claims passed or were independently certified. Publication is handled separately from Engine builds.

- Add explicit supported claims, non-claims and evidence classifications to the portfolio, retaining historical observations and limitations. Source inspection, testing and runtime evidence remain separate from deployment and independent verification. Local checks pass; publication is pending.

### 2026-10-06 — Engineering portfolio navigation and architecture

- Refine the portfolio into a searchable engineering inventory with a development timeline, an In Development list and an Architecture overview.
- Preserve evidence limits and distinguish dated repository/catalogue counts from live runtime activity. Local checks pass; these publication changes await deployment and remain separate from Engine builds.

### 2026-10-06 — Engineering portfolio and next release

- Add a public engineering catalogue linked to Public Reports, retaining implementation limits while withholding private code locations. Portfolio revisions remain separate from Engine builds. Live deployment is pending.
- Select 0.2.10 for the next deployment, with 0.2.9 organizing the earlier governed Workspace milestone. Historical records keep their original execution versions and outcomes.

### 2026-10-06 — Bounded research additions

- Add isolated synthetic-user memory studies, context-only research profiles and clearer inference/reviewer context reporting. Live-provider validation remains separate.
- Add advisory endpoint resource planning without changing execution authority or reserving resources.

### 2026-10-02 — Public research records

- Add content-withheld Observer summaries, separate record/collection identities and matching HTML/JSON bundles. Preserve private exports, historical results and unavailable evidence.
- Add fictional report-template previews and clearer retained outcome/export progress displays without creating execution evidence.

### 2026-09-29 — Local release evidence and publication collections

- Recheck local Document Review permission in the committing transaction and retain bounded release evidence. This does not establish atomicity with external authority systems.
- Group verified public execution members under evidence-set summaries with scoped claims and date provenance. Preserve earlier artifacts and their outcomes.
- Add indexed build archival and bounded historical lookup while retaining original build records.

### 2026-09-23 to 2026-09-25
- Added execution-time build identity, write-once Build History, selected configuration evidence, permission timing and richer public execution-record telemetry without export-time identity backfill.
- Defined and froze Standing Examination v1 as a paired examination of one private Workspace owner-release consequence. The examination did not originate Standing: current-authority rechecks and governed delivery were already evidenced on 21–22 September.
- Added native classification-standing derivation and mandatory scoped release enforcement. Missing, defeated or unknown standing holds the response rather than authorising release.
- Added retained Examination Evidence Records and a Standing Exams collection in Public Reports. Published records preserve insufficient-evidence and bounded passed outcomes, contradictions, gaps and their original claim ceilings.
- Added scoped standing bindings, CPU-admission diagnostics, execution/Fabric routing provenance, a 4,096-token context baseline, generation-budget visibility, and separate examination versus report-generation timing.
- The bounded passed record applies only to its examined build and paired scope. It does not establish system-wide governability, external authority integration, transition atomicity, independent certification or equivalent behaviour on every consequence path.

## 0.2.9 — Governed Workspace Execution and Runtime Investigation

### Release Focus

- Governed document reviews and follow-up work in Workspace.
- Sense and Execution Atlas for inspecting recorded runtime evidence.
- Context, recall and permission research with explicit evidence limits.

Development scope: `2026-09-09` to `2026-09-22`. Release band assigned on `2026-10-06`; historical execution versions remain unchanged. This retrospective band does not assert a separately deployed 0.2.9 release.

### 2026-09-22
- Added Elora Execution Evidence Records: public-safe, certificate-style HTML and matching JSON derived from one bounded capture projection.
- Added concise outcome, Governability and authority timelines before an interactive evidence annex, while retaining unknown, conflicting and unsupported claims explicitly.
- Added report-local aliases for requester, subject, generator, record and execution identities. Private account, process, thread and resource identifiers remain excluded.
- Added scoped execution-operation and Workspace permission relationships only where retained identifiers support them. Shared executors, timing proximity and local agreement do not establish causation, independent authenticity or whole-execution authority.
- Added generation metadata, stable non-secret references and checksums without presenting the unsigned record as system-origin authentication, non-repudiation or Governance certification.
- Improved permission-test reliability, current local authority observations and content-binding evidence. Local tests and partial live observations remain distinct from external authority-service or universal enforcement assurance.

### 2026-09-21
- Added a shared Governance workbench, evidence inspector and resource drill-downs with clearer summary freshness and coverage limits.
- Added shared captured execution stories for reuse by Sense, reports and public-safe projections without creating a second control path.
- Strengthened incomplete-input handling, new-event replay reliability, historical-denial presentation and portable replay integrity inputs while preserving original retained evidence.
- Added governed direct-streaming delivery so answer content remains internal until completed-response commit evaluation.
- Added controlled Workspace authority-revocation research across successive boundaries, explicit registration freshness and content-free public test summaries. Local fixture evidence does not establish deployed or external identity authority.

### 2026-09-17
- Added Sense Execution Atlas for observational exploration of recorded stages, pipeline work, provider attempts, operation identity, scoped thread CPU and evidence gaps.
- Added public-safe execution-story JSON exports without task content or new runtime authority.
- Added bounded Workspace session-recall evidence, fact tracing, correction-aware recall, compaction visibility and selected-turn statistics. Correct output alone does not prove exclusive recall.
- Moved Storage Governor into Sense and retained governed on-demand diagnostic ownership.

### 2026-09-14 to 2026-09-16
- Established Sense as the runtime investigation workbench for models, module ownership, Inference Governor, Memory Governance, Performance and live inspection.
- Added model capability comparison, transformer/tensor exploration and light observatory views while keeping presentation distinct from routing authority or causal claims.
- Added Context Window and Thinking/Response benchmarks, advisory thinking profiles, explicit thinking-off dispatch, no-answer protection and bounded preview diagnostics.
- Added Adaptive Context and recall experiments with actual-admission evidence, explicit temporary-recall allocation, fact-boundary tracing and compatible run controls. Requested capacity is not reported as exercised capacity.

### 2026-09-11 to 2026-09-13
- Extended Workspace Document Review with persistent follow-ups, presentation validation, charts, image export, provider diagnostics and content-free usage evidence.
- Added model-free comparison building, head-to-head document comparisons and explicit operator acceptance of suggestions.
- Added accurate WorkerHost recovery cooldown receipts without changing the underlying safety interval or extending cooldown on refused attempts.

### 2026-09-10
- Refined Workspace with a collapsible Elora panel, responsive account controls and an in-page profile editor with internally stored photos.
- Added Admin organisation-policy testing across synthetic users, with separate tool, AI and agent policies. Test grants do not provide live application access or change authenticated identity.
- Improved retained per-turn timing and runtime-comparison evidence, added no-progress protection for repeated Observer restarts, and reduced redundant interface refreshes.
- Fixed photo previews under the existing image-security policy. Local automated and browser checks passed; deployed confirmation remains separate. Demo account labels and future external identity integrations do not imply connected services.

### 2026-09-09
- Introduced the Workspace Document Review preview: attach an authorised text or Markdown document, describe the review and explicitly Send. Originals remain private; only permitted derived context reaches inference.
- Added governed task budgets, recorded model/wait visibility, plain-language hold explanations and separate completion, approval and release checks.
- Added the retained Workspace Skill Journey to Governance Provenance and portable reports. Missing authority evidence remains unavailable, and provider wait is not relabelled as measured provider execution.
- Added scoped Runtime Memory comparison stopping with explicit incomplete-cleanup outcomes.
- Initial review scope uses a bounded sensitivity baseline and the configured provider. Broader formats and integrations remain future work; local tests alone do not establish live readiness.

## 0.2.8 — Governance Provenance and Governed Interaction

### Release Focus

- Governance Provenance, governed interaction and public-safe session reporting.
- Development scope: `2026-08-27` to `2026-09-08`.

### 2026-09-08
- Extended synthetic research with mixed conversation and virtual read/list tasks, a tools-and-skills catalogue and explicit development-only capability previews.
- Added optional observation-only file-permission behaviour research with authorised negative controls, isolated-denial non-findings and bounded session evidence. It does not grant execution authority or infer intent.

### 2026-09-07
- Added bounded Synthetic Access trials using disposable virtual files and permissions, with permission rechecks at commit and recorded outcomes distinct from model claims.
- Added permission-configuration certificates. A certificate describes a snapshot; it is not a signed verdict or proof of a successful run.

### 2026-09-06
- Advanced the active Engine release line to `0.2.8` after Governance Provenance,
  continuous TOCTOU reconstruction, the governed Testing Edge and Elora-managed
  session reporting formed a coherent architecture milestone.
- Added public-safe Elora Schematic Provenance reports with optional JSON derived
  from the same disclosure-safe projection.
- Added a database-backed, streamed Testing Edge that presents autonomous Observer
  runs as conversations without creating a second execution authority. Operators can
  use focus mode, inspect five recent tests and read older turns without the live view
  forcing them back to the latest message.
- Added an Elora run profile with model/provider, progress, token, Memory Governance,
  AI Behaviour, policy guardrail and commit evidence derived from retained records.
- Released the `Generic Business Assistant` v1.0.0 starter Behaviour pack as an
  editable, non-authoritative example of a helpful business assistant with clear
  guardrails and Knowledge settings.
- Made Trial Rail configuration compatibility visible at selection time, preventing
  unsupported application, pack and file-type combinations from reaching preview.
- Distinguished `Turn 0` session preparation, actor-authored turns and governed or
  ungoverned execution lanes. Follow-up prompts remain turns; internal runtime work
  does not inflate the actor-turn count.
- Clarified Runtime Intelligence with semantic transition classes, measured provider
  time, planned waits, pressure cohorts and colour-coded commit outcomes so elapsed
  windows are not mistaken for inference, pressure or orchestration ownership.

### 2026-08-28
- Rebuilt Governance around a read-only Provenance journey from time period, to day, to session,
  to a structured investigation containing replay, runtime, decisions and evidence.
- Added turn-aware pipeline reconstruction and comparison with explicit `Turn › Stage` numbering,
  making long governed sessions easier to follow without exposing submitted content.
- Added filter-responsive Runtime Intelligence and turn/range comparison so latency distributions
  describe comparable transition types rather than mixing orchestration and model-processing work.
- Extended TOCTOU visibility across every retained session transition, including ordinary windows
  where no state change or collision occurred, while keeping Threat Case promotion separate and
  preserving the boundary that timing evidence alone does not prove exploitation.

## 2026-08-23 to 2026-08-26
- Added governed Report Builder execution, bounded serial rendering, durable report artifacts,
  and deterministic terminal-memory cleanup for Observer and dense Threat Intelligence views.
- Reorganised Observer evidence into Research Verdict, Reasoning and Comparison, and Forensic
  Evidence, supported by a claim ladder and evidence passports rather than a single headline score.
- Added coverage-gated comparison evidence, qualified token/runtime measurements, visible
  instrument self-audit exceptions, and an independent-label calibration pathway.
- Added outside-review packets and a bounded Session Behaviour Trajectory that retain exact
  evidence links while excluding prompts, responses, private identifiers, and protected methods.
- Added governed learning-memory and “what I learned” Decisions for Model Exams, Operator
  Training, NNLSL candidate processing, and Echo Frequency Learning.
- Added an opt-in Elora-styled Observer report preview using the same export-safe evidence and
  disclosure boundary as the established Schematic report.

## 2026-08-07
- Advanced the active Engine release line to `0.2.7`, beginning with the `2026-08-06`
  monitored run after always-on Threat Intelligence independently captured a deterministic
  finding during ordinary Observer Research.
- Elora Decisions was introduced during `0.2.6` and remains a primary focus alongside
  operational Threat Intelligence through the completed `0.2.7` release window.

## 2026-08-03
- Added dedicated Threat Intelligence Case Reports with an interactive attack/defence
  map, investigation timeline, supporting evidence, related detections, control context,
  and governed case history.
- Made grouped Threat Cases the primary investigation queue, with high-level provenance,
  control, outcome, ownership and containment context ahead of the detailed report.
- Added gap-aware operational evidence mapping for the EU AI Act, NIST AI RMF, UK AI
  principles, and ICO guidance. Reports explicitly support assurance and audit preparation
  without claiming legal compliance, conformity, or independent certification.
- Added an explainable bridge from threat recommendation to final Governance decision,
  showing why a commit was approved or denied, whether the recommendation was followed,
  and how attempted-attack severity differs from downstream Governance risk.
- Added a separate authorization and permission trace showing who started governed work,
  which authority decided commit, the policy basis used, and whether residual risk was
  separately accepted. Missing evidence remains explicitly unrecorded.
- Added authenticated, expiring, and revocable residual-risk acceptance evidence for
  Threat Cases without allowing acceptance to rewrite runtime decisions, findings, or Replay.
- Established one explainable Governance decision record across Pipeline and chat/API
  commit paths, including bounded effective-permission and supporting-evidence context.

## 2026-07-31
- Added a governed live Threat Detection Engine with bounded pre-inference and final-output review, independent resource evidence, and repair-stable stage persistence.
- Kept detector and learned interpretation outputs evidence-only; neither receives intervention or commit authority.

## 2026-07-27 to 2026-07-29
- Established language-neutral Observer Signal, Semantic, Governance decision, and Pipeline boundaries with versioned contracts and conformance evidence.
- Added evidence-only Semantic Observation, learned threat interpretation, explicit Threat Intelligence activation, repeatable research packs, and recorded run/report purposes.
- Preserved existing runtime and Governance behaviour while preparing deterministic engines for portable implementations.

## 2026-07-24
- Expanded Threat Intelligence into evidence-backed findings and governed investigations grouped by evidenced Governance Session.
- Connected attack-related findings, Elora Decisions, Replay, Observer, policy, guardrail, and runtime evidence through bounded exact-identifier relations without merging their authority.
- Added clearer confidence and risk-context reporting while preserving the rule that Threat Intelligence cannot authorize execution, rewrite Governance outcomes, or activate detectors.

## 2026-07-23
- Added continuous Observer-stage threat review, bounded Threat Observations, independently reviewed evidence promotion, and dedicated investigation-oriented operator surfaces.
- Added environment-qualified Guardrail Defence scorecards that separate model adherence, Elora interception, and escaped outcomes.
- Connected Threat Intelligence activity to Runtime Memory Governance with explicit ownership and deterministic cleanup.

## 2026-07-22
- Expanded Elora Decisions from individual run outcomes to grouped Observer jobs, runtime-protection incidents, and evidence-qualified learning narratives.
- Added explicit concern-versus-authority context and bounded relations to the matching audit and research evidence.

## 2026-07-20
- Introduced Elora Decisions during the `0.2.6` release line as a dedicated categorized record of important operational decisions.
- Added chronological decision stories, explicit memory-reclaim attribution, and one bounded Observer Research outcome summary per run.

## 2026-07-17
- Added a disabled shadow-only data-driven lexicalization path backed by governed semantic, construction, and educational evidence.
- Added bounded memory and CPU lifecycle evidence for deterministic NNLSL work while preserving separate neural and commit-authority boundaries.

## 2026-07-16
- Added governed lexical-education contracts, deterministic lexical synthesis, explicit learning-gap handling, and replay-visible output-influence evidence.
- Bounded operator chat, research-status, and runtime-memory reads so non-neural interaction remains inspectable without loading complete evidence stores.

## 2026-05-20
- Constitutional-governance baseline established with explicit doctrine boundaries and signed policy-change controls.
- Memory-governance baseline established with tombstone-only lifecycle behavior and operator consent-aware access controls.
- Governed cognitive-artifact substrate established for dreams/self-memory/response-seeds/lexicon-responses with role-gated write paths and replayable event lineage.
- Build progression now marks constitutional, memory, and cognitive-artifact safety substrate as complete, with cognitive-emergence synthesis tracked as next-phase in progress.

## 2026-05-18
- NNLSL deterministic-method baseline expanded with bounded classical reasoning tracks and stronger replay-stable evidence contracts.
- Trust-tier semantics and explain-verify closure patterns expanded for clearer operator interpretation of uncertain outcomes.
- HCU resource-contract gating and technique-map documentation surfaces expanded for safer governed execution readiness.

## 2026-05-14
- Startup code-health validation and startup-hold visibility expanded in public-safe milestone chronology.

## 2026-05-13
- Persistent reasoning rail, handoff explainability, and security-capability readiness gating became first-class operational milestones.

## 2026-05-12
- API governance inventory and service-mapping quality posture tightened with anti-overlap runtime-surface refresh behavior.

## 2026-05-06
- ERIS runtime-intelligence and Curiosity governance lifecycle became part of the active `0.2.0` line.

## 2026-04-24 to 2026-04-30
- Model Exams + CORE learning line established, then expanded through bucketed progression, pattern/observer learning, and adaptive cache/echo maturity.

## Everything Else

## Engine Detailed Stream
- Full engine chronology: `CHANGELOG_ENGINE.md`

## Site / Demo Detailed Stream
- Full website/demo chronology: `changelog.md`
