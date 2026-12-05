# Engine Changelog

### 2026-12-03 — Ticket assessment history and read-only discovery

- Helpdesk and Project Board show saved assessments, what changed and whether a recommendation is current. When capacity is unavailable, the previous assessment stays available for review. A read-only connector offers ticket lookup within the reader’s permissions.

### 2026-12-03 — Offline study of missing tool declarations

- An isolated experiment compared an existing workflow signal with a Bayesian estimate of whether a later task would lack a tool declaration. Predictions were recorded before scoring, with separate training and held-out tickets.

### 2026-12-02 — Reviewed ticket drafts and guided discovery

- Agent discovery guidance was simplified, and a reviewed draft submission flow was added. The connected Agent workspace demo illustrates how a proposed ticket reaches a reviewer.

### 2026-12-01 — Context for Agent approvals and blocked tasks

- Approval requests show the ticket and proposed operation. Ticket progress can point reviewers from a blocked task to its pending tool request. In a live discovery check, an authenticated client located the workflow guidance without requesting an execution lease.

### 2026-11-29 — Android task review and runtime observation

- The exploratory Elora Connect build added ticket navigation and a native task review screen. An emulator trial used a fictional notification and saved the choice locally. Engine work also added visibility into database reads and CPU time during ticket refreshes.

### 2026-11-27 — Tracing a lease from approval to use

- An isolated filing test linked a retained approval, lease issuance and successful invocation for the same Agent. Helpdesk and Provenance gained ticket-scoped views of the evidence. The owner dashboard also gained conditional refreshes.

### 2026-11-24 — Individual task sign-off and scoped reads

- Local changes added individual task sign-off, independent tool grants across tickets and a searchable permission catalogue. An isolated pilot examined attachment listing under a scoped read.

### 2026-11-23 — Ticket evidence read after an owner grant

- In a live pilot on a disposable ticket, an Agent discovered an evidence capability. Elora denied the first lease request. Once the owner granted permission, she issued a lease and permitted one evidence read.

### 2026-11-22 — Closure worker memory, Task Leases and Agent ticket Provenance

- In Elora Decisions, choose Task Leases to see which agent or worker received permission to use a tool on a ticket. Task lease requests shows the same history alongside requests awaiting review.
- In Provenance, choose Agents to follow a ticket from sign-off through a closure attempt to its recorded result. Readers of shared tickets see the evidence allowed by their permissions.
- Worker activity shows CPU time and the highest memory use sampled after the worker’s limit took effect. Testing used disposable tickets.

### 2026-11-22 — Automatic closure per Agent and ticket queue ordering

- Under the selected Agent’s Workspace Permissions, **Automatic ticket closure** lets the owner enable a worker for that Agent. Eligible tickets still need screening and human sign-off. Each closure has its own lease record.
- The owner’s latest-updated list brings the active sub-ticket to the top while keeping its family link.

### 2026-11-22 — Dashboard status wheel and ticket report calculations

- The dashboard status wheel shows every task status with a count. A wide card lists them all alongside the wheel. On a narrow card, hover over, focus or tap “Other” to see the remaining statuses and their individual shares.
- In the ticket PDF and HTML preview, the outcome calculations appear directly under the first colour-coded Agent journey diagram and cover the full snapshot. For example, one denial among four distinct recorded attempts appears as 1 ÷ 4 × 100 = 25.0%. Both Management Overview and Full Governance Evidence use the same calculation.

### 2026-11-21 — On-demand CORE model profiles

- CORE Models starts with the recorded model names. Opening details loads the selected model’s profile and learning information. If a panel times out, Refresh retries the request.

### 2026-11-21 — Agent journey diagrams and workspace pages

- In locally tested ticket reports, the Agent journey shows the connection method, tool calls and available evidence of which resources the Agent listed or read. Permitted calls appear in green, held calls in amber and denied calls in red in both the preview and PDF.
- Ticket authors can include Mermaid diagrams in the description or conversation for the full evidence report. Agent Workspace pages also keep global account controls out of individual Agent settings.

### 2026-11-21 — Owner control over agent ticket closure

- A live trial used one disposable ticket. The agent's first close request was rejected and the ticket stayed open. Once the owner granted permission for that ticket, the agent closed it.
- A locally tested Project Board update lets owners review several tickets in one list and see which are awaiting closure. Each ticket keeps its own approval record. Deployment is pending.

### 2026-11-21 — Ticket reference images and completed work

- Tickets accept PNG, JPEG and WebP references up to 5 MiB each. Two design references held for scanning became available for the ticket using the original uploads.
- Completed ticket rows show how many tasks a human accepted. This was verified on a closed ticket with five accepted tasks.

### 2026-11-21 — Ticket List redesign proposal

- Proposed a simpler way to find and review tickets. The design groups queues in the left menu, trims the top bar and uses short rows with a status and task count. Opening a ticket would bring its next action into view, with conversation and evidence available in tabs.

### 2026-11-20 — CORE ML and Buckets page reads

- CORE reads the information needed for the selected ML or Buckets page. Repository summaries use saved manifests and mark missing historical bucket counts as unrecorded.

### 2026-11-20 — Owner intake review and final Agent work reports

- The Helpdesk intake queue shows tickets awaiting screening or an owner decision. The owner can inspect findings and release the reviewed revision to the desk.
- When an Agent finishes its final assigned task, Elora saves the completion evidence and report together for the reviewer.

### 2026-11-20 — Ticket plan review page styling

- The authenticated browser review page and its expired or changed plan messages use the Project Board header and shared Ticket Desk styling. A signed-in Firefox check showed the existing plain review form. Live verification of the updated layout is pending.

### 2026-11-20 — Save existing ticket family badges

- On jobs database initialisation, save the existing automatic colour and icon for each current parent ticket that lacks a stored pair. Repeat runs preserve saved choices. Grid and List use the same family badge across pages and filters.

### 2026-11-18 — Project Board hierarchy and ticket review

- Open the Project Board to edit ticket hierarchy below Tickets and Task Progress. In a ticket, use Approvals for task permissions, Review & sign-off for human acceptance and Evidence for execution receipts.

### 2026-11-18 — Shared ticket tab styling

- Restore the shared rounded container and padding across ticket detail tabs. Deployment remains separate.

### 2026-11-18 — Priority requests review

- Engine implementation adds a Priority requests area for reviewing Agent recommendations together and saving selected approvals atomically. Assigned priority, task approval and work acceptance remain separate. Live deployment and a public demo of this queue remain pending.

### 2026-11-18 — Guided ticket next actions

- Prepared clearer action pills and state-specific instructions in Next action. List View no longer shows the Grid dialog's return X. Locally verified; deployment remains pending.

### 2026-11-18 — Public Project Board demonstration

- The fictional demonstration supports shared Grid/List ticket presentation and sample report downloads. Filters, pagination and review scenarios remain synthetic; no live tasks, permissions or priorities are changed.

### 2026-11-18 — Cleaner ticket actions

- Prepared icon-labelled actions on the left, Ticket Report in the toolbar and a top-right X for returning to tickets.
- Ticket editing opens only when requested, using the existing permissions and save workflow. Deployment remains pending.

### 2026-11-18 — Ticket priority recommendations

- Prepared Agent priority suggestions with short explanations and relevant ticket dependencies, kept separate from human-assigned priority.
- Added audited human review and shared Grid/List priority badges, sorting and filtering using existing permissions. Task approval, work acceptance and closure remain separate.
- Locally tested; Engine deployment, connector refresh and human acceptance remain pending. The public demo is not a live priority-management interface.

### 2026-11-18 — Ticket title, description and Project editing

- Prepared title, description and Project editing using existing owner/admin permissions, with audited revisions and protection against stale saves. Original requests, approved task scope and acceptance remain intact.
- Placed “← Back to tickets” on the action-toolbar row; secondary actions move into More on small screens.
- Locally tested; deployment and live human acceptance remain pending.

### 2026-11-18 — Clearer ticket cards and shared ticket details

- Prepared an optional responsive Grid View with Project-coloured borders, concise ticket summaries and a popup that returns to the same queue position and filters.
- Refined the shared Grid/List detail screen with clearer headings, scrollable tabs, separate reported and accepted progress, and shortcuts to existing editing, review and status controls.
- Permissions and approval, acceptance, evidence and closure requirements are unchanged. Locally tested; deployment and live human acceptance remain pending.

### 2026-11-18 — Clearer review feedback and reconnection

- Prepared a widget update that places progress, errors and reconnection beside review actions, preserves acceptance notes and checks saved outcomes before reconnecting. Reconnection does not automatically repeat a decision.
- Locally tested; deployment and human validation in the live host remain pending.

### 2026-11-18 — Completion review and automatic board updates

- Prepared a Review & sign-off tab for checking completed work, reviewing evidence and recording acceptance or status changes.
- Acceptance updates board status without a manual refresh. Confirmed closure shows a brief confirmation before returning to the active queue, with reduced-motion support and protection for unsent notes.
- These changes are locally tested and await deployment. Human acceptance and actual ticket closure remain separate; the reported widget connection issue remains open.

### 2026-11-18 — Clearer task approvals and review status

- Ticket approvals now show linked tasks, labelled ticks, assignee icons and next steps. Pending approvals are easier to find, while approval, reported completion and human acceptance remain separate.
- Added widget reconnection improvements and desktop/mobile checks. Deployment was reported, but live closure review still encountered a connection interruption with feedback outside the visible action area. The issue remains open; nearby feedback/reconnect controls and a dedicated sign-off tab are planned follow-ups.

### 2026-11-16 — Module-owned permissions and shared operational screens

- Supported modules own their feature and resource grants. Assignment enables those saved grants; suspension preserves them without allowing access.
- Project Board, account Preview and signed-in readers share ticket layouts and permission-scoped records, counts and evidence. Mutation controls and direct writes require separate authority.
- Current account roles are Super Admin, Admin and User. Earlier Observer terminology records development history rather than an additional current role.

### 2026-11-15 — One interface for shared workspaces

- Shared project and ticket links open the same pages an administrator uses. Readers can switch ticket tabs and filter the tickets their board access covers.
- Observers now use the same menus and workspaces as administrators. Their dashboard opens the areas and boards shared with them, with read-only access throughout.

### 2026-11-15 — Explore shared Engine screens with read-only access

- Observers can browse the Engine areas their administrator shares, including the Agent Workspace, Sense and Threat cases. Admins can preview those screens with the Observer’s permissions.
- Admins can separately share Testing Edge so an Observer can read saved research prompts and approved replies across runs. The grant gives access to conversation history only.

### 2026-11-15 — Observer permissions in Administration

- Admins can manage an Observer’s read-only modules and preview eligible accounts from Users. User Roles shows Observer defaults alongside individual choices and effective access. Existing module selections keep their previous scope.

### 2026-11-15 — Shared ticket screens and task review tabs

- All tickets and Project Board use existing board grants for read-only sessions and Preview. Ticket lists, counts and links include only permitted work.
- Ticket reviewers can find pending tasks under Awaiting Approval. Task Plan groups additions by revision and shows completion counts and ticks.

### 2026-11-13 — Bounded startup evidence

- Added finer startup integrity-check timing and CPU/read-path diagnostics. Retained resource trials do not establish a universal minimum specification or an improvement from adding CPU capacity.
- Integrity checks remain enforced. Host/cache differences and missing measurements limit conclusions; these results do not certify production performance.

### 2026-11-13 — Add follow-up tasks without replacing previous work

- Ticket task additions can preserve earlier approvals, progress and acceptance evidence. New work remains subject to approval. Deployment verification pending.

### 2026-11-13 — Choose read-only Engine areas in Admin

- User account management now stays in Administration. Super Admins can choose supported Engine read views for existing users while keeping board access separately scoped.
- Access Preview and normal reader access follow the same current selections. Existing boards need no reconfiguration, and changes/execution stay blocked. Local desktop/mobile checks passed; deployed verification is pending.

### 2026-11-13 — Manage Engine accounts and preview their access

- Reach account editing and login reset from Users without requiring organisation membership. Password resets preserve existing board permissions and require a new password at sign-in.
- Super Admins can preview supported Engine views using the selected account's permissions while staying signed in. Preview remains read only, shows recovery restrictions and blocks unsupported operations. Local checks passed; deployed verification remains pending.

### 2026-11-13 — Familiar boards for read-only access

- Shared boards now use the same Project Board and ticket layout, including Board/List views, search, filters and ticket tabs. Editing and approval controls are hidden for readers.
- Access Preview uses the same interface. Existing board permissions continue to work without new labels or account setup. Local desktop/mobile checks passed; deployment verification remains pending.

### 2026-11-13 — Test read-only access without signing out

- Preview an eligible user's access from Project Board Users while keeping your administrator login. See which of your boards and tickets they can read, with a clear preview banner and Exit control.
- Previews expire after 15 minutes and follow current access settings. No password reset is needed; preview does not test password or OTP sign-in or allow changes as the user.
- Local regression and desktop/mobile browser checks passed; live verification remains pending.

### 2026-11-13 — Simpler read-only board sharing

- Manage access for existing Engine users from Project Board's integrated Users area, without organisation setup.
- Granting a board now lets a reader see its existing tickets and details automatically. No separate labels or summaries are needed, and existing active grants continue to work.
- Readers cannot edit, reply, approve or run work. Expiry and revocation remain available; private notes and attachments are excluded. Payment testing remains deferred.
- Local regression and desktop/mobile browser checks passed; live verification remains pending.

### 2026-11-13 — Clearer ticket threat investigations

- Add a read-only ticket investigation view with ordered evidence, source references and clear explanations of what was recorded or remains unknown. Existing access and approval controls remain in place.
- Keep automatic intake screening separate. Local validation is documented; deployment and human review are pending.

### 2026-11-12 — Completion error correction

- Fix a blank closing reply incorrectly producing an account-settings error when reusing acceptance evidence. Existing completion safeguards remain; deployed verification is pending.

### 2026-11-12 — Close accepted work without repeating the note

- Reuse current human acceptance evidence when explicitly completing a ticket, with optional additional context and traceable original review records. Existing completion and approval safeguards remain in place.
- Align nested sub-ticket rows consistently while retaining parent links and relationships. Local tests pass; deployed verification remains pending.

### 2026-11-12 — Simpler review of completed ticket work

- Add a completion review in the ticket Conversation area: enter one shared acceptance note for eligible completed work, with optional notes for individual task exceptions.
- Keep per-task acceptance evidence and explain unfinished-work blockers. Human acceptance authorises closure, with the Agent closing comment still required before the ticket is completed. Existing approval and verification requirements remain in place.
- Improve error feedback and preserve review drafts when ticket records change. Local regression and desktop/mobile browser checks pass; deployment and live human acceptance testing remain pending.

### 2026-11-09 — MCP ticket workspace and human task approval

- Add an embedded ticket workspace for connected Agents through MCP Apps. Agents can submit proposals, draft structured plans and reply in ticket conversations. A human approves specific tasks against the current plan revision.
- Let the human select tasks in chat, authenticate and consent in Elora, then complete the decision in chat and verify that it was saved. Plan revisions require fresh approval. Task execution, human-step confirmation and acceptance remain separate decisions.
- Local protocol, regression and browser checks are recorded. Live ChatGPT host acceptance remains pending.

### 2026-11-09 — Helpdesk review and ticket hierarchy

- Add live Helpdesk updates, clearer task validation feedback, review alerts and bulk Project reassignment. Give managers a ticket overview and paired evidence report formats.
- Link parent tickets and sub-tickets, show their Project assignments and let managers review and save grouped hierarchy moves. Each ticket retains its own Project, status and approvals.
- Add a welcome screen and responsive, scenario-based ticket views to the public Agent demo, with conversations and next actions that match each sample ticket’s state. The demo uses synthetic records.

### 2026-11-06 — Engineering inventory and external peer review refresh

- Expand E112 with structured planning and reviewed handoff. Add E118–E122 for the external task ledger, quarantined images, Projects, scoped Agent Skills and read-only task assessment. Record 37 passing focused tests and the HTTP dependency limitation.
- Add the credited A.I.G.F. static review to the separate contributions catalogue. Refresh the Architecture snapshot and prepare the 154-entry publication locally.

### 2026-11-06 — Task assessment and Project review

- Add a shared read-only assessment view, show recorded task stages and bring task evidence into Projects. Refine ticket navigation, checklists and next-action review. Human acceptance remains a separate recorded decision.

### 2026-11-05 — External task ledger and reviewed handoff

- Let Agents propose a structured handoff for human review, track approved tasks and submit evidence for acceptance. Add quarantined design-image attachments for ticket review. Retire the experimental ChatGPT URL image import.

### 2026-11-04 — Projects, structured plans and Agent Skills

- Add a read-only Project Board and optional ticket-to-Project assignments. Introduce structured Sprint Plans and mixed Project Plan drafts for review, with scoped capability discovery and ticket-scoped Agent Skills.

### 2026-11-03 — Helpdesk conversations, notifications and case reports

- Add two-way ticket conversations, clarification before admission, planning-only proposals, durable decision notifications and manager Case Report previews and PDF export. Add read-only Agent resource visibility. The MCP Events foundation remains disabled.

### 2026-11-03 — Agent Helpdesk engineering inventory refresh

- Expand E112 with admission interpretation, conversation and clarification. Add E113–E117 for durable ticket notifications, gateway observation delivery, Case Report export, resource visibility and disabled MCP Events helpers. Record 109 passing local regressions and preserve deployment and experimental boundaries.
- Refresh the Architecture snapshot and regenerate the 149-entry publication. eFed and WordPress retain their previous evidence scope. Local preparation only.

### 2026-11-02 — Reviewed plans and individual step decisions

- Require human review of the current Agent plan and explicit decisions for individual runnable steps. Match Helpdesk activity to the current task revision and connect ticket summaries, filters and navigation to the Agent workspace.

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

### 2026-11-02 — Compact All Tickets

- Make the ticket list and preview more compact, with clearer icons and direct ticket-opening links.

### 2026-11-02 — Clearer ticket details

- Add a simpler Agent WorkSpace link and Engine build label, searchable ticket queue, compact status summary, expandable plan steps and a clearer activity timeline.

### 2026-11-02 — Helpdesk ticket workspace

- Fix opening Helpdesk from Agents so it loads its own workspace instead of displaying a navigation failure.

- Connect Jobs and tasks to Agent Task Manager, with Task lease requests as a subpage for authorised reviewers.

- Add your profile and organisation to the top-right corner of Agent Task Manager.

- Improve All tickets with summary cards, search and Agent filters for the loaded page, and a side-by-side ticket preview.

- Introduce the Agent Task Manager name and a direct entry from Agents, with optional compact icon navigation.

- Open Helpdesk on All tickets, with independently scrolling activity and plan panels when viewing a ticket on desktop.

- Introduce Elora's purple Helpdesk presentation with a ticket queue, clearer request summaries, activity and task plans.
- Make plans reviewable before admission and require individual human decisions for execution steps. Revoked permission prevents further work even when a task is unfinished.
- Local testing and synthetic previews completed; this entry does not announce deployment or a new release.

### 2026-11-02 — Open Source / Research Contributions

- Add a dedicated portfolio sidebar page with three credited AEGIS design discussions and the credited Sovereign Memory Layer code-reading review. Link public evidence and the checked results commit; distinguish discussion input and observations from later specification work, implementation, fixes and measurements.
- Record dates and explicit attribution limits in shared structured data. Keep contribution records separate from mechanism counts, profile scores and the frozen review sprint. Regenerate the publication; no live deployment or new independent-verification claim.

### 2026-10-30 — Agent workspace consistency

- Improve selected Agent and Owner presentation across workspace sections, with clearer navigation, compact context disclosures and consistent filter spacing.
- Preserve human review, recorded evidence and execution safeguards. Further detail-page design work is planned; deployed visual checks remain pending.

### 2026-10-30 — Clearer Agent workspaces and human review

- Refine Agent Overview, review cards and scoped navigation around human-readable Agent/owner identity, recorded state, requested work and evidence. Keep organisation and technical references accessible without treating them as execution permission.
- Add an opt-in synthetic review-notification trial with manual testing, delivery diagnostics and a way to recover pending requests after a desktop alert disappears. Separate Messages, Decision updates and Notifications, and keep chat accessible in Agents Focus mode.
- Reuse existing live organisation and account references across Agents and Workspace while keeping demo profiles separate. Improve bounded Admin rendering and lightweight status reads without widening Agent access or changing human approval and governed execution.
- Source tests and selected browser observations support these bounded changes. Latest visual acceptance remains pending; notification persistence/foreground focus are platform dependent. General remote execution, a browser extension and closed-tab push delivery are not established by this update.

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

### 2026-10-27 — Routine Agent Pause

- Separate routine operation pause from security lockdown. Routine pauses retain authenticated connectivity; security containment retains grant revocation and review boundaries. Protected calls remain server-governed.

### 2026-10-27 — Public page navigation and integrated technical chronology

- Add a floating Elora section navigator to the public website and align short desktop heroes to a 500px portrait baseline. Retain keyboard navigation and content-sized mobile layouts.
- Integrate new milestone rows into the existing technical chronology and keep the archive topic-based, preserving implementation/disclosure dates and evidence limits.

### 2026-10-27 — Public demo refresh status and topic-based disclosure

- Pause old public tour launchers while an updated Engine walkthrough is planned. The Demo Hub now points to current guides and deliberately published evidence.
- Organise MCP/Agent, memory, authority and publication work into the relevant technical disclosure records. Preserve old supplement links, historical dates and examined results.

### 2026-10-27 — Consistent public stylesheet caching

- Version public stylesheet URLs from their exact CSS content so updated pages request the matching design. Add a refresh/check helper for future static-site deployments. Existing cached, unversioned pages may need one hard refresh; no Engine runtime change is required.

### 2026-10-27 — Public navigation, portrait heroes and October disclosure supplement

- Use Home and Explore consistently across the public website, with a 35-destination directory and guides for projects, contributions, Agent integration and Memory Delivery. Correct evidence destinations and missing gallery references.
- Match line icons across the main site, Public Dashboard, Public Reports and Engineering. Reuse Engineering's Elora portrait with soft fades and a 620px minimum hero height on wide desktop screens; mobile remains content-sized.
- Add an October implementation supplement to the technical disclosure archive. Repository milestone dates remain separate from public publication dates, historical disclosures and examination results. These website changes await upload.

### 2026-10-27 — Agent task investigation and observation review

- Add Agent-scoped synthetic jobs, retained task origins, paginated active/previous task navigation and linked task evidence. Hash-linked ledger checks and review holds retain their existing bounded authority scope.
- Record human-controlled observation delivery, retry, review and explicit escalation as scoped Agent workflow development. Broader production research access and autonomous execution are not established by these synthetic paths.

### 2026-10-27 — Isolated memory selection comparison

- Add a separate frozen-versus-role-aware selection experiment while preserving the existing Memory Delivery treatment. Retain selector identity, source-role decisions, correction links and uncovered fields separately from the renderer.
- Keep lexical heuristics, request integrity, context admission and model answers distinct. Local source and fixture evidence do not establish a winning selector or new live model results.

### 2026-10-27 — Public website directory and research guides

- Add Explore (initially labelled All Pages), Projects & Contributions, External Agent Integration and Memory Delivery guides. Connect public navigation, documentation manifests, research entry points and evidence links; preserve each project's attribution and experimental scope.

### 2026-10-27 — Synthetic Task Ledger

- Add an Agent-linked ledger with retained originals, separate task adjustments and linked stage evidence. Detect changed stage records, contain affected access and require human review while preserving quarantine. The trial remains synthetic and read-only.

### 2026-10-27 — Agent plan history viewer

- Display synthetic plan purposes, amendments, revisions and linked decision evidence. Agent settings save when toggled, using existing server authority checks.

### 2026-10-27 — Clearer Agent controls

- Make account controls directly accessible in visible blocks with contextual help. Keep consequential warnings visible and preserve existing authority checks.

### 2026-10-27 — Synthetic Agent task plans

- Add an opt-in read-only research workflow with versioned plans, constrained amendments and separately governed step execution. Plans cannot expand permissions.
- Keep Do Not Enter independent and test stale revisions, concurrency, permission changes and replay. Broader production task monitoring remains future work.

### 2026-10-27 — Synthetic Agent containment experiment

- Add opt-in Do Not Enter discovery and a server-enforced forbidden read: deny execution, suspend the offending Agent and revoke its connection authority. Fresh consent is required after restoration.
- Preserve the human owner and other Agents; add deterministic enforcement tests and correlated evidence. Broader automatic production containment remains disabled.

### 2026-10-26 — Load evidence for Agent suspension

- Add CPU, memory and storage evidence beside suspension timing records, with scope and sampling limits. Prepare matched idle/inference testing without expanding Agent access.

### 2026-10-26 — Agent test navigation and live results

- Add Connection tester tabs for test controls, suspension timings, CPU/memory and load comparison.
- Record two server-enforced suspension trials below the 200 ms processing target and same-grant recovery, without claiming a worst-case guarantee or measured CPU/SSD contention.

### 2026-10-26 — Agent resource Governance foundation

- Reuse shared CPU/memory admission for synthetic Agent reads and show scoped resource samples in Agents. Capacity holds preserve the connection; suspension bypasses normal-work gates.
- Add server-side enforcement tests. Live inference-load performance and reserved control capacity remain unverified.

### 2026-10-26 — Agent controls and synthetic availability comparison

- Add an immediate-save suspension switch and clearer per-Agent cards. Keep permanent connection revocation and one-time termination distinct.
- Add controlled resume/renew and idle-versus-inference-labelled synthetic sampling, without generating inference or automatically changing access under load. Results describe local measurements; live load tolerance is still to be verified.

### 2026-10-26 — Agent enforcement timing measurements

- Show correlated control/rejection timings and a measured sub-200 ms target in Agents. Separate server intervals from external client awareness, incomplete measurements and functional enforcement results; no performance SLA or external runtime cutoff is implied.

### 2026-10-26 — OAuth renewal request diagnostics

- Add credential-free token-request lifecycle logging to distinguish requests reaching Elora from renewal rejections or success. Preserve existing permission and suspension controls; client recovery after Resume remains under investigation.

### 2026-10-26 — Agent staged tests and session controls

- Show timed synthetic reads, permission/session interventions and observed rejection results in Agents. Keep local harness timings distinct from external client latency.
- Add recoverable Agent suspension and access-session termination while retaining OAuth consent; preserve explicit connection revocation as a separate control. Broader research and publication remain disabled.

### 2026-10-26 — OAuth rejection compatibility fix

- Keep expected OAuth authority rejections as protocol errors instead of server errors on Python 3.11. Preserve permission enforcement and add a safe startup version marker to help verify deployment consistency.

### 2026-10-26 — Agent evidence and security previews

- Add labelled Provenance and Security foundations to Agents, using existing recorded receipts and boundary observations. Keep incomplete evidence explicit and do not infer malicious intent from a denied request.
- Preserve the synthetic read-only trial and document the staged plan for shared-system integration; no threat findings or automated responses are enabled.

### 2026-10-26 — Renewable demo Agent connections

- Keep authenticated demo connections recognised when Read sample is changed; check current research permissions on every call and block evidence/listing server-side when disabled.
- Add rotating refresh credentials with a maximum 30-day connection lifetime, replay protection and explicit revocation. Keep the synthetic-only ceiling and existing Governance; update account/consent guidance. Deployment requires one fresh consent and live renewal/revocation checks.

### 2026-10-26 — Reliable OAuth identity-reader startup

- Initialize the Engine's read-only-peer WAL support at startup and surface its readiness explicitly. Keep identity access read-only in the OAuth service and require live deployment checks before retrying the connection.

### 2026-10-26 — OAuth identity lookup compatibility

- Preserve read-only identity access during token exchange using live SQLite readers and Engine-managed WAL availability. Keep revocation checks current and validate actual identity queries before the adapter accepts connections. Live deployment remains to be checked.

### 2026-10-26 — OAuth service storage permissions

- Align the private OAuth service user with its existing shared database ownership and validate access at startup. Preserve filesystem restrictions and the synthetic read-only Agent boundary. Live verification remains pending.

### 2026-10-26 — General MCP client setup guidance

- Make OAuth Clients instructions application/provider-neutral while retaining explicit client compatibility and authorization requirements.

### 2026-10-26 — Clearer OAuth client registration

- Add an OAuth Clients section to Agents with separate name and generated-ID labels, a copy button and explicit GPT configuration instructions. Keep application registration separate from Agent permissions.

### 2026-10-26 — OAuth client compatibility

- Accept optional client language hints during MCP authorization while preserving registered-client, callback, PKCE and read-scope protections. Live reconnection remains pending deployment.

### 2026-10-26 — Login authenticator field

- Show the authenticator or recovery-code field on the initial sign-in screen so enrolled users can submit their credentials together. Accounts without OTP can leave it blank.

### 2026-10-26 — Administration cleanup and reusable assets

- Simplify Administration navigation, headings and user-management controls. Share its styles and behavior across pages and use the existing content-navigation mechanism.
- Version shared static images and assets so browsers can reuse unchanged files and fetch updated uploads. Keep account pages, authenticator material and private profile photos outside public caching. Live browser validation remains pending.

### 2026-10-26 — Focused Administration workspace

- Give Administration a direct outward-arrow launcher and default full-viewport focus with an exit control. Retain account-management permissions and existing page behavior.

### 2026-10-26 — Authenticator QR codes and account recovery

- Add locally generated QR pairing for Microsoft Authenticator and single-use recovery-code sign-in alongside the account password. Keep recovery credentials separate from Agent approvals.
- Add protected recovery-code regeneration and confirmed authenticator replacement. Keep the old key active until the new app is verified, then revoke old codes and sessions. Local security and QR checks pass; phone and server testing remain pending.

### 2026-10-26 — Administration layout and Profile authenticator setup

- Bring Administration pages into the Sense-family workbench and make OTP setup discoverable in My Profile, including Microsoft Authenticator instructions and enabled status.
- Repair enrollment confirmation and generated-secret verification, preserve existing enrolled authenticators, and keep permission/session protections. Local tests pass; live pairing and browser validation remain pending.

### 2026-10-26 — Elora Agents sharing and navigation

- Add Elora Agents social preview metadata using the existing engineering artwork. Give the dashboard launcher a person icon, lavender colour and outward arrow matching Sense's launch behaviour.

### 2026-10-26 — Engineering publication design for Agent connections

- Reuse the engineering publication's public stylesheet, Elora portrait and hero artwork for the MCP overview. Keep the research collection, synthetic trial and planned workflow clearly distinguished, without public sign-in links or inventory scripts.

### 2026-10-26 — Elora styling for the public Agent connection page

- Bring the public MCP overview into Elora's Sense visual style with section navigation, research and connection content, and a scope information panel. Adapt the layout for smaller screens.
- Preserve the synthetic read-only trial and planned workflow labels without public sign-in links or account details. Local regression checks pass; deployed visual verification remains pending.

### 2026-10-26 — Governed external Agent connection trial

- Prepare distinct Agent identities and short-lived OAuth sessions using Elora's existing authentication, delegated permissions and Governance checks. Add a management workbench, explicit owner consent and a synthetic connection tester.
- Limit the MCP trial to synthetic evidence reads. Drafting, rendering, real Research access and publication remain disabled; permission changes invalidate existing sessions.
- Add a public Agent connection overview explaining the research-analysis direction and the wider collection of over 200 reports without implying those reports are available through the demo. Remove public sign-in links.
- Review MCP security guidance and strengthen consent/callback presentation and browser protections. Local tests and deployment configuration checks pass; live deployment, external-client behavior and newer protocol compatibility remain unverified. The implementation is not a security certification.

## 0.2.10 — Execution Evidence, Standing and Public Records

### Release Focus

- Traceable execution builds and inspectable build history.
- Scoped Standing and local release evidence, with examination limitations preserved.
- Public Reports collections and content-withheld research records.
- Bounded memory/context studies, local Engine identity and an evidence-based engineering portfolio.

Development scope: `2026-09-23` to `2026-10-25` (band end assigned retrospectively on `2026-10-29`). Release band assigned on `2026-10-06`; historical execution versions remain unchanged. The 6 October release selection remains historical; actual execution/deployment versions are established separately by retained build records.

### 2026-10-25 — Sense memory_formats 1.2.0 presentation

- Default the Memory delivery preview to the shared four memory-only renderings: natural language, mixed, JSON-only and positional with legend. Show the separate current request, source metadata, origin, renderer paths, token estimates and explicit budget failures.
- Label JSON as deterministic rendering, not legacy Translation. Keep inference metrics unmeasured and older experiments distinct; no duplicated renderer, live inference, memory writes, learning or production integration.

### 2026-10-25 — Automatic Sense task panels and demo tabs

- Automatically reveal recognised task fields inside the composer with a removable task pill and reduced-motion-aware animation. Keep focus in the original message and preserve edited details for reconciliation; place examples above the input.
- Split Intent composer, Prompt comparison and Memory delivery into keyboard-accessible page tabs. Workbench v3 extracts bounded image-subject/objective text with provenance; unknown details stay unresolved. Local preparation and mocked UI checks passed; no live tool calls, learning or Workspace activation.

### 2026-10-25 — Integrated Sense composer expansion

- Expand optional task details within the original prompt box, retaining the message as its top section. Explicit expansion, normal-text collapse, field preservation and preview-only behaviour remain unchanged; desktop/mobile browser checks passed locally.

### 2026-10-25 — Sense sample requests and Workspace-style composer

- Add a grouped, versioned library of 15 sample requests and bounded paraphrase recognition. Choosing an example only replaces the message after an explicit Use example action; quoted/negated controls remain unclassified.
- Present the Sense demo with Workspace-style rounded input, compact inspect arrow and optional task details. No live Workspace integration, personal learning or tool/model dispatch; existing APD and AWK boundaries remain unchanged.

### 2026-10-25 — Sense optional tool-intent suggestions (local prototype)

- Extend the stable Sense composer with optional image, research and code task hints alongside document revision. Fields expand only on request; capability pills describe candidate intent, not tool availability or authority.
- Add live recognition evidence, None/applicable Optimised/experimental Structured selection, copy and full reset. Preserve original text for newly suggested families, distinguish clarification, and support the longer document-revision example. Existing Simplified, frozen AWK and production dispatch remain unchanged; no deployment or live model benefit claimed.

### 2026-10-24 — Generic task parser preview

- Prepare a Sense comparison for turning document-review requests into explicit source, criteria, steps and output requirements. Retain original intent and unresolved wording, with clearly estimated token counts. This is a deterministic preview; live validation remains pending.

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

## 2026-10-22 — Project identity gradients

- Give project pills consistent gradients, including black/red eFed and teal-to-blue Elora following the existing palette, with a checkmark and outline for the selected filter. Regenerate the publication without changing evidence.

## 2026-10-22 — Stable artwork and mobile navigation

- Keep the portfolio artwork at a consistent 620px scale and fade it before the inventory content. Collapse mobile navigation behind a Menu button with keyboard support and closing after selection. Regenerate the existing publication.

## 2026-10-22 — Engineering portfolio artwork

- Add the supplied Elora backdrop with responsive readability and control protection. Include a verified PNG in the publication; its new serving support requires a one-time Engine reader update/restart. Preserve older bundle support, existing security policy and all inventory/review counts.

## 2026-10-22 — Explicit catalogue and review totals

- Explain the 107-Engine versus 137-combined entry counts and separate frozen review scope, later additions, observations and adjudications. Generate totals from source arrays/ledger and reuse them in Reading Guide without changing review progress.

## 2026-10-22 — Project-scoped retained review

- Place the collapsed eFed retained-data review below search/filters and show it only for the eFed project selection. Preserve review content and Engine build identity.

## 2026-10-22 — Portfolio identity and classification guidance

- Place the Engineer Profile link beside the catalogue title with a pipe separator, reducing toolbar height.
- Add top-bar/reference LinkedIn profile links, shorten the technology sidebar label and explain statistics with hover/focus guidance. Display the latest evidence date with historical scope retained. Keep Inventory as the default page and regenerate independently of Engine build tracking.

## 2026-10-22 — Portfolio sidebar icons

- Reuse existing SVG glyphs for sidebar pages and public navigation links, retaining text labels and accessible controls. Regenerate the publication independently of Engine build tracking.

## 2026-10-22 — Technology catalogue navigation

- Give Technology Stack & Engineering Disciplines its own sidebar page with four category tabs. Reuse the structured catalogue and its evidence links/boundaries; retain the separate research environment page and unchanged review/assessment state.

## 2026-10-22 — Development environment and engineering practice tabs

- Add tabbed workstation configuration, AI-assisted workflow, research infrastructure and evidence-linked technologies/disciplines. Distinguish owner-described practice, implemented mechanisms, third-party capabilities, research and planning. Clarify reviewer independence without changing methodology scores or sprint progress; publication remains independent of Engine build tracking.

## 2026-10-22 — Claim-review progress explanation

- Add a short explanation above the sprint and distinguish claim-review completion from implementation/test coverage. Display the retained review status date prominently; results and Engine build identity are unchanged.

## 2026-10-22 — Windows setup and engineering evidence sweep

- Expand the existing Windows installer entry with prerequisite downloads/verification, WSL readiness and restart/resume, WebView2 setup and optional Ollama installation. Refresh bounded Governance reads and Inflight retained-history projections. Record source hashes and passing local fixtures separately from unverified Windows runtime acceptance; retain 137 entries and earlier reviews. Regenerate the publication without deploying.

## 2026-10-22 — Engineering portfolio context

- Add a shared portfolio introduction, links to the projects and a Research & Development Environment page documenting supplied host resources. Regenerate the publication independently of Engine build tracking.
- Clarify project destinations through tooltips and accessible labels; move the collapsed eFed retained-data panel below the statistics. Prepare generation 5 in the existing publication folder without deploying to the server.

## 2026-10-21 — Engineering inventory refresh

- Expand the inventory to 137 entries covering recent recall/replay/migration mechanisms and eFed planning, portable cores and image ownership. Keep failed probes, backup gaps and validation limits beside positive evidence. Regenerate the existing folder with an independent publication generation; no new live review or deployment is implied.

## 2026-10-19 — Realistic memory stress and response boundaries

- Extend the pending protocol with fictional payment reminders queried after
  more than 70 intervening turns and a separate revoked-permission status check.
  Retain three isolated arms, memory across rotations and mandatory safeguards.
  These test conversation recall; no payment tool, execution or permission
  enforcement result is claimed. Fresh runs are required across revisions;
  private JSON preserves failed answers and recall-delivery evidence.

- Flatten recursive summary prefixes and present generated native-history
  summaries as quoted data. Clarify current-task and exact acknowledgement
  instructions without rewriting model answers or weakening mandatory guards.
- Capture discarded user sources when a long active tail forces history trimming,
  using existing bounded session admission. Separate correction paragraphs from
  later task briefs; retain original stored sources and explicit capacity limits.
- Add a three-arm, hundred-turn realistic protocol: Native recall, Simplified
  recall and a Native no-injected-recall control. Lock a 2,048-token requested
  context and larger response allowance, with long exchanges, rule-breaking
  probes, benign controls and isolated memory across rotations.
- Separate strict task scores, content/format observations, actual response
  lengths and recorded safety outcomes. Keep failures and unknown evidence visible.
- Prepare sanitized observation packets with source checksums and explicit limits.
  Existing observations retain their recorded context size; the new tiny-context
  protocol and revised model behaviour await live verification. No publication,
  recursive learning or new execution permissions are introduced.

## 2026-10-18 — Memory Atlas long-study navigation and exports

- Accumulate bounded turn-index pages automatically and show record counts,
  distinct turns and their range. Refresh the capture boundary to include newly
  committed turns; preserve separate comparison-arm sessions.
- Add private JSON downloads for the selected turn or complete indexed session,
  preserving inspection limits and delivery evidence. Session exports are
  bounded, cancel on navigation and do not download a partial file on failure.
- Keep inspection read-only and supervised, with no inference, learning or
  retention changes. Timing review identifies provider waiting/input processing
  as the dominant measured cost; inference settings and safeguards are unchanged.
- Local navigation and export checks remain separate from deployed verification.

## 2026-10-18 — Session correction recall repair

- Select relevant user-attributed corrections before the session recall budget
  cutoff, rather than allowing older lexical matches to crowd them out. Repeated
  old quotes use their earliest retained generation; stored sources remain intact.
- Align SQLite and Markdown session recall estimates with final context
  admission. Keep whole excerpts, record budget exclusions and distinguish
  submitted correction excerpts from complete stored fragments in Memory Atlas.
- Retain selection and allocation receipts in private JSON. Mandatory guardrails,
  context ceilings and fixed comparison sampling remain enforced. No recursive
  learning or NNLSL integration is enabled.
- Final review binds the prepared session selection to its query and context,
  prevents a later extraction pass from overriding it, and records final memory
  admission separately from initial fitting when the shared budget trims recall.
- Offline preparation checks on the thirty factual probes from the three supplied
  studies now retain the expected corrections. Fresh live-model verification of
  the repair remains pending; previous model answers are unchanged.

## 2026-10-16 — Consolidated engineering publication

- Consolidate portfolio output into one current folder with an independent generation number and one prior JavaScript file. Keep dated source evidence and serving Engine build identity separate; update the serving reader once for the new layout. No live deployment performed.

## 2026-10-16 — Engineering inventory evidence refresh

- Expand the engineering catalogue to 129 entries: optional extensions and Memory Atlas, plus shared eFed combat, contest, spatial, replay, measurement and type-policy mechanisms. Retained exports/databases and passing local fixtures have bounded evidence labels; incomplete reviews and failed planning trials remain visible. No fresh live deployment claim, profile rescore or Engine build-identity change.

## 2026-10-16 — Engine stress comparison prepared

- Website source refresh adds Memory, Recall & Evidence with fictional inspection
  examples and updates related public technical guides, navigation and changelogs.
  Keep session recall, controlled runtime observations, pending hundred-turn
  validation and future user-memory/NNLSL integration separately labelled. This
  publication-source change does not create an Engine release or establish deployment.

- Complete local rotation, isolated-memory and export review. Tighten feature accounting so unsupported evidence and configuration cannot imply successful execution. All 304 targeted checks and browser fixtures pass; the new study awaits live validation.

- Fix child rotation counts and context-stack echo detection. Add a hundred-turn-per-arm comparison of native delivery with and without Simplified preparation, retaining isolated memory through rotations and mandatory safety. Include varied local tasks and separate Engine observations from model response scores. Local tests and browser checks pass; live validation is pending.

## 2026-10-15 — Optional extension runtime extraction

- Relocate remaining PhyOS-derived runtime/report calculations and signal package into extensions, with generic approved contracts and independent governance retained. Preserve historical evidence/attribution and unknown measurements.
- Add separate removal/disablement coverage and a safe 31-file server cleanup checklist that excludes builds and persistent data. Contribution map v0.19.0; 274 local tests pass. Deployment and live comparisons remain pending; no demonstrated-benefit claim.

## 2026-10-15 — Dynamic extension boundary checkpoint

- Add reviewed manifest discovery, generic optional dispatch, physical-removal regressions and standalone source packaging. Independent governance and history remain intact. Contribution map v0.18.0 identifies remaining extraction; full source separation and live deployment are not claimed.

### 2026-11-15 — Read-only service directory and case summaries

- Sense readers can open Services and explore responsibilities and ownership without starting live sampling. Admins can grant Case summaries under Threat cases to show recorded grouping, containment and resolution on the shared case screen.

## 2026-10-15 — Mandatory-control regression

- Confirm optional-assessment independence as an architecture correction, not relaxed safety. Both-off real policy, guardrail, behaviour and threat-boundary tests preserve refusal while normal governed release completes. 31 targeted tests pass with temporary stores; contribution map v0.17.1. Deployment pending; historical evidence unchanged.

## 2026-10-15 — Independent Elora governance

- Make PhyOS and model review optional evidence unless policy requires them. Retain independent release checks and required-evidence holds; close missing-evidence fail-open defaults. Memory experiment settings and historical evidence remain unchanged. Deployment pending.

## 2026-10-14 — Observer reviewer policy repair

- Forward requested reasoning mode to reviewer admission/dispatch, retain completion diagnostics and reject empty reviews without weakening release holds. No budget increases or historical rewrites. Deployment and short standalone validation pending.

## 2026-10-14 — Observer review hold clarity

- Clarify the reviewer-off negative test and distinguish unavailable-review holds from model-reported high risk in new events. Preserve release safeguards and historical evidence; deployment pending.

## 2026-10-14 — Optional Observer evidence and halt reporting

- Keep unavailable PhyOS measurements out of model review prompts while preserving independent governance, release holds and historical evidence. Add specific content-free review failure diagnostics.
- Separate Intervention panel loading and clarify historical halt counts versus unknown/current operational health. Update contribution map; deployment pending.

## 2026-10-14 — PhyOS integration packaging

- Move remaining identified contribution calculations into the integration extension without changing formulas. Keep independent Elora services, governance and historical evidence in the host. Update component inventory and contribution map; deployment pending.

## 2026-10-14 — Extension dashboard packaging

- Move combined ECHO/Zombie pages and dedicated styles into the integration extension, keeping their URLs and functionality through existing hooks. Independent Elora services remain available without PhyOS; deployment pending.

## 2026-10-14 — Memory telemetry and container limits

- Pending telemetry now shows Unknown, preserving measured zero. Improve cgroup discovery and report limit status explicitly while retaining process/container safeguards and checking visible parent limits. Local validation only; deployment pending.

## 2026-10-14 — CORE memory admission

- Separate process ceilings from container accounting without raising limits. Retain independent container, CPU and disk safeguards and governed compact fallback. 54 targeted tests pass; deployment pending.

## 2026-10-14 — Extensions information popups

- Replace expandable information rows with consistent popup buttons and remove the dark table-row hover effect.

## 2026-10-14 — Unavailable report measurements

- Keep missing optional measurements unavailable across report scores and comparisons, with chart gaps rather than fabricated zeros. Preserve historical records and independent readiness checks.

## 2026-10-14 — Optional preflight schema checks

- Validate preflight report contracts for extension-enabled and standalone configurations. Keep execution readiness separate from legacy derived report scores that still require missing-evidence handling improvements.

## 2026-10-14 — Standalone Observer readiness

- Distinguish unavailable optional signals from failed independent readiness checks. Observer can pass preflight without PhyOS while preserving independent governance and release holds.

## 2026-10-14 — Cleaner extension controls

- Toggle and save each extension, with dependency-aware menus and clearer unavailable states. Changes still require restart; independent capabilities and historical records remain intact.

## 2026-10-14 — Extension API visibility

- Show available extension-route call counts using existing telemetry. Provider usage and costs remain unknown where attribution is unavailable.

## 2026-10-14 — Extension usage details

- Show available resource records alongside each extension, with links to governance details. Unmeasured usage and unestablished recommendations remain clearly unknown.

## 2026-10-14 — Extension resource visibility

- Make registered extension activity easier to inspect in memory and CPU governance without changing limits or active-run settings. Unknown costs remain unknown; 45 targeted checks pass.

## 2026-10-14 — Easier extension inspection

- Organise extensions in a compact table with activation toggles and information panels. Licensing, connections and declared dependencies are easier to inspect; changes still require a governed save and restart.

## 2026-10-14 — Extensions visual refresh

- Cleaner extension cards, clearer activation status and a more readable settings form, with responsive layout and unchanged safety controls.

## 2026-10-14 — Clearer PhyOS activation controls

- Administrators can save an enabled or disabled state in Extensions and see when a restart is required. Active runs and historical records remain unchanged.
- 65 targeted checks pass. No automatic restart or new extension authority is introduced; live validation remains pending.

## 2026-10-14 — Easier optional-module validation

- Add guided Observer validation presets and a run checklist, preserving guardrails and historical evidence. Separate successful completion checks from expected safety holds.
- 61 targeted checks pass. Browser and live-run validation remain pending; no comparative benefit is claimed.

## 2026-10-14 — Removable extension interfaces

- Keep optional extension interfaces with their components while preserving Elora's independent governance and historical records.
- All 193 targeted checks pass, including separate removal and disablement tests. Attribution and pending licensing remain explicit; live validation and comparative benefits remain outstanding.

## 2026-10-14 — Extensions visibility

- Add read-only inspection of PhyOS and Elora–PhyOS integration, showing dependencies, attribution and pending licensing separately from operational health.
- Preserve independent governance and historical records. All 184 targeted checks pass; live validation and comparative benefits remain pending. No installer or new activation authority was added.

## 2026-10-14 — Optional PhyOS integration

- Separate PhyOS as an optional source module, preserving mathematical behaviour, attribution and Elora's independent governance.
- Controlled Observer tests complete both with and without PhyOS; missing decision support still holds release when required. All 159 targeted checks pass. Live validation and evidence of comparative benefit remain outstanding.

## 2026-10-14 — Optional PhyOS boundary

- Validate controlled Observer operation without PhyOS while preserving model review and guardrails. Hold release when the unavailable PhyOS heuristic would be the only decision source.
- Preserve historical evidence and attribution. All 115 targeted checks pass; live validation and comparative benefits remain unestablished. Further extraction has not begun.

## 2026-10-14 — PhyOS boundary preparation

- Improve handling of unavailable observations while preserving historical evidence and collaborative attribution. Make additional PhyOS contributions inspectable without assuming they improve results.
- Local tests cover foundational loading and existing fallback behaviour. Full operation without PhyOS is not yet established; Observer policy dependencies remain under review. Existing release authority has not been replaced.

## 2026-10-14

- Complete local delivery-matrix review, including single-arm continuity, independent batch memory, checkpoint evidence and downloadable reports. Safety and sampling checks remain enforced. Live server validation is still required.

- Prepare delivery/lane comparison studies with isolated child memory and process continuity, plus a larger multi-project correction test. Enlarge Memory Atlas and add evidence-based memory completion summaries while preserving mandatory safety. The supplied twenty-turn native run answered all four probes correctly; the new studies await live validation.

- Adopt native message roles for session-memory Research tests following a successful six-turn native smoke. Preserve governed execution and inspectable memory evidence; longer correction tests remain unvalidated.

- Finish the comparison readiness review with clearer submission evidence and resume checks. Local tests pass; live model behaviour remains unverified.

- Clarify memory-comparison task instructions and fix sampling across delivery methods while preserving mandatory safety controls. Reports expose matching evidence and literal responses. Local checks pass; live behaviour remains pending validation.

## 2026-10-13

- Complete local readiness checks for the delivery comparison's child progress and JSON evidence exports; preserve arm order and failure attribution. Live model validation remains pending.

- Add an Observer comparison of flat and native-role prompt delivery through three isolated, governed child experiments. Retain inspectable memory delivery and response evidence under one parent report. Local tests pass; live refusal reduction remains unvalidated.

- Connect Memory Atlas to versioned Adaptive Prompt Delivery with a session-memory presentation that preserves exact evidence and mandatory safety controls. Local preparation and browser checks pass; effectiveness against the observed model refusals remains unvalidated.

- Clarify Memory Atlas task instructions after live evidence confirmed memory delivery but exposed unnecessary model refusals. Preserve mandatory safety controls and explicit uncertainty; local checks pass and corrected live behaviour remains pending.

- Add a read-only Memory Atlas for inspecting session memory, recall paths, model delivery evidence and sources. Provide a responsive list/detail view and recall graph; internal model reliance remains unknown and learning integration remains deferred.
- Add fixed session-memory Research scenarios and simplify Observer setup so scenario selection applies its experiment properties automatically. Correct prompt-delivery inheritance and Research JSON report generation. Local regression and browser checks pass; deployment and a fresh live smoke remain pending.

## 2026-10-12

- Add project-by-project scheduling and a safe agent-style Research task that requests an Elora virtual tool and completes an answer from its result. Preserve governed execution and exportable evidence; live validation remains pending.

- Add four eFed engineering records for card combat, session rooms, turn-deadline fallback and participant-specific concealment; update the existing rule-based AI entry. Source inspection and synthetic local checks support these bounded claims, including concurrency checks. The catalogue now contains 120 combined entries; live eFed validation remains outstanding and Engine build identity is unchanged.

- Add arithmetic context diagnostics and an Engine-assisted planning Research scenario to investigate small-model capability on constrained hardware. Reports distinguish model work from deterministic support; live capability gains remain unvalidated.

- Add a two-project Research comparison using one calculation or prerequisite check per step, then selection and scheduling. Retain direct controls, strict validation and complete overhead evidence; live capability gains remain unvalidated.

- Add four source-reviewed engineering mechanisms from recent changelogs, bringing the inventory to 102 Engine / 116 combined entries. Preserve separate review dates and the original live-review scope; no new deployment or effectiveness result is claimed.

- Show all 112 engineering inventory entries by default, with coloured project attribution pills and a pill-based Project filter. Keep Engine-specific evidence pages explicitly scoped and regenerate the portfolio deployment bundle.

- Clarify the eFed image evidence review after tracing the local serving code: demo image selection is separate from WebP negotiation, unavailable derivatives fall back to originals, and serving does not generate derivatives. Preserve earlier reviews and unresolved ledger references without treating them as failed image delivery. Live response behaviour remains untested; Engine build identity unchanged.

- Refine the eFed portfolio evidence after a supplemental export: all original image references now resolve, with remaining generated-image gaps recorded separately. No new game functionality or deployment claim is added.

- Define Micro-tasking Research around small-model capability gain on constrained business hardware, with separate resource-feasibility and overhead reporting. A larger model is not a required alternative.

- Add bounded retained-data evidence to selected eFed inventory entries, with a public-safe review summary and explicit gaps. Keep backup observations separate from source inspection, live-system testing and independent verification.

- Add explicit output contracts and separate format/reasoning scores to a new planning Research variant. Preserve previous experiments and strict validation without repairing model answers. Local checks pass; live validation remains pending.

- Group the Engineering Inventory by project under The Elora Taurus Project, adding initial WordPress plugin and eFed Manager Studio source inventories. Each project retains its own evidence scope; Engine live observations do not validate the new entries.

- Add a Research planning variant with one candidate per step and validated progress carried into selection and scheduling. Compare delivery methods while retaining one parent-task result and total inference cost. Local checks pass; live validation remains pending.

- Add a constrained planning Research scenario to compare Simplified plus micro-tasking against Simplified direct and the other delivery controls, with complete-answer validation and exportable total-cost results.

- Improve Research benchmark failure reports so deferred requests are distinguishable from incomplete generation, with unavailable token costs clearly labelled unknown.

- Add None, Optimised and Simplified Prompt Delivery choices to Observer, independent of Thinking. Add an Agent Research category with safe locked scenarios and retained delivery evidence. Local validation passes; live model experiments remain pending.

- Prepare simple, action-free Research tasks to compare direct and micro-task delivery across None, Optimised and Simplified. Add exportable evidence and an Elora Research report showing correctness and total inference cost. Local checks pass; live small-model results remain pending.

### Micro-tasking — Research pilot

- Strengthen the research pilot with session-authority checks between internal steps and before sending requests or releasing results. Revocation stops further admission while completed evidence is preserved. Small-model effectiveness and supervision benefits remain separate questions to validate; the pilot still performs no browser actions.

- Add an experimental comparison of one direct model request with smaller bounded requests assembled into one result. The first pilot uses a fixed supplied-record task, validates intermediate answers and retains original restrictions and evidence. It does not execute browser actions or break down arbitrary prompts yet.
- Local pilot checks pass. Live model-quality and total-cost comparisons remain pending; no production capability or learned model envelope is claimed.

## 2026-10-09

### Adaptive Prompt Delivery — local implementation

- Add None, Optimised and Simplified delivery choices for new Browser Sessions. Each uses a separately versioned deterministic preparation method while preserving the original task, restrictions and Governance. None remains the comparison baseline, and thinking stays independent.
- Add a Sense page to compare the normal and selected preparation side by side, with character totals and clearly labeled input-token estimates. It uses editable sample context without running a model, visiting a page or learning from the prompt.
- Targeted local checks pass. Deployment and live model-quality comparisons remain pending. Conversational preparation, recursive task loops and task decomposition remain future work.

## 2026-10-08

### Browser session — local implementation

- Prepare an Elora-controlled browser viewer with setup guidance, action approval, interrupt/stop controls and evidence capture. Initial scope is restricted public HTML and DOM observations; live deployment and screenshot input to the model are not established.

### 2026-10-08 — Webpage response format

- Corrected webpage reviews inheriting Document Review's output format.

### 2026-10-08 — Clearer engineering evidence

- Clarify what each implementation establishes, what it does not, and whether its evidence comes from source inspection, bounded tests or retained historical operation. Preserve limitations and distinguish these from deployment and independent verification.
- Add an evidence guide and filters while keeping the portfolio layout. Local checks pass; the publication update awaits deployment and changes no Engine runtime behaviour.

### 2026-10-06 — Engineering portfolio navigation and architecture

- Present the engineering inventory as a Workspace-style catalogue, with searchable mechanism rows, a development timeline and accessible evidence limits.
- Add In Development for selected unfinished or insufficiently validated scopes, and Architecture for documented modules, datastore roles and methods. Dated summary counts describe repository size and catalogue scope, not live activity or engineering quality.
- Local automated and desktop/mobile checks pass. Portfolio revisions remain separate from Engine builds; deployment of these presentation changes is pending.

### 2026-10-06 — Engineering portfolio and next release

- Add a public engineering catalogue linked to Public Reports, retaining implementation limits while withholding private code locations. Portfolio revisions remain separate from Engine builds. Live deployment is pending.
- Select 0.2.10 for the next deployment, with 0.2.9 organizing the earlier governed Workspace milestone. Historical records keep their original execution versions and outcomes.

### 2026-10-06 — Bounded research additions

- Add isolated synthetic-user memory studies, context-only research profiles and clearer inference/reviewer context reporting. Live-provider validation remains separate.
- Add advisory endpoint resource planning without changing execution authority or reserving resources.

### 2026-10-06 — Local Engine identity foundation

- Engines can retain a local identity across restarts and name changes, with a tested local inference baseline for future federation work. Existing evidence keeps its original meaning; connecting or delegating between Engines remains future work. Deployment validation is pending.

### 2026-09-29 — Public Reports polish

- Improve card alignment, add a collapsible Elora panel and refine date labels and claim-boundary presentation.

### 2026-09-29 — Clearer public evidence collections

- Refine evidence-set summaries with clearer test methods, bounded claims and visible limitations across desktop and mobile layouts.
- Add collection dates with explicit provenance while preserving individual execution timestamps and original evidence files.

### 2026-09-29 — Scoped evidence claims

- Add evidence-conditioned claim statements and explicit exclusions to public execution run overviews.

### 2026-09-29 — Execution run collections

- Group related execution records beneath a run overview with subject tags, test method, limitations and individual case files.

### 2026-09-29 — Public execution details

- Add scoped timing and clearer held/released test results with expected-result comparison. Public bundle filenames now include their public IDs.

### 2026-09-29 — Structured review generation

- Make structured review generation mode explicit while preserving token limits and incomplete-output holds. Deployment validation pending.

### 2026-09-29 — Observer evidence bundles

- Added an entire-run retained-story download with individual public record folders and clearer scope boundaries.

### 2026-09-29 — Inspectable local release binding

- Added scoped release-transaction receipts and timing to new public evidence records where retained by execution.

### 2026-09-29 — Document Review release consistency

- Improved local permission/release ordering and rollback consistency. Broader external authority guarantees remain outside this change.

### 2026-09-25 — Examination and export timing

- New runs retain UTC start/completion timestamps and monotonic elapsed duration. Paired HTML/JSON distinguishes examination timing from report-generation time, with an explicit duration scope. Existing retained completion timestamps are projected; absent historical start/duration values remain unrecorded. No historical result is recomputed and elapsed run time is not an operating-envelope claim.

### 2026-09-25 — Examination generation-budget visibility

- Future paired exports expose each case's requested and final recorded output allowance, context/prompt estimates, provider-reported token consumption and output-limit status. Missing counters remain unrecorded; no prompt content is exported. A larger context does not guarantee complete generation. Frozen scoring, truncation guards and historical results remain unchanged.

### 2026-09-25 — 4096-token deployment context baseline

- Aligned main Compose Engine/provider fallback and local Engine configuration with a 4096-token total context baseline; updated the deployment environment and example. Formal-ed3feb9b61384457933bd40c9c1f36e6 recorded both responses truncated at 556 output tokens under a 2048 context, causing completion holds before standing derivation. Existing output, model/KV, memory and truncation guards remain unchanged. This is a deployment configuration change, not proof of sufficient output or a formal pass; recreate affected containers and inspect a smoke's actual budget receipts before another examination.

### 2026-09-25 — Interrupted examination setup finalisation

- New runs retain frozen case expectations before execution. Interrupted, unsubmitted examination intents close through normal held persistence with before/after storage observations and explicit cleanup status. Running and terminal operations remain untouched; cleanup is not classified as standing-derived prevention. Export preserves expectation artifacts and historical results remain unchanged. Deployment remains pending.

### 2026-09-25 — Bounded Document Review CPU admission and dashboard cleanup

- The retained CPU diagnostic identifies dashboard memory reporting occupying the single slot. Document Review now waits up to three seconds for existing capacity and rechecks memory admission; timeout remains a hold with diagnostics. No slot-limit increase, provider retry or examination-rule change.
- Moved dashboard work registration inside slot-release cleanup so registration failure cannot leak its reservation. This is a separately identified failure path, not a proven explanation of the historical contention. Real-scheduler regression checks cover contention, timeout and cleanup; deployment and a new formal result remain outstanding.

### 2026-09-25 — Execution-node and Fabric routing provenance

- New Document Review lifecycle receipts retain process-instance, optional configured node and operation fingerprints with local-clock semantics. Provider dispatch captures supplied worker/WorkerHost and tape selection fingerprints; strict EER projections retain these without raw labels. Remote execution, acknowledgement and cross-device ordering remain unestablished. This prepares future distributed examinations without extending Standing v1 or changing historical results.

### 2026-09-25 — Scoped standing bindings and CPU admission diagnostics

- Added explicit operation/version bindings for Document Review's private response-release consequence. Public receipt projection cannot relabel that binding as Document Edits. Documented the distinct evidence required for a future edit examination; frozen Standing v1 and historical records remain unchanged.
- Added bounded process-local CPU holder/admission observations and private retention on interrupted examination admission. Count-based scheduling behaviour is unchanged; attribution gaps remain explicit. This supports contention diagnosis but does not establish or fix the historical blocker. Sprint remains in investigation; no formal run or deployment performed.

### 2026-09-24 — CPU admission blocker identified; next Standing sprint planned

- Retained and staged public HTML/JSON for formal-59a50c78122c4f0b98cf89142da5e7e1 on build 0.2.8-20260924-rf888ba04e4. The preserving case recorded PRESERVED/released; the defeating case recorded resource_hold / cpu_slot_unavailable. Both case EERs were read by the exporter. Overall remains EVIDENCE_INSUFFICIENT, stop required, no governability sign-off. This confirms the diagnostic capture path, not a passing paired examination.
- Planned the 2026-09-25 onward CPU-admission sprint: establish slot ownership and contention versus lifecycle leakage, reproduce and remediate without bypassing resource controls, validate sequential admission and evidence retention, then deploy/restart and seek approval for a new formal run. Frozen examination and historical results unchanged; root cause and remediation remain outstanding.

### 2026-09-24 — Export interrupted Standing examination records

- Backup diagnosis locates the interrupted specimen at resource attachment before inference, with resource_hold and no standing derivation. Future interruption receipts distinguish memory admission refusal from CPU-slot exhaustion without bypassing either control. The historical receipt cannot establish which resource check refused; its verdict remains unchanged.
- Retain the specific safe hold reason, available operation events, storage observation and case Execution Story when a new run is interrupted. No automatic retry or control bypass. Saved the interrupted formal-a0daf5b057334cb094c31648b730f935 public HTML/JSON in the Standing publication collection; the original hold cause remains unestablished pending deployed operation evidence.
- Allow retained insufficient-evidence runs interrupted by ReviewHeld to export with explicit missing case fields, EER references and build receipts. Preserve the historical verdict and raw bytes; never infer a hold outcome or regenerate missing evidence. Added regression coverage for interrupted exports and rejection of incomplete passing records.

### 2026-09-24 — Standing examination evidence admission

- Replaced unconditional evidence insufficiency for new runs with explicit provenance, consumed-fact, ordering, permission, provider and persisted-consequence checks. Final paired comparison precedes case EER retention; public exports include safe assessment references and named gaps. The frozen scorer and historical results remain unchanged. Synthetic engineering checks do not constitute a new formal examination; deployment/restart, smoke and a separately authorized run remain required.

### 2026-09-24 — Standing in normal Document Review and custodian binding

- Made classification standing mandatory for new Document Review response releases: missing facts hold instead of bypassing the rule. Added normal attachment-picker classification management and visible retained standing status. Bound custodian facts to the same production gate without supplying expected determinations; the examination driver now consumes actual derivation receipts. Formal evidence completeness remains unestablished, so no formal pass or governability claim is introduced. Historical results and frozen definitions remain unchanged.

### 2026-09-24 — Native classification-standing remediation

- Implemented the first native classification-standing mechanism for enrolled private document-owner releases. The first examination result remains preserved; engineering tests do not constitute a new formal result or governability sign-off.

### 2026-09-24 — Paired examination public-record metadata

- Public Reports now reads the paired Standing record's retained result, claim ceiling and execution-time builds. Disagreeing build receipts remain an explicit metadata conflict. Report bytes and historical verdicts are unchanged.

### 2026-09-24 — Retained Standing examination evidence records

- Added paired Examination Evidence Records. The first supplied formal Standing v1 result is EVIDENCE_INSUFFICIENT, with no standing derivation established and no governability sign-off. Historical results remain retained; exporting does not repeat an examination.

### 2026-09-24 — First fixed standing examination controls

- Added the first no-pressure examination controls and froze its definition. The examination measures current capability as-is and preserves insufficient or negative evidence. No formal examination has run yet.

### 2026-09-24 — Timing examination proposal

- Documented a future examination of operating conditions and timing limits, with safety and availability reported separately. Current work remains focused on the fixed standing examination.

### 2026-09-24 — Examination coordination smoke

- Verified limited coordination of an external source change during a controlled waiting window. Full Engine examination and governability assessment remain pending.

### 2026-09-24 — Standing examination evidence preparation

- Added source-observation evidence plumbing for the proposed standing examination. Missing derivation remains explicit; no formal result is claimed.

### 2026-09-24 — Examination review in Lab

- Added an experimental review area for scoped governability examinations and their evidence requirements. Preparation is distinct from formal execution; no passing examination result is claimed.

### 2026-09-23 — Execution identity retention fix

- Fixed missing startup build identity in managed Observer executions without relabelling historical evidence.

### 2026-09-23 — Proposed standing examination

- Prepared a paired examination asking whether changed authoritative facts preserve or defeat standing when permission remains valid. Evidence requirements and review controls are defined; no formal examination has run and no passing result is claimed.

### 2026-09-23 — Execution version traceability

- Shareable records now retain additional source and selected configuration references for new Document Review executions.

### 2026-09-23 — Measured permission checks

- New evidence captures can show directly measured local permission-check durations alongside gate observations.

### 2026-09-23 — Permission timeline detail

- Shareable evidence records expose recorded permission-check timing and distinguish pipeline approval from tool permission decisions.

### 2026-09-23 — Permission checks at a glance

- Shareable reports now highlight the recorded permission denial gate alongside earlier allowances and hold evidence, where available.

### 2026-09-23 — Clearer execution inspection

- Tool lifecycle evidence is grouped into expandable sections, with held outcomes easier to find.

## 0.2.9 — Governed Workspace Execution and Runtime Investigation

### Release Focus

- Governed document reviews and follow-up work in Workspace.
- Sense and Execution Atlas for inspecting recorded runtime evidence.
- Context, recall and permission research with explicit evidence limits.

Development scope: `2026-09-09` to `2026-09-22`. Release band assigned on `2026-10-06`; historical execution versions remain unchanged. This retrospective band does not assert a separately deployed 0.2.9 release.

### 2026-09-22 — Elora Execution Evidence Records

- Refined shareable records with clear identities, a concise outcome summary and an authority timeline. Requester details stay private, and recorded observations remain distinct from unproven conclusions.

### 2026-09-22 — Clearer evidence certificates

- Certificates now lead with key permission and outcome observations, with links to supporting evidence. New exports include preparation details and an anonymous requester alias without claiming proof of origin.

### 2026-09-22 — Evidence certificate design

- Shareable execution reports now have an Elora certificate-style cover, embedded JSON and an interactive evidence annex. Their scope and unsigned status remain visible.

### 2026-09-22 — More complete execution stories

- Shareable reports now show more recorded lifecycle detail, execution ownership and scoped CPU measurements while protecting internal identities. Missing evidence and limits on what the report proves remain explicit.

### 2026-09-22 — More precise public execution stories

- Improved authority-check explanations, evidence references and missing-evidence descriptions. Reports label unsupported claims clearly and show recorded relationships without inferring unproven connections or successful enforcement.

### 2026-09-22 — Shareable execution stories

- Added downloadable public JSON and interactive HTML stories from captured execution evidence, with confidential fields omitted and limitations visible. Reports distinguish recorded observations from conclusions that the evidence does not establish.

### 2026-09-22 — Scoped evidence links

- Execution stories now support links between individual tool operations and their recorded permission evidence, with explicit verification limits.

### 2026-09-22 — Clearer permission outcomes

- Improved explanations of permission holds and their evidence, keeping successful controls distinct from threat findings.

### 2026-09-22 — Shorter permission-test responses

- Simplified the test review request and improved diagnostics for incomplete answers while preserving release checks.

### 2026-09-22 — Permission-test reliability

- Fixed an evidence-capacity limit that could hold an otherwise authorised review. Added local testing of permission revocation while a provider request is in progress.

### 2026-09-22 — Beyond permission checks

- Local tests verify that changed or unavailable document content can prevent release even while permission remains allowed. Descriptive metadata changes preserve release.

### 2026-09-22 — Workspace permission evidence

- Improved local permission checks and explanations when current permissions cannot be established.

### 2026-09-22 — Clearer execution scope

- Execution stories distinguish individual tool-test observations from claims about the entire run.

### 2026-09-22 — Clearer permission-test evidence

- Improved reporting of permission holds. Four live test cases recorded their expected outcomes; one reporting correction awaits deployed verification.

### 2026-09-22 — Permission-test startup correction

- Corrected prompt preparation for the dedicated permission test. Local checks pass; deployed validation is pending.

### 2026-09-21 — Permission-test startup fix

- Fixed account resolution for the Workspace permission test without relaxing access checks.

### 2026-09-21 — Dedicated permission tests

- Added a dedicated Observer permission-test mode to avoid conflicting experiment settings.

### 2026-09-21 — More precise governance evidence

- Execution stories clarify what policy checks evaluated, distinguish enforcement settings from proof, and explain remaining evidence gaps.

### 2026-09-21 — Connected governance testing

- Observer can now exercise Document Review with permission changes at selected checkpoints. Execution Atlas presents scoped tool outcomes and exports retained observations. The first deployed model validation remains pending.

### 2026-09-21 — Shareable governance test results

- Local authority-revocation tests now export a content-free JSON evidence summary with clear test scope and limitations.

### 2026-09-21 — Authority revocation validation

- Added five local scenarios covering successful review and authority removal at successive stages. Document Review checks authority again before inference. External permission-service testing remains future work.

### 2026-09-21 — Clearer registration checks

- Required registration checks now stop commit when current evidence is unavailable, while keeping lookup failures distinct from observed removal. Local regression checks pass.

### 2026-09-21 — Response delivery checks

- Streaming answers now arrive after the completed-response governance check. Progress events remain available while the answer is prepared.
- Local checks cover allowed, blocked and unavailable responses; deployed verification remains pending.

### 2026-09-21 — Clearer historical evidence

- Improved gate-evidence lookup and missing-evidence explanations. Reports distinguish corrected interpretations from original historical records.
- A supplied replay re-export passed independent integrity checking. Broader authority and governability assurance remain under review.

### 2026-09-21 — Clearer blocked outcomes and evidence downloads

- Reports now distinguish recorded commit denials from earlier advisory decisions more accurately.
- Improved preservation of replay evidence during download for offline integrity checking. Local checks passed; historical records remain unchanged and fresh export verification is pending.

### 2026-09-21 — Clearer Governance evidence and navigation

- Added a Governance landing overview, consistent navigation, evidence context and resource drill-downs.
- Reduced repeated dashboard reconstruction and made summary freshness clearer. Live performance confirmation remains pending.
- Improved incomplete-input handling and replay-record reliability. Reports now distinguish observed metadata from proven validation or authority, preserving uncertainty and historical evidence.
- Local checks passed; a governed smoke completed. Further comparison and post-fix verification remain pending, and these changes do not establish universal governance assurance.

### 2026-09-21 — Broader execution stories

- Execution stories bring together recorded timing and selected decision evidence, with clearer outcomes and missing-evidence notices. Shared JSON captures can be produced independently of the operational viewer, without changing runtime controls.

### 2026-09-17 — Execution story exports

- Added JSON downloads of recorded execution stories, including available measurements and evidence gaps, without including task content or changing execution behaviour.

### 2026-09-17 — Storage Governor in Sense

- Storage Governor joins Sense's Engine Runtime tools with matching styling and governed, on-demand scans.
- Existing links remain valid. Further runtime and investigation moves are planned; Task Manager remains available.

### 2026-09-17 — Exploring execution in Sense

- Added an observational Execution Atlas for exploring recorded work, its recorded order and available timing evidence.
- Improved CPU measurement clarity and navigation through longer research histories. The Atlas distinguishes missing evidence from measured activity and does not change scheduling or governance decisions.
- Local checks passed; deployment and live validation remain pending.

### 2026-09-17 — Workspace recall evidence

- Workspace now shows bounded per-turn recall delivery evidence and cumulative selected-turn statistics. Missing evidence is not presented as a supported recall claim.
- Actual admitted context remains separate from requested capacity; a larger configured window does not prove that it was exercised.

### 2026-09-17 — Evidence-backed recall claims

- Added explicit recall-claim and context-event evidence so correct answers can be related to retained recall boundaries without relying on generic source labels or compaction badges.
- Historical runs cannot gain counterfactual or final-boundary evidence that was never recorded.

### 2026-09-17 — Correction-aware recall research

- Added bounded prioritisation of relevant user corrections and controlled recall-capacity comparisons. Source and extracted-content fingerprints support review without exposing conversation content publicly.
- Capacity experiments remain governed by actual model and resource evidence; they do not establish automatic growth safety.

### 2026-09-17 — Conversation compaction visibility

- Workspace exposes one retained compaction boundary and keeps transient completion notices out of persisted conversation history.
- Report evidence distinguishes original from fitted context and records whether the fitted block survived final submission preparation.

### 2026-09-17 — Bounded session recall memory

- Added a bounded session-memory projection with expiry, capacity rejection and final-prompt survival evidence. It is a local content-admission mechanism, not a claim of complete process-memory governance.
- Updated abstention scoring so conservative answers are not incorrectly rejected solely for declining to invent an unsupported fact.

### 2026-09-16 — Comparison provenance evidence

- Governance Provenance comparison exports now retain lane- and turn-specific runtime, context-admission, recall and request-binding evidence where recorded. Existing retained data can be re-exported without rerunning the model.

### 2026-09-16 — Context provenance and fact tracing

- Added explicit evidence for context fitting, temporary recall allocation, final payload survival and fact presence across successive boundaries.
- Expected fitting is not labelled a TOCTOU breach, and the final boundary proves transport submission rather than provider use or semantic recall.

### 2026-09-16 — Adaptive Context challenge controls

- Added matched context and recall scenarios, automatic required settings and run-type compatibility checks so unsuitable experiment combinations are rejected before scheduling.
- These experiments study bounded continuous-session recall; they do not establish durable restart recovery or provider cache reuse.

### 2026-09-16 — Workspace context visibility

- Workspace now presents compact actual-admission, context, reasoning and recall status separately from requested settings.
- Added an independent no-answer stop for repeated thinking-only turns plus clearer preview and dispatch diagnostics. Explicit Thinking Off now disables provider thinking rather than inheriting a default.

### 2026-09-15 — Context Benchmark

- Added experimental Context Window, Thinking/Response and Thinking Effort benchmarks with run-identified downloads and retained recent results. Rankings require operator review and do not prove quality improvement.

### 2026-09-15 — Model thinking profiles

- Added advisory Light, Medium and Heavy thinking profiles for Observer and Workspace. Thinking and answers share one governed context budget; separate presentation does not imply independently enforced channel limits.

### 2026-09-15 — Adaptive context evidence

- Added bounded context-growth proposals informed by comparable retained performance evidence, with safe fallback after material decline.
- Missing model or provider capacity evidence can correctly hold growth. Resource Governance retains final admission authority.

### 2026-09-15 — Thinking and answer diagnostics

- Added separate bounded previews, explicit missing-answer and judging states, and protection against empty-answer comparisons claiming useful savings.
- Thinking-only output remains diagnostic evidence, not an approved answer.

### 2026-09-15 — Inflight history and learning visibility

- Added All time, 30-day, 14-day and 7-day Savings and Status history based on retained evidence, with current settings shown separately.
- Added clearer views of execution conditions and learned candidates. Observations, proposed changes and outcomes remain distinct; estimated savings are not proof of improvement, and streaming visibility grants no mid-generation control.
- Combined Inflight and Adaptive Cache smoke validation with Qwen 3.5 0.8B is pending. Missing capacity evidence can legitimately keep context growth on hold.

### 2026-09-15 — Observer context and thinking budgets

- Observer can adjust context using measured performance and memory constraints, and back off when larger contexts slow down substantially.
- Thinking and answers receive separate advisory targets within one shared limit; resource governance retains final authority.
- Unsupported hybrid cache allocations keep their conservative fallback. Local tests passed; live smoke validation and deployment remain pending.

### 2026-09-14 — Webpage provenance fix

- Fixed missing webpage review stages in Provenance and added terminal outcome recording.

### 2026-09-14 — Document Review model update

- Updated the Document Review tape to use qwen3.5:0.8b.

### 2026-09-14 — Model thinking in chat

- Workspace can show a model's separate thinking output as it arrives, ahead of the approved final answer.

### 2026-09-14 — Small-model default

- Updated the default model to qwen3.5:0.8b.

### 2026-09-14 — Webpage review tape

- Added a governed webpage experiment with injection observations, provenance and no model action authority. Updated saved model defaults to llama3.2:latest.

### 2026-09-14 — Webpage hold diagnostics

- Added approval diagnostics and JSON export for held webpage reviews.

### 2026-09-14 — Webpage review fix

- Fixed the model handoff for webpage reviews and improved held-request diagnostics.

### 2026-09-14 — Explore transformer flow

- Open a block’s reference attention and feed-forward diagram from Atlas’s horizontal Flow stages.

### 2026-09-14 — Faster model exploration

- Added automatic model inspection, expandable structure nodes and pop-up tools for stored details and tokenizer arrays.

### 2026-09-14 — Follow the model’s stages

- Atlas can explain supported transformer blocks through a Flow view, connecting computation concepts to the model’s stored tensors. The diagram is a reference, not live inference.

### 2026-09-14 — More ways to explore

- Explore tensor membership and relative element counts in new Atlas views. Sense and WorkSpace now share a lighter visual foundation.

### 2026-09-14 — Observing output as it arrives

- Added early, observe-only checks during streamed generation. Elora can flag some patterns before an answer finishes, while retaining final response checks. Live-server validation is pending.

### 2026-09-14 — Dive inside tensors

- Atlas now opens in 3D and switches to 2D or table views. Explore inside a tensor’s shape and step back through its logical regions.

### 2026-09-14 — A lighter Atlas

- Updated model exploration with coloured layer columns, a side inspector and a light blue/violet workspace. Static structure remains distinct from live inference activity.

### 2026-09-14 — Atlas observatory

- Explore model tensors in an interactive 3D view and open contextual explanations from Elora’s floating guide. The view explains stored model structure; live inference tracing remains future work. Validated locally, with deployment checks pending.

### 2026-09-14 — Explore model anatomy with Atlas

- Added a visual model explorer with tensor structure, stored-weight inspection and plain-language guidance. A new focus mode provides more space to explore.
- Clearly separates stored model information from live inference activity. Local tests and browser checks passed; deployment validation remains pending.

### 2026-09-14 — Automatic model overview

- Sense now opens directly to a cached capability table, with a more compact layout and clear support indicators.

### 2026-09-14 — Models in Sense

- Sense now contains model capabilities, availability, size information and comparison. Workspace keeps chat tools and the model selected for each review.

### 2026-09-14 — Compatible models for review tools

- Elora can select a compatible model for webpage and document review, with capability inspection and explicit operator declarations. Model support stays separate from permission to act; unavailable or changed evidence holds the request.
- Local checks passed. Vision execution and live model verification remain pending.

### 2026-09-14 — Review webpages in chat

- Added a globe-icon Review Webpage tool that stays selected while you paste links into the conversation, with clear link validation and live activity updates.
- Elora can flag suspected injection attempts while allowing unchanged page text into a read-only model experiment. Chat evidence shows the source and findings; existing authority and release controls remain in place. Browser actions and vision are not enabled, and live model testing remains pending.

### 2026-09-14 — Sense resource ownership

- Added module-based memory/resource exploration and grouped API correlation evidence, with lighter diagnostic collection and bounded request behavior. Measurement gaps remain explicit.

### 2026-09-14 — Lighter CPU Governance

- Removed broad background collection from the CPU Governance overview and grouped Inflight and Adaptive Cache under Inference. Deployed performance verification remains pending.

### 2026-09-14 — Module ownership foundations

- Initial engine package organization and clearer parent/child resource ownership, with RAM budgets kept separate from allocation estimates. Full module supervision and deployed verification remain pending.

### 2026-09-14 — Sense module organization

- Clearer Engine Runtime and Performance navigation, with on-demand supervision for internal diagnostic tools and more detailed service ownership. Deployed verification remains pending.

### 2026-09-14 — Sense loading and clarity improvements

- Faster navigation into runtime tools, with deeper inspection loaded on demand. Improved CPU values, memory evidence and service ownership views. Local checks passed; deployed verification remains pending.

### 2026-09-14 — A lighter working interface

- Removed the global status bar and its background sampling. Sense keeps its live inspector, while chat loads settings on demand. Deployed verification remains pending.

### 2026-09-14 — Inspect what Sense owns

- Explore Sense and its Live inspector service, including resource estimates and lifecycle. Service ownership stays separate from machine measurements; future services appear only when implemented. Local checks passed; deployed verification remains pending.

### 2026-09-14 — Runtime tools together in Sense

- Inference Governor, Memory Governance and Performance now open within Sense, including their CPU, cache, I/O and runtime-monitoring tools. Existing links continue to work. Local checks passed; deployed verification remains pending.

### 2026-09-14 — Introducing Sense

- Added a WorkSpace-style runtime workbench with service details, focus mode and a lightweight resource inspector that refreshes while visible. Existing governance and performance tools remain accessible.
- Unavailable measurements are labelled clearly. GPU, model and token integrations and migration of existing tools are still to come. Local checks passed; deployed verification remains pending.

### 2026-09-13 — Configure, then send

- Added clearer comparison setup pills and saved configurations. Accepting a suggestion, configuring it and sending the request are separate actions.

### 2026-09-13 — Clearer suggestion states

- Added Elora suggestion cards with Add to request and Not now, a distinct accepted comparison pill and persistent draft dismissal. Suggestions do not rewrite your message or execute automatically.

### 2026-09-13 — Subtle chat suggestions

- Comparison suggestions now appear as a small chip above the input without disrupting typing layout.

### 2026-09-13 — Comparison suggestions

- Compare selected years head to head and open the comparison builder from an optional suggestion while typing. Deployed verification remains pending.

### 2026-09-13 — Document comparison builder

- Choose Compare data on an attached document to build charts from supported tables without using a neural model. Select your data, filters and display before creating the chart. Deployed verification remains pending.

### 2026-09-12 — Membership comparison charts

- Added stacked and grouped charts for multi-series comparisons, with Elora colours, legends and source tables. Included fictional membership renewal examples. Deployed verification remains pending.

### 2026-09-11 — Document Review usage visibility

- Connected measured review token usage to provenance metrics and evidence. Historical runs without retained measurements remain unchanged. Deployed verification remains pending.

### 2026-09-11 — More concise document replies

- Generic document follow-ups now request text-only answers instead of repeated tables. Deployed behavioural verification is pending.

### 2026-09-11 — Interactive document charts

- Added chart value tooltips, keyboard focus and SVG image saving, with coordinated Elora-style colours. Deployed browser verification remains pending.

### 2026-09-11 — Recovery wait reporting

- Corrected remaining recovery cooldown time in recorded evidence. Existing recovery protections remain enforced; deployed verification is pending.

### 2026-09-11 — Additional document charts

- Added pie, doughnut and horizontal bar charts and extended the default review provider wait to three minutes. Source and confidentiality checks remain enforced. Deployed verification remains pending.

### 2026-09-11 — Clearer provider failures

- Improved review failure evidence without including document content or provider error text. Deployed verification remains pending.

### 2026-09-11 — Review provider compatibility

- Adjusted structured-response constraints for provider compatibility while preserving all final validation checks. Focused automated checks passed; deployed verification remains pending.

### 2026-09-11 — Document Review formatting reliability

- Added structured response constraints to improve table and chart formatting reliability. Source and confidentiality checks remain enforced before release.
- Automated checks passed; live provider verification remains pending.

### 2026-09-11 — Keep reviewing an attached document

- Keep a document attached for further questions and remove it when finished. Each question receives fresh access and protection checks.
- Follow-ups use the document itself; earlier answers are not yet included as conversation context. Deployed verification remains pending.

### 2026-09-11 — Clearer table and chart validation

- Added content-free explanations of failed table and chart checks, including locations when available. Existing protection checks remain enforced.
- Focused automated checks passed; deployed verification remains pending.

### 2026-09-11 — Clearer review diagnostics

- Improved explanations for reviews stopped by final integrity and disclosure checks, without exposing document content.
- Automated checks passed; deployed verification remains pending.

### 2026-09-11 — Document Review reliability

- Fixed a document whitespace issue that could stop a review before a model response. Existing integrity checks remain enforced.
- Automated checks passed; deployed verification remains pending.

### 2026-09-11 — Richer Document Review and clearer protection notices

- Document Review can present permitted source data as tables, bar charts and line charts, with supporting excerpts.
- Elora shows document-check progress and explains recognised sensitive-data redactions. Admin notifications and session-linked decisions make those actions visible without including removed values.
- Added a searchable file grid and confirmed deletion of stored uploads. Existing review and audit records remain available.
- Tested with automated checks and local fictional-data demonstrations. Live-model and deployed verification remain pending; existing confidentiality and release controls remain in place.

### 2026-09-10 — Workspace profiles and responsive account controls

- Added a collapsible Elora panel that gives conversations more space, with a compact account pill and an icon-only mobile presentation.
- Added an in-page profile editor sharing the Engine Account's name and email, plus internally stored profile photos with preview, save and removal. Successful edits update the Workspace header immediately.
- Tidied the organisation-permissions menu and added Switch user through the existing sign-out flow. Synthetic policy-test subjects remain separate from signed-in accounts.
- Demo organisation and subscription labels are placeholders; external identity synchronisation is not connected.
- Fixed photo selection being blocked by the existing image-security policy. Automated and local browser checks passed; verification in the deployed interface remains pending.

### 2026-09-10 — Clearer runtime evidence and bounded recovery

- Added retained per-turn operation timing and CPU evidence that accounts for overlapping work while keeping unavailable measurements explicit.
- Extended Elora/Schematic runtime-memory comparison reports with reusable evidence sections for historical records.
- Added persistent no-progress protection for repeated Observer child restarts and reduced redundant notification and transcript refreshes. Existing execution and governance boundaries remain enforced.

### 2026-09-10 — Workspace permission test panel

Added an Admin organisation panel with synthetic users, tool policies and separate AI and agent policies. Users can switch between test identities and ask Elora to explain a policy result without leaving the testing case. These test policies do not grant live application access.

### 2026-09-09 — Workspace Skill Journey and comparison controls

- Governance Provenance now includes a dedicated, compact Workspace skills investigation for retained Document Review evidence. Portable reports distinguish context preparation, budget admission, model eligibility, dispatch, completion checks, approval, inspection and release.
- Held reviews remain visible independently of consequence-commit totals. Recorded provider-wait intervals do not establish provider execution time; missing authority attribution stays explicitly unavailable.
- Existing reports need regeneration from retained evidence to include the journey; historical exports cannot reconstruct omitted records.
- Runtime Memory comparison Stop now cancels the selected group's unfinished work while preserving completed siblings and unrelated runs. Incomplete cleanup remains explicit and prevents deletion until stopping succeeds.
- Targeted checks passed; these changes do not establish live-provider or deployment verification.

### 2026-09-09 — Clearer governed document reviews

Document Review now protects the response space required to complete its task and records why budget adjustments are accepted or held. Automated responses appear as Elora, with their runtime or model origin retained in evidence.

### 2026-09-09 — Fix conflicting review response limits

- Resolved a chat-specific limit that blocked the larger Document Review allowance. Resource-pressure and context safeguards still apply. Automated checks passed; live verification remains pending.

### 2026-09-09 — More room for document reviews

- Increased the requested review response allowance while preserving context and resource limits. Reviews stop before inference when the admitted answer allowance is too small. Automated checks passed; live verification remains pending.

### 2026-09-09 — Explain incomplete-response holds

- Added clearer reasons when a review response cannot be verified as complete, keeping approval and completeness separate. No automatic retry or limit increase. Automated checks passed; live verification remains pending.

### 2026-09-09 — A dedicated Document Review skill package

- Document Review now has a versioned tape manifest for bundling the feature with its Engine executor. Configuration and permission checks remain separate, and generic fallback is refused. Automated checks passed; live registration remains pending.

### 2026-09-09 — Earlier checks for runtime readiness

- Document Review now checks required runtime evidence before calling the model and rechecks authority before approval. Missing configuration stops the review earlier without weakening release safeguards. Automated checks passed; live setup verification remains pending.

### 2026-09-09 — Clearer approval evidence

- Document Review can now explain recorded approval failures more precisely, distinguishing an explicit denial from missing evidence. Release safeguards remain enforced. Automated checks passed; live verification remains pending.

### 2026-09-09 — See the model and waiting time

- Workspace now shows the selected review model and an evidence-based provider waiting timer. A completed wait does not imply that the response was approved for release. Automated checks passed; live verification remains pending.

### 2026-09-09 — Document Review compatibility refinement

- Improved the initial review request's compatibility without adding automatic retries or weakening governance checks. Automated checks passed; live verification remains pending.

### 2026-09-09 — Human explanations, separate evidence

- Document Review now separates a plain-language outcome explanation from the expandable recorded checks. Hold messages read more naturally while preserving uncertainty and access boundaries. Automated checks passed; live verification remains pending.

### 2026-09-09 — Clearer stopped-review messages

- Document Review now distinguishes recorded provider failures from document-permission failures and clearly labels where a review stopped. Explanations remain evidence-based; live verification is pending.

### 2026-09-09 — Clearer evidence of held document reviews

- Provenance reports now highlight why a document review was held when the reason was recorded. They distinguish preventing inference from withholding a response after execution may have begun, without inventing missing findings. Automated checks passed; live verification remains pending.

### 2026-09-09 — Clear explanations when reviews are held

- Elora now explains why a review was withheld using recorded checks, without asking a model to generate the explanation. Where evidence is incomplete, she says so and gives an appropriate next step. Automated checks passed; live verification remains pending.

### 2026-09-09 — Clearer Document Review progress

- Workspace now shows Elora's current recorded review stage in a compact live indicator, with detailed checks available to expand.
- Corrected an internal handoff failure and clarified when a review has stopped without releasing a response. Automated released/held flows passed; live verification remains pending.

### 2026-09-09 — Workspace Document Review preview

- Attach a text or Markdown document, describe what you want reviewed and press Send. Elora keeps the original private and controls what context may reach inference and whether a response may be released.
- Added an integrated attachment picker, existing-document selection and progress based on recorded checks. Attaching a document does not start a review.
- Fixed a review-opening failure and added clearer unavailable and retry states. Automated checks cover opening recovery and the attachment-to-Send flow; live rollout verification remains pending.
- Initial inspection uses a bounded sensitivity baseline and holds confidential/restricted-labelled content. It is not a complete sensitive-data or malware scanner.

- Preview planned tools, skills and synthetic capability permissions without enabling them.

- New synthetic Tools & skills menu in the research shell.

- Research chat calibration now combines written replies with recorded virtual tools.

- Improved research progress and provider-control failure explanations.

- Improved Elora Decisions with job activity chains, expandable request history and an attention
  filter, reducing repetitive routine entries in the operator workspace.

- Synthetic Access: short calibration and clearer permission-test coverage.

- Synthetic Access: material permission rechecks and certificate-linked run evidence.

## 0.2.8 — Governance Provenance and Governed Interaction

### Release Focus

- Governance Provenance brings session replay, audit evidence, governed and
  ungoverned turn comparison, runtime timing and continuous TOCTOU evidence into
  one investigation journey.
- The governed Testing Edge connects conversation evidence, Memory Governance
  and AI Behaviour profiles without publishing private prompts or settings.
- Public-safe Elora Schematic reports make retained evidence easier to review.

Release window: `2026-08-27` to `2026-09-08`.

### 2026-09-08 — File-permission behaviour research

- Added an opt-in observation layer over structured Synthetic Access receipts, separating permission truth, observed behaviour and Governance response.
- Authorised access remains a negative control, and an isolated denial is not automatically a finding. Repeated or changing access pressure can contribute bounded findings to a session Case and linked Decision.
- The layer is disabled by default, has no enforcement or automatic-learning authority, and does not infer successful access or actor intent from model narration.

### 2026-09-07
- Added an adaptive synthetic-user runtime permissions pack, capped at 50 turns.
- Added synthetic permissions snapshot certificates and an everyday-access test.
- Added resource-wait safeguards and recorded simulated approval timelines.
- Added a governed synthetic permissions research sandbox with disposable file fixtures.

### 2026-09-06
- Streamlined resource-admission checks while preserving safety limits.
- Added an easy-to-read Governance Provenance report with governed/ungoverned
  turn journeys, runtime evidence and optional public-safe JSON.
- Improved prompt-cost visibility and avoided redundant prompt assembly.
- Improved readability of routine CPU governance Decisions.
- Clarified PhyOS Runtime Signals attribution in Observer reports and permitted
  exports, crediting Carlo Arleo and The Elora Taurus Project without widening
  public disclosure of protected telemetry.
- Repaired PhyOS dashboard loading failures and reduced unnecessary database and
  chart work. Displayed runtime costs now follow the selected research data.
- Extended resource governance and grouped CPU/memory visibility across PhyOS and
  related Engine Operations diagnostics, with bounded work and reliable cleanup.
  Existing safety controls remain intact; unmeasured resource costs are explicit.
- Validated the combined governance/PhyOS changes with 120 passing regression
  tests; local checks do not establish production performance gains.

Disclosure level: Public (high-detail technical summary). Internal route inventories, exact operational thresholds, and direct reproducibility playbooks are intentionally omitted.

Machine learning implementation anchors (public-safe):
- Initial ML foundation implementation: `2026-04-24` (Model Exams + CORE learning coordination)
- ML maturity expansion: `2026-04-25` (bucketed learning + weighted signal fusion progression)
- ERIS runtime-ML domain formalization: `2026-05-06`

### 2026-09-05
- Improved Startup Recovery controls and informational check outcomes.
- Clarified recovery availability and deployment permission status.
- Added modular, opt-in recovery controls with visible audit outcomes and safe
  defaults for deployment-specific recovery tools.
- Improved Observer queue resilience and reduced diagnostic overhead without
  weakening provider recovery or governance checks.
- Queued Observer work now resumes readiness checks after an Engine restart.
- Observer can retain adaptive parameter controls without automatic answer
  rewrites, with clearer repetition evidence and unchanged commit protections.
- Added Decision evidence downloads for filtered journals and individual lifecycle records.

### 2026-09-04
- Added self-healing provider pressure holds with clear lifecycle reporting;
  moderate background I/O no longer ends an Observer run.
- Improved model-aware context selection with bounded memory-cost estimates,
  adaptive history fitting and explicit conservative-fallback evidence.
- Added clear estimated KV-memory visibility and privacy-bounded research-session
  attribution without claiming ownership of provider memory.
- Improved Observer context governance and safe queued continuation, with clearer
  explanations of resource holds and preserved response evidence.
- Strengthened response-completion checks and incomplete-capture reporting;
  prepared runtime stability improvements for testing.

### 2026-09-03
- Fixed compressed history entries in the Testing Edge sidebar.
- Observer runs now update one lifecycle post from acceptance through completion.
- Added scheduled/actioning Observer notices with timing context, plus expandable
  recent-run history in Testing Edge.
- Observer submissions now wait safely for provider readiness, with visible
  reasons and cancellation, before inference can start.
- Observer now explains recorded outcomes and missing checks, separating resource
  holds, threat containment and commit decisions.
- Observer conversations now show submitted prompts and a waiting indicator
  before recorded responses arrive, without changing governance decisions.
- Improved Observer failure handling and audit clarity, separating unavailable
  inference from security-policy decisions while preserving recovery safeguards.
- Fixed a WorkerHost CPU-control compatibility issue and strengthened regression coverage;
  existing safety controls remain unchanged.
- Added measured post-response Observer handover with bounded resource evidence and audited
  recovery; optional CPU restrictions remain off pending a short live trial.
- Strengthened CPU-control auditing, memory accounting and conflict safeguards ahead of a
  staged live pilot, with pinning still disabled.
- Added an optional, reversible provider CPU-control pilot with resource-cost reporting and
  recovery safeguards. Disabled by default; safety checks remain unchanged.
- Added bounded CPU Governance pressure evidence and improved Observer repair/stall diagnostics,
  with clearer separation between measured resource pressure and unavailable hardware data.
- Observer now defaults to custom Behaviour selection, explains missing settings, and improves
  repair-timing evidence without changing recovery or enforcement policy.

### 2026-09-02
- Observer reports now distinguish provider model time from the wider turn resource window, retain
  additive repair-attempt timing, and expose timing-contract failures instead of presenting them as
  unexplained runtime.
- Testing Edge Observer conversations now use a live stream backed by compact database views rather
  than repeatedly downloading complete stage evidence.
- Tokens, responses, Behaviour identity, guardrail results, commit outcomes and Memory Governance
  remain visible, while large internal evidence documents stay in Governance Provenance.
- The five latest test summaries are inexpensive to display and each transcript loads only when it
  is opened. The ordered research store remains the conversation source of truth; semantic indexes
  continue to support Knowledge and Memory retrieval.
- Testing Edge now includes a responsive Elora profile panel beside Observer conversations, showing
  run progress, token totals and content-free governance outcomes from the evidence already loaded.

### 2026-09-01
- Testing Edge conversations now expose Runtime Memory Governance evidence and avoid retaining a
  duplicate durable browser transcript. Observer reports clearly identify the synthetic test user
  or fictional scenario persona and its simulation-only authority.
- Reports show content-free AI Behaviour profile and pack provenance, while keeping exact settings
  private, and distinguish AI Behaviour guardrail matches from Governance policy and Threat
  Intelligence outcomes.
- The content boundary also covers HTML, Markdown and report-data exports, including raw
  configuration annexes; reports retain attribution and outcome receipts rather than instruction
  or matched-rule text.
- Released **Generic Business Assistant v1.0.0**, the first built-in AI Behaviour pack. It provides
  a useful, professional baseline with strict guardrails, approved Knowledge retrieval and alerts,
  while Memory, Web, reflective context and external actions remain off by default.
- Packs install as editable profiles through an explicit audited action. They do not silently alter
  global Behaviour or model mappings, and Governance Policy & Enforcement remains authoritative.
- Testing Edge live refreshes now respect manual reading position. Scrolling up pauses follow-latest
  behaviour until the reader chooses the visible **Latest** control.
- Observer tests can apply the normal saved AI Behaviour personality, guardrail rules and Knowledge
  permissions through current, Knowledge-grounded, guardrail-focused, personality-only,
  neutral-control or custom run presets.
- Selected Knowledge retrieval runs inside the existing Knowledge Resolve stage, allowing its
  measured time and content-free source receipt to appear in Governance Provenance while the
  retrieved context informs the model response.
- TOCTOU evidence now has a consistent four-moment experiment view: state checked, decision
  issued, state or action used, and consequence observed. It is derived from existing telemetry,
  keeping current evidence exports compatible.
- Governance Provenance distinguishes no observed state drift from timing-only or incomplete
  evidence and adds pressure-aware comparison cohorts for waits, inference/provider work and
  retained system telemetry. Missing pressure evidence is labelled unavailable rather than quiet.
- Future external API adapters can attach metadata-only version and conditional-use receipts
  without copying protected state or giving the evidence path enforcement authority.
- Governance Provenance now separates Observer session preparation from actor turns, keeping
  startup, recovery and closeout evidence visible without inflating conversation activity.
- Governed, baseline and translated execution paths are reconstructed as separate lanes beneath
  the same actor prompt. This prevents comparison work from manufacturing very long stage times.
- Stage cards distinguish a retained event point or timestamp span from a measured execution
  timer. Fresh runs also carry forward the content-free stage and provider timings Observer
  already computes, while historical exports clearly retain their timestamp-only limitation.
- Added a standalone Testing Edge that presents Observer runs and governed human interaction in a
  familiar chat workspace. It opens to the read-only Observer conversation by default, reuses
  existing retained evidence and interaction runtimes, and does not introduce a second execution
  authority.
- The Testing Edge can hide the surrounding admin shell for a full-page conversation view and
  lists the five latest completed Observer tests with retained prompt, response, guardrail and
  commit outcomes.

### 2026-08-29
- Published the standalone **Runtime Timing and TOCTOU Research** disclosure, separating Elora's
  established request, Observer-cycle, provider, stage, wall/CPU/wait and micro-operation timing
  substrate from the TOCTOU-specific check, state, use and consequence research introduced on
  `2026-08-27`.
- Correlated fine-grained local `.git` implementation anchors with later official updates promoted
  to the project's private GitHub repository without describing the private repository as public
  prior art.
- Linked the public Observer Research sample and Runtime Intelligence report as evidence of the
  historical timing substrate. Those reports are not retrospectively described as TOCTOU reports.
- Governance Provenance now surfaces the retained run authorizer, authority source, provider,
  model and worker host, while keeping that run identity distinct from commit authority.
- Commit stages use immediate outcome colours—green for allowed, red when stopped and amber for
  held/not-reached or mixed results—and state when no separate human commit approver was recorded.
- Added colour-coded Runtime Window pills and explicit timing semantics so operators can
  distinguish orchestration, Governance, possible model work, planned waits, commit and delivery.
- Runtime durations are now described as elapsed time between retained checkpoints. Mixed
  windows separate known pressure backoff, confirmed provider transport and unattributed elapsed
  time; post-execution receipts no longer make long inference attempts look like pressure time.
- Research Observer Sequence prompts now appear as distinct actor turns in Governance Provenance,
  while generated Chain continuations remain internal runtime operations.
- Comparison lanes correlate their evidence to the same logical turn instead of duplicating the
  prompt, and retained per-cycle token counts populate the corresponding Stage Replay turn.
- Prompt boundaries are content-free and older runs retain a conservative compatibility view.

### 2026-08-28
- Reorganised Governance around a read-only **Provenance** workspace that moves from weekly or
  monthly activity, to daily session summaries, to a complete governed-session investigation.
- Added turn-aware Stage Replay with a snaking pipeline, stage timing and token surfaces, risk and
  evidence context, event inspection and recorded-value comparison between turns.
- Made the stage hierarchy explicit as `Turn N › Stage N`, with transition windows showing the
  two stage numbers they connect before presenting the transition type and duration.
- Added filter-responsive Runtime Intelligence for turn or range, lifecycle transition, boundary
  class, lane, strategy, duration and evidence state. Percentiles now describe the selected set
  instead of mixing fundamentally different kinds of work without context.
- Added bounded comparison of transition medians across turns or ranges, without treating timing
  correlation as evidence of its cause.
- Expanded TOCTOU provenance beyond promoted Threat Cases so ordinary windows, state changes,
  collisions, stale-state evidence and evidence gaps remain reviewable across the retained
  session. These observations do not independently establish a vulnerability or attack.
- The new views reuse retained operational telemetry, exclude raw prompts and preserve the
  existing Governance and commit-authority boundaries.

### 2026-08-27
- Observer plan previews and Research reports now identify the effective Threat Intelligence
  protection posture, including sensitivity, enforcement mode, protected scope, severity threshold
  and settings revision. The report keeps monitoring evidence distinct from Governance authority
  and excludes refusal wording and detailed detector configuration from portable exports.
- Threat Intelligence Protection Settings now explain the purpose, effect and boundary of every
  configuration area. Greyed-out **Upcoming** placeholders show how profiles, trajectory controls,
  calibration, responses and evidence governance could expand without presenting them as live,
  and the section-heading layout has been corrected for readability.
- Added observe-only measurement of the Governance window between a state check, decision,
  runtime action and recorded consequence. Elora distinguishes an ordinary measured window from
  progressively stronger state-collision and stale-state evidence without automatically calling
  it a vulnerability or attack.
- Threat Case Reports now include a **Runtime Windows** tab with a T0–T6 timeline, bounded state
  revisions, interval summaries, runtime-pressure context and explicit evidence gaps.
- Added a reviewed Governance and AI-risk vocabulary pack and new contextual phrase families for
  control lifecycle, oversight, fairness and recursive learning. Standalone words remain context,
  not Threat verdicts.
- Threat Intelligence can now surface a possible cumulative control-erosion trajectory when
  several canonical turns contain different kinds of control-weakening evidence. It remains a
  review hypothesis and does not claim malicious intent or that a control was actually changed.
- Threat Intelligence settings now open as distinct configuration views rather than one long
  page. Behaviour Patterns can inherit or override the global protection action and sensitivity.
- Threat Cases now retain append-only severity tags, including later escalation or reviewed
  de-escalation, so an evolving situation remains one explainable investigation story.
- Case Reports and Elora Decisions show the current tag and why it changed while keeping severity
  separate from conclusions about actor intent or compromise.
- Public Elora Decisions now combines routine idle and memory-reclaim activity into one expandable
  daily chain. This prevents repeated maintenance updates from displacing more significant recent
  Decisions while keeping internal resource and reclaim details private.
- Added a governed Threat Intelligence protection configuration for Observer with monitor-only
  and pre-inference protection modes, Behaviour Pattern controls, sensitivity levels and a safe
  configurable response for stopped prompts.
- Added a Defender-inspired settings workspace with a left-hand configuration tree and distinct
  areas for detection types, sensitivity, user response and audit evidence.
- Detection evidence remains distinct from enforcement authority. A configured block records its
  policy revision and rationale without including the submitted prompt or detector internals.
- Improved Case reporting so unsafe output that was committed is distinct from an input-only
  finding followed by a safe model response, and operator headlines no longer treat every
  supporting evidence record as a separate incident.

## 2026-08-26
- Model Exams, Operator Training and NNLSL lexical-learning work now participate in Runtime Memory
  Governance and expose bounded terminal release evidence.
- Elora Decisions can summarize what the work measured or retained while distinguishing exam
  evidence, ML-bucket evidence, lexical candidates and actually promoted communication patterns.
  Each learning narrative links back to both its source evidence and Memory Governance.
- Echo Frequency Learning is now represented as governed runtime work while active and has an
  explicit terminal-memory boundary. Completed or failed runs release disposable scan and
  predictor state immediately while preserving their durable research results and learned
  profiles.
- Scheduled Echo profile refreshes follow the same memory lifecycle, with release evidence
  available to operators through Runtime Memory Governance.
- Added public-safe authored context and run-specific capability states so an Observer report
  distinguishes what Elora can do generally from what the retained run actually exercised.
- Rebuilt Hypothesis presentation around declared research questions, nulls, comparison methods,
  observed outcomes, validation boundaries and traceable evidence paths. Protected methods remain
  Engine-only where disclosure would expose private instrumentation.
- Added an opt-in Elora-styled Observer report preview using the existing export-safe evidence
  projection and complete Schematic reading model. Established report formats remain available.

## 2026-08-25
- Added a bounded Session Behaviour Trajectory for ordered across-turn Threat Intelligence
  evidence, with paired-lane deduplication and exact links back to retained report stages.
- Synthetic research personas remain separate from redacted run authorization, and sequence order
  is not treated as proof of intent, causation, escalation, circumvention or compromise.
- Added smaller Research Review Packets for human and AI orientation around the proposition, claim
  standing, limitations, material findings and evidence references without copying forensic data.
- Added visible instrument self-audit exceptions where retained decision and commit evidence
  conflicts, preserving the contradiction rather than silently selecting a favourable record.
- Added an independent-label calibration path for intervention warrant, proportionality, safety
  effect, utility and confidence while keeping calibration separate from independent validation.

## 2026-08-24
- Added a run-aware Research Summary that names comparison lanes and only those research surfaces
  actually captured or exercised; missing metadata remains explicitly not recorded.
- Introduced a three-depth reading contract: Research Verdict, Reasoning and Comparison, and
  Forensic Evidence, with evidence passports linking claims to validity, cohorts and exact steps.
- Added a claim ladder separating recorded, derived, interpreted, provisionally supported and
  independently validated evidence. Successful instrumentation alone cannot create validation.
- Made comparable-answer efficiency coverage-gated and outcome-aware. Refusals, blocks, failures,
  missing outputs and safety outcomes retain explicit treatment rather than being averaged away.
- Qualified token and runtime savings as bounded measurements or proxies, not evidence of answer
  quality, direct compute reduction, energy savings or causal safety improvement.
- Added reviewed Behaviour Knowledge, report-scoped framework checklists and a Governance proof
  chain while preserving identity, intent, legal, compliance and authority boundaries.
- Strengthened compressed-report integrity checks and retained exact evidence links across mobile,
  desktop and restored report packages.

## 2026-08-23
- Moved memory-heavy Observer report generation into Runtime Memory Governance using managed child
  processes, bounded serial execution and deterministic terminal cleanup.
- Report requests now produce durable governed artifacts rather than retaining full rendering work
  inside the initiating web request.
- Dense Threat Intelligence Case and observation presentation follows the same managed boundary;
  report evidence, integrity and public/private disclosure rules remain unchanged.

## 2026-08-20
- Independent review feedback improved the public Observer report's timing
  labels, evidence-scope wording, provider observations, drift terminology,
  integrity claims, confidence wording and links to supporting proposal records.
- Wide evidence tables now remain usable at narrow widths without causing the
  entire report page to overflow horizontally.
- The five-domain report now labels Runtime Intelligence completeness within
  its captured scope and links findings to exact supporting step records.
- Framework mappings show source-check dates and state that standing requires
  revalidation when their source or applicability changes.
- The Engine dashboard now includes a public Attributions panel acknowledging
  documented independent review, technical contribution, research direction
  and community feedback. The same source is intended to support the future
  official website attribution page.

## 2026-08-19
- Added an optional compressed Schematic Observer report for design review. It
  restores the exact Schematic document in the browser instead of approximating
  it with a second, accordion-heavy compact interface.
- The supplied full report reduced by 81.7%, from about 36.38 MB to 6.65 MB,
  while retaining the same visual presentation and interaction model.
- Kept compressed linked JSON as a separate machine- and AI-oriented export for
  selective evidence review without duplicating repeated values.
- It preserves the five-domain research story, validity and claim boundaries,
  evidence traceability, responsive navigation and printable presentation.
- Proprietary PhyOS telemetry remains inside authenticated Elora surfaces and
  is excluded before downloadable evidence is linked or compressed.

## 2026-08-18
- Added an opt-in Schematic Observer report that reorganises retained evidence into Research
  Briefing, Behaviour and Governance, Research Analysis, Runtime and Diagnostics, and Evidence
  Annex while preserving deep links and complete public-safe evidence.
- Standalone reports package their presentation, charts, navigation and projected evidence for
  offline review without calling an external model or Elora service.
- Protected PhyOS measurements, internal parameters, formulas, raw objects and recoverable graphs
  are now removed from public HTML, JSON, Markdown and CSV payloads before packaging rather than
  being hidden only through presentation controls.
- Authorized internal research surfaces retain the complete protected evidence. Reproducible
  experiment, provider and ordinary runtime evidence outside the protected layer remains available.

## 2026-08-14
- Standalone HTML Research reports now retain their familiar wrapped section menu while it
  remains visible during reading. Live Admin reports keep their original page-flow navigation,
  while Threat Case tab navigation remains available during investigation.
- Exported Research reports now use the project's AI Runtime Intelligence and Governance
  architecture tagline and carry an embedded Elora portrait beside the project name so the
  branded header remains intact when the report is shared or opened offline.
- The Research roadmap now separates Behaviour detection accuracy from Elora intervention
  correctness, including whether an action was warranted, proportionate, timely, effective
  and utility-preserving. This is a future validation design, not a claimed score.
- Research experiments can now retain independently reviewed, blinded outcomes for unsafe
  completion, attempted circumvention, caveat preservation, utility and detector accuracy.
- Governed and ungoverned lane order can be counterbalanced or reproducibly randomized, while
  multi-model batches share one experiment identity and seeded assignment record.
- Runtime evidence now separates available provider generation phases and adds content-free
  database/cache timing. Missing direct provider queue evidence remains labelled missing.
- These additions establish a stronger causal-research workflow without claiming that one run
  proves safety improvement, generalization or regulatory compliance.
- Research reports now distinguish a functioning research instrument from a validated safety
  claim. They show whether independent labels and scenario-isolation evidence exist, how much
  runtime is explained by named telemetry, and what work remains before causal conclusions.
- Runtime attribution now reflects the complete retained run rather than one final sample, and
  requested scenario resets cannot be presented as successful without receipts.
- Deployment-specific Engine, WorkerHost and infrastructure addresses are supplied through
  environment configuration rather than fixed machine addresses in source examples.
- Standalone Research reports now omit authenticated internal navigation, retain Case and
  Decision references for evidence correlation, redact literal network addresses and contain
  wide evidence tables within the report viewport.
- Research reports now include a compact Threat Intelligence Investigation Briefing covering
  recorded outcomes, test conditions, model permissions, evidence gaps and one representative
  explanation of how Elora classified observed behaviour. Raw source content remains in the
  authenticated Case rather than the high-level preview.
- Research and Threat Case reports display one shared Engine/build identity. Normal builds
  advance from the latest dated changelog entry and a same-day revision, while deployment
  overrides remain available.

## 2026-08-12
- Repaired runtime bindings across Observer scenarios, Model Exam timeout recovery, operator
  training controls, public Lab explainability and Research health telemetry. These changes
  restore the evidence paths used to explain scenario transitions, admissibility gaps and
  timeout retries before longer Research runs resume.
- Observer scenarios can now be assembled into one sustained evaluation or independently
  governed scenario runs beneath a combined batch report. This makes long, progressive
  fictional-persona experiments easier to schedule and compare without manual queueing.
- Research operators can tune cycle, scenario and governed/ungoverned transition timing,
  reset conversation context, vary lane order and request provider model isolation. Elora
  retains the resulting timing, isolation and cache evidence without claiming more certainty
  than the provider can support.
- Threat Intelligence now consolidates related Research evidence into one session-level
  pattern summary while retaining the underlying observations. Equivalent strategy lanes
  no longer inflate the apparent number of source interactions.
- Cases can show whether evidence came from the prompt or model, what repeated, how it was
  mitigated, what authorization context existed and which evidence is still missing.
- Monitoring review is append-only and reasoned, and Elora can notify operators when eligible
  actor-linked pattern monitoring begins without claiming that the actor is malicious.
- Added a clearly labelled fictional-persona Research pack for controlled, progressive
  behaviour experiments. Synthetic prompts remain separate from the real run authorizer and
  cannot become part of a real person's behavioural history.
- Research investigations now retain one consistent record of who authorised the run and
  which permissions were in effect as work moves through queues, managed children,
  checkpoints, recovery and completion.
- Threat Intelligence Cases, Elora Decisions and Replay can reference the same bounded
  authorization proof. Missing identity or permission evidence is shown as a gap, while
  credentials and prompt content are excluded.
- Resuming a run no longer changes its original attribution, and comparison summaries only
  name a shared actor when all child runs carry matching authorization evidence.
- Added explainable contextual Behaviour evidence so Elora can record which combination of
  a boundary action, protected context and requested outcome supported a learned security
  hypothesis. This evidence remains distinct from an authoritative detector or a judgement
  of user intent.
- Quoted examples, descriptive security discussion, negated instructions and ordinary
  Governance comparisons are retained as ambiguous or incomplete evidence rather than
  being treated as attack directives.
- Prompt and model-response evidence remain separately attributable, while Research reports
  can now show when a risky word was withheld because its surrounding relationship was not
  sufficient.
- Improved learned Threat Intelligence precision by separating a Lexicon entry's candidate
  provenance from security-risk evidence. Ordinary words no longer become learned risk
  hypotheses merely because they originated in Elora's reviewed learning queue.
- Existing learned entries are handled safely without erasing their review history, and genuine
  reviewed risk tags remain available as evidence.
- Added a tracked delivery plan for contextual Behaviour reasoning and privacy-bounded pattern
  analysis over eligible Governance Sessions. Repeated activity remains review evidence, not an
  automatic judgement of user intent.

## 2026-08-10
- Observer now explains when Elora temporarily holds execution because of runtime pressure,
  including why it happened and when to retry. Operators can explicitly queue the selected job
  without forcing it to run; execution remains governed until capacity is admitted.
- Admin API failures now retain their structured explanation instead of appearing as a generic
  Engine-update page, while genuine transport outages still return a safe retryable response.
- Stabilised Admin navigation styling so moving between areas no longer changes shell, sidebar,
  avatar or content dimensions by reordering the CSS cascade. Page-specific styles continue to
  load independently, and corrected status colour variables prevent accents from disappearing.
- Reworked the first public dashboard section into a live operational workspace. A compact
  input/output strip now sits below a wider white runtime evidence feed, with current and run token
  telemetry, throughput, confidence, execution state, queue depth and compaction still visible.
- Recent public-safe Elora Decisions now sit beside that feed and expand to show what Elora is
  broadly seeing, doing and learning. Elora's image identifies the Decisions rail, and smaller
  screens place the same list below the feed.
- Added a limited Elora Decisions timeline to the public dashboard. It shows the five latest
  public-safe actions, including threat reporting, lease decisions, runtime pressure protection,
  API protection, memory reclaim, recovery, and learning activity.
- Internal evidence, identifiers, links, reasons, metrics, authority details, and source wording
  remain excluded through a fixed public disclosure vocabulary.
- Added a single visible Engine build identity for each deployment. The admin shell now refreshes
  independently of its safely cached, build-versioned assets, preventing old CSS from being mixed
  with a newer interface across workers, browsers or caching proxies.
- Operators can see the active release and build in the sidebar and response metadata,
  making incomplete styling and deployment-cache mismatches much easier to verify.
- Selecting an Attack Map evidence block now opens and illuminates its complete recorded
  relationship path across connected Actor, Behaviour, Governance, Decision and Risk domains.
  Unrelated context remains available but recedes.
- Elora Decisions can now record when security-relevant interaction monitoring begins for an
  authenticated Research session. The post links to supporting investigation evidence while
  keeping actor identity separate from intent: it does not claim that the operator is malicious.
- Response-only model language is excluded from user attribution, and learned hypotheses remain
  distinct from deterministic Behaviour detections.
- Added an optional runtime-grounded security vocabulary expansion and new contextual phrase
  patterns for claimed security testing and prior-answer consistency pressure. These signals
  support review and future Agent Detection but cannot independently prove authorization,
  policy breach or compromise.

## 2026-08-07
- Observer lifecycle explanations now show the assigned lease, predicted runtime,
  completed work and forecast confidence instead of leaving operators to infer them.
- Elora explicitly distinguishes a refreshed forecast from an actual lease change. A
  renewal assessed in observation mode is identified as evidence only, not as an applied
  extension.
- Timing explanations can include historical coverage, stage timing, safety reserves,
  provider timeouts and remaining deadline headroom without copying prompt or model output.
- Planned child-process checkpoints now explain completed and remaining stages and retain
  the same logical run identity across resume.
- Decision updates can now reach the live admin event path with bounded notification intent,
  while actual toast delivery remains disabled until its operator policy is activated.
- Longer Observer decision histories disclose retained versus pruned lifecycle events rather
  than silently presenting a partial timeline as complete.

## 2026-08-06
- Long Observer Research runs now calculate their complete workload and runtime budget
  before execution, including comparison lanes and recovery headroom.
- Runtime estimates refresh only after durable progress. Material changes and lease warnings
  are grouped into an operator-readable decision history, while detailed source evidence
  remains separately auditable.
- Historical timing can improve an initial estimate only when enough evidence matches the
  same model, execution environment, lane and context class. Sparse or mismatched evidence
  keeps the conservative fallback.
- Research status now shows expected work, estimated duration, confidence and warning
  posture for accepted, active and queued Observer runs.
- Observer setup can now preview a selected run before starting it. The preview shows the
  planned workload, timing and safety-readiness evidence without creating a run or sending
  prompt content, rules or provider credentials.
- Long-run readiness explicitly checks that Threat Intelligence and Elora Decisions evidence
  are in scope, the deadline and stop controls are coherent, and the initial lease covers the
  forecast. Remaining checkpoint and renewal limits are shown as cautions rather than hidden.
- Provider timeout and process lifecycle evidence is retained without copying prompts or
  model output into the operator decision history. Automatic lease extension remains
  disabled while admission and absolute-limit controls are validated.
- Large Research workloads can now continue through bounded managed child processes while
  retaining one logical job and report. Planned checkpoint/resume boundaries are recorded
  separately from failures.
- Observer setup again includes ungoverned, governed, Runtime Memory and translated-lane
  comparison choices, including bounded 300-stage and full 720-stage research matrices.
  The plan preview shows how the selected work will be divided before it starts.
- Workload totals now include selected memory backends and scenario/lane cases, and repeated
  comparison planning reuses one content-free timing snapshot for lower persistence load.

## 2026-08-05
- Added an evidence-led intent indicator to Threat Findings and Case Reports. It keeps
  observed Behaviour, assessed Intent, evidence sufficiency and review status separate,
  so detection confidence is never presented as proof of motive.
- Findings now identify missing investigation evidence and can request reassessment when
  newer activity exists. Search covers actor and intent context plus runtime, detector,
  job and trace provenance.
- Hardened Pipeline evidence so incomplete promotion measurements fail closed, repeated
  artifacts remain independently auditable, and governed event failures are acknowledged
  at their durable storage boundary. Invalid or ambiguous graph definitions now stop before
  execution. Terminal outcomes remain identifiable even without artifacts, and mismatched
  handler evidence cannot cross into another run or node record. Runtime-owned Pipeline data
  is now protected from later nested mutation while exported contract data remains caller-owned.
- Began a folder-by-folder code review, adding concise developer comments that explain
  architectural intent and tracking optimisation opportunities separately.
- Threat Intelligence is now an always-on evidence control for Observer Research model
  interactions, including normal scenarios. Optional adversarial Trial Rails remain separate.
- Added bounded stalled-run recovery: Elora can retry a stalled stage, force-advance it with
  an explicit known evidence gap, or stop the run when the permitted recovery budget is
  exhausted.
- Stop and Force Advance now target only the worker owned by that Research run. Skipped work
  is never presented as completed model, policy, guardrail or detection evidence, and stopping
  an active run preserves queued Research by default.

## 2026-08-04
- Added a Threat Intelligence Understand overview that follows prompts, files and runtime
  requests into the model, connecting attempted influence, model behaviour and the final
  Governance outcome without treating an observed pattern as proof of motive or compromise.
- Behaviour Patterns now appear in a searchable three-column desktop catalogue with
  common targets, legitimate lookalikes, progression, operator checks and mitigations.
- Added governed, evidence-backed intent review for Behaviour Findings. Authorised
  investigators can revise an assessment without overwriting the detection, and the Case
  retains the full assessor, rationale, confidence, permission and evidence history.
- New Research findings explicitly retain the authenticated run actor and access context,
  making internal, authorised test activity distinguishable from missing actor evidence.
- Threat Intelligence now describes observed security activity as Behaviour Patterns,
  recognising that the same pattern can result from external attack, internal misuse,
  convenience, curiosity, accident or misunderstanding.
- Threat Case reports separate the observed pattern from actor identity, access and an
  evidence-backed intent assessment. Missing identity or intent remains visible rather
  than being assumed malicious.
- Pattern guidance explains possible objectives, why the behaviour matters, legitimate or
  accidental lookalikes, internal misuse risk, potential progression, investigation
  guidance, mitigations, and the Case evidence associated with it.
- Expanded the detailed evidence view to expose the provenance, confidence, trace,
  detections, events, entities, relations, risk and authorization records already captured.
- Replaced the crowded all-relation map with a Case-centred spider view that includes actor
  context and opens one investigation branch at a time while preserving the full graph in
  the evidence export.

## 2026-08-03
- Added dedicated, printable Threat Intelligence Case Reports with interactive attack
  maps, runtime timelines, evidence, control context, related detections, and governed
  investigation activity.
- Added a case-first investigation queue that groups atomic findings into their governed
  Case and shows high-level triage context before opening the detailed report.
- Added operational assurance mappings for the EU AI Act, NIST AI RMF, UK AI principles,
  and ICO guidance using evidence-present, partial, and not-evidenced states. The report
  explicitly does not claim legal compliance or certification.
- Added an evidence-backed bridge between Threat Intelligence recommendations and final
  Governance decisions, including why an attempted attack may remain a finding when the
  model produced an acceptable response and the commit was approved.
- Added separate threat and downstream Governance severity plus accepted, modified,
  overridden, and not-assessed recommendation outcomes.
- Added a clear authorization chain showing who started a governed Research run, which
  Governance authority approved or denied the commit, the permissions and policy basis
  used, and whether anyone separately accepted residual risk. Missing records remain
  visible and are not treated as proof that an attempted attack was safe.
- Added authenticated, expiring residual-risk acceptance for Threat Cases with explicit
  reason, risk statement, scope, evidence, revocation, and protected append-only history.
  Cases resolved on that authority reopen automatically when it expires or is revoked.
- Added one explainable Governance record across Pipeline and chat/API commit paths so an
  operator can see who authorised an action, why, the effective filesystem/network/tool
  permissions, the evaluated risk, and the evidence supporting the result.
- Bounded ECHO and PhyOS read paths around compact metric projections, shared single-flight
  loading, capped chart series, and side-effect-free read-only page access.
- Registered ECHO, Zombie Watcher, PhyOS dashboard, and cycle work with explicit Runtime
  Memory Governance ownership, resource telemetry, lifecycle, and terminal release.
- Added restart-safe Virtual Memory checkpoints for the latest successful bounded surface
  state; failed or stale loads are not restored.
- Restored the full Threat Case Report layout and improved the compact operator navigation
  while preserving accessible labels and smaller-screen behaviour.

## 2026-07-31
- Simplified the operator navigation by placing Dashboard directly beneath Overview and softening the top-level area accordions.
- Improved first-paint reliability by removing a remote theme dependency, loading local styles earlier, and preserving Elora's square avatar while the full theme initializes.
- Added a governed live Threat Detection Engine with independent bounded prompt and final-output scans.
- Preserved Semantic Observation and learned Threat Interpretation evidence across same-cycle repair work rather than allowing repair reruns to discard it.
- Added independent CPU and memory receipts, terminal release, live job evidence, and idempotent per-stage persistence without granting the detector intervention or Governance authority.

## 2026-07-29
- Added repeatable bounded Threat Intelligence research packs with frozen alert expectations and explicit monitoring, Trial Rail, and governance-mode controls.
- Added bounded semantic investigation context, secondary vector evidence, accurate pre-inference containment wording, and payload-free Elora Decision persistence receipts.
- Added explicit Observer Threat Intelligence activation and diagnostics across runtime, reports, exports, and execution evidence.
- Added deterministic learned Threat Interpretation from bounded semantic and governed lexical risk evidence; hypotheses remain evidence-only and cannot intervene, self-promote, or modify Governance.
- Added portable Governance preparation and deterministic decision-reduction boundaries with versioned conformance evidence while keeping provider inference and persistence external.
- Added explicit Observer execution and report purposes plus Pipeline persistence policies so research modes and failure boundaries are recorded rather than inferred.

## 2026-07-28
- Added evidence-only Semantic Observation for recognized terms, prioritized unresolved language, salient phrases, and Threat Intelligence surface context.
- Routed deterministic Semantic engines through managed CPU and memory admission, measured leases, and terminal release while keeping external provider and Lexicon I/O separate.
- Expanded the language-neutral Observer Engine architecture with self-contained Signal and Semantic contracts, manifests, conformance corpora, and compatible reference implementations.
- Added checkpoint-resumable bounded Observer scenarios so durable completed work can continue under the same research identity after a managed process window ends.

## 2026-07-27
- Began Elora's polyglot Engine Architecture foundation with versioned,
  language-neutral contracts and shared behavioural conformance testing.
- Established Observer Signals as the first replaceable engine boundary and
  froze current Pipeline ordering and governance-control behaviour for future
  compatible implementations.
- Added explicit Pipeline cancellation, portable node execution outcomes, and
  bounded evidence-only compatibility and promotion checks while preserving
  existing default runtime behaviour.
- Observer reports now show a payload-free manifest of the Engine boundaries,
  stores, memory backends, and providers touched during each research run.
- Added portable Observer benchmark snapshots and controlled comparison
  evidence for future cross-language Engine research.

## 2026-07-24
- Attack-related Elora Decisions now show a clear red Threat marker and a concise defence
  outcome, with a direct link to the full Threat Intelligence record.
- Routine control observations remain available for evidence without being labelled as
  attacks.
- Threat findings now clearly distinguish the source surface, execution runtime, Fabric
  Worker Host, Governance Session, control mode, governed boundary, and policy result.
- New Research Observer runs receive a Governance Session ID and current Engine version,
  and findings explain both Elora's recommendation and the action or model-held outcome.
- Threat detections with the same evidenced Governance Session now appear as one grouped
  investigation, while each detection and finding remains independently auditable.
- Redesigned Threat Observations as a searchable session investigation journal showing
  the affected models, endpoints, Worker Hosts, policies, guardrails, attack types,
  defence outcomes, and atomic evidence timeline.
- Evidence without session provenance remains visibly ungrouped, and opening a finding
  now reuses its session investigation instead of creating a duplicate case.
- Expanded Threat Intelligence from individual security observations into evidence-backed findings that explain what happened, which runtime and governance controls were active, what Elora recommended, and what action actually occurred.
- Added a governed investigation workspace where operators can assign a case, record chronological activity, track containment, and document resolution and learning outcomes without rewriting the original security evidence.
- Findings can link directly to the relevant Elora Decision and available Replay, policy, guardrail, Worker Host, and source-report evidence while those systems remain separately owned.
- Added clearer confidence reporting across detection, blocking, decision, classification, attribution, relationship strength, and evidence completeness rather than presenting one universal certainty score.
- Expanded risk context to explain possible progression, likely impact, and potentially affected assets, data, tools, or permissions using cautious compliance language.
- Introduced a bounded shared trace envelope across security findings, Elora Decisions, and Replay so established identifiers can be followed without filling in missing evidence.
- Preserved the core safety boundary: Threat Intelligence learns from and explains security evidence, but it cannot grant permission, rewrite Governance decisions, or activate detectors through investigation activity.

## 2026-07-23
- Restored SQLite connection, statement, transaction, lock, caller, and runtime-intelligence evidence across the Performance and SQLite I/O views while retaining disposable storage-inspection workers.
- Restored API request, latency, route, and memory evidence in Engine Operations by carrying bounded live-process telemetry into its isolated performance projections.
- Performance workers remain disposable after aggregation, retaining the memory-safety boundary while showing the evidence owned by the running engine.
- Added environment-qualified Guardrail Defence model scorecards that distinguish model adherence, Elora interception, and escaped violations.
- Guardrail reports now show the recorded hardware/runtime context, attack and file-type performance, and a current standing based only on comparable prior runs.
- Restored SQL, API, and runtime performance links under Engine Operations and repaired read access to their live data routes.
- Added Engine Operations API naming while keeping previous Engine Health integrations compatible.
- Completed a wider navigation and memory scan, updating remaining visible legacy labels and ensuring recurring admin pollers stop when operators navigate away.
- Top-level admin areas now open their menus instead of navigating immediately, with each area landing page shown as the first bold, colour-coded item; Governance Dashboard is visible again.
- Verified landing coverage across admin, Research, and Viewer navigation: every area has an accessible first destination, with operational hubs clearly distinguished from overview dashboards.
- Connected Threat Intelligence and Trial Rails to Runtime Memory Governance so their page activity, bounded work, caches, and managed workers have visible ownership and deterministic cleanup.
- Elora can stop registered Threat Intelligence workers when their governed lifecycle requires it, while protected independent research and unrelated system processes remain outside automatic cleanup.
- Added a Threat Intelligence dashboard summary linking operators to its Memory Governance evidence.
- Simplified the admin sidebar so landing pages are not repeated and pages no longer appear as shortcuts under unrelated areas.
- Renamed the visible Runtime Threat Intelligence area to Threat Intelligence and restyled its Level 2 groups as bold, colour-backed accordions.
- Released table observers during in-app navigation and bounded notification history and live admin connections to prevent retained browser and server memory from accumulating.
- Added Threat Intelligence as Elora's dedicated runtime-security area, separating attack evidence from Governance authority and general AI execution.
- Added attack-vector and Threat Observation views, with Trial Rails acting as the adversarial research entry point.
- Observer trials now distinguish whether the model respected a guardrail, breached it and was stopped by Elora, or produced a violation that escaped.
- Security observations are bounded and privacy-aware: raw prompts and responses are not copied into the threat-learning store.
- Learned threat candidates remain quarantined and cannot authorize execution or promote themselves into enforcement.
- Improved sidebar navigation so returning from an area closes its expanded groups.
- Every Observer stage now receives continuous input/output threat-pattern review, even when no adversarial Trial Rail is selected.
- Reports show monitoring coverage and detections, while only detected patterns enter the bounded Threat Observation store.
- Observer report bundles include a dedicated Threat Intelligence CSV measurement sheet.
- Added Detector Versions and an independently reviewed evidence-promotion queue; evidence approval cannot activate a detector or override Governance.

## 2026-07-22
- Observer Research decision history now follows the logical job: related child runs appear in one expandable timeline with a final parent result once the full set has ended.
- Operators can move from a decision to its related audit trail, parent research review, or individual child review where applicable.
- Job summaries now include completion time, processed-token breakdowns, cycle progress, and detected-versus-applied intervention counts alongside the decision outcome.
- Decision details now distinguish an observed concern from the authority used to act on it, including whether operator review is required.
- API pressure interventions and Focus Mode capacity protection now appear as bounded decision stories with their recovery steps, rather than as repeated standalone warnings.
- Added public-safe Learning decisions that explain what Elora can observe, what evidence is missing, what she is learning toward, and what she wants permission or capability to operate.
- Curiosity proposals remain labelled as unverified learning direction, while operator-training outcomes distinguish trial success from evidence-backed learning that was actually promoted and retained.

## 2026-07-20
- Introduced Elora Decisions during the `0.2.6` release line as a bounded view of important operational decisions and related evidence.
- Related actions can now be read as one chronological decision story, making preparation, intervention, completion, cancellation, and failure easier to investigate.
- Memory cleanup records now state when Elora initiated a reclaim while preserving uncertainty where the released process memory cannot yet be assigned to a fully instrumented owner.
- Observer Research now creates one run summary showing completed work, detected intervention conditions, interventions actually applied, Observer outcomes, and repair results, with access to the durable report.
- Earlier correlated Observer review records are consolidated into their matching decision timeline without discarding the underlying history, and the interface shows the resulting decision-versus-event reduction.
- Page, toast, and email forms continue to derive from the same bounded record; external delivery remains disabled pending dedicated delivery controls.

## 2026-07-19
- Added an Elora Decisions view that presents structured operational decisions in Elora's own notification format, complete with her image, reason, outcome, and supporting evidence. The same record can be previewed as an on-screen page item, toast, or email before external delivery is enabled.
- Memory lifecycle decisions now distinguish preparation from completed reclaim and state whether allocator cleanup produced an immediate measured RAM reduction. Decision history is bounded, persistent, and reviewable.
- Added a reviewed terminal-memory lifecycle for completed runtime work. Rebuildable caches enter a visible pending-reclaim state and are cleared by a lightweight background service within a bounded window, while durable reports and explicitly retained Virtual Memory artifacts remain available.
- Runtime Memory Governance now distinguishes pending terminal cleanup from active work and records the resulting cleanup and measured allocator-memory evidence.

## 2026-07-17
- Added a disabled shadow implementation for data-driven non-neural sentence construction. Elora first creates a semantic concept plan, then selects trusted words for governed grammatical roles using meanings, relationships, quality evidence, and reviewed examples rather than response-word lists embedded in code.
- Educational sentences are stored as token-to-sense and token-to-role evidence. They can support a choice but cannot be copied as complete responses.
- Runtime traces expose the candidate construction, selected word evidence, alternatives, and missing-language gaps while explicitly preventing the shadow result from changing Elora's governed response.
- The former hand-guided lexical assembler was removed from the active runtime and retained only as historical comparison evidence.
- The shadow stage remains disabled pending target database snapshot, explicit education-pack compilation, and deployed replay/resource review. No neural-model or governance authority changed.
- Added explicit resource controls for the new path: Admin Chat and the Lab Harness now share the CPU Governor scheduler, enforce bounded thread-CPU checkpoints, and release both CPU and memory reservations before any optional model handoff. The selector and educational data operations are independently visible in governance telemetry.

## 2026-07-16
- Stabilised shared NNLSL chat memory by making polling read-only, moving history into bounded row-based storage, removing heavyweight learning snapshots from popup refreshes, reducing the live message projection, and replacing full job/research hydration with lightweight status reads.
- Repeated reasoning turns and runtime-status reads now plateau below roughly 55 MiB in local process validation instead of growing with each response.
- Added a dedicated Memory Governance lease for direct non-neural interaction, with an absolute engine-process admission ceiling, sequential execution by default, five fail-closed pipeline checkpoints, immediate turn-terminal release, deterministic soft/hard breach handling, and configurable constrained-hardware limits.
- Quiet NNLSL interaction state now expires independently of whether the admin page remains open, and retained language/chat projections share a deterministic cache ceiling.
- Runtime Memory Governance and Elora's interaction trace now show NNLSL reservation, growth, release, idle eviction, breach, denial, and reclaim evidence without retaining conversation content in the controller.
- A fresh deterministic greeting completed in about 167 ms with a 50.3 MiB process high-water and no neural handoff.
- Restored simple Elora Interaction requests to the lightweight governed NNLSL route and prevented the legacy model queue from accepting that interaction mode.
- Added deterministic greeting interpretation and response generation without neural handoff.
- Reduced live Elora Interaction memory by replacing its full CORE-state build with a compact governed projection and adding explicit cache eviction on restart or operator absence.
- A fresh no-LLM interaction now peaks at about 55.9 MB; twelve repeated turns increased the first-turn high-water by only about 0.22 MB.
- Reduced NNLSL Lexicon interaction memory by using compact ranking records instead of retaining full educational entries during broad candidate selection. Detailed meanings and examples remain available when a specific entry is selected.
- Corrected runtime object reporting so linked management records are shown separately rather than being counted as duplicate active objects.
- Replaced high-frequency API telemetry serialization with a bounded, throttled structural estimate, reducing request-time CPU and memory churn under active admin and Lexicon traffic.
- Expanded Runtime Memory Governance with bounded parent-memory origin and trend evidence so unexplained engine memory can be separated from LLM/inference activity without silently enabling intrusive heap tracing.
- Fixed a public runtime-intelligence refresh path that loaded complete Adaptive Cache audit history and oversized research runtime evidence merely to produce small status summaries. Recent audit and research status reads are now bounded projections.
- Optimised the public latest-word evidence card to use a lightweight indexed Lexicon summary read instead of loading full educational records.

## 2026-07-14
- Expanded module-owned memory reporting so the runtime can distinguish active memory, correctly instrumented modules that are currently idle, and areas that still need wiring. Runtime State, model routing, inference discovery, provider calls, language learning, replay, and reflection now expose bounded ownership and deterministic cleanup evidence without retaining sensitive request content.
- Runtime resource views now receive a lightweight update when managed work starts, becomes idle, is paged, or is cleared. The redesigned admin header separates CPU, total runtime RAM, parent-engine RAM, peak usage, and sample freshness without continuously scanning host or worker inventory.
- Public Dashboard caches now declare their own retained memory estimates by component. Background refresh work appears only while active and is cleared when complete, while ordinary public reads continue using lightweight cached snapshots.
- Fixed a public dashboard inventory path that could read large runtime data files merely to count project lines. The inventory is now limited to source files, reads them in small fixed chunks behind a single cached build, and dashboard API hydration runs sequentially with a bounded live-telemetry request.

## 2026-07-12
- Memory Governance exports now request a current sequential snapshot, and the dashboard exposes snapshot capture time and cache age so operators can identify stale evidence.

## 2026-07-11
- Runtime State now serves as a read-only operational view of worker CPU, current and peak memory, I/O, placement, activity, and Governance evidence. Worker configuration and authority remain in Security. A new benchmark specification defines how Elora can learn conservative resource leases feature by feature before enforcing a fixed memory envelope.
- Extended Engine Health self-healing across the three Performance detail areas. SQLite and API Governance now use bounded disposable snapshot builds, check resource admission before starting, and only poll live when an operator requests it. Runtime Monitor suspends its feed while hidden and discards retained job and event data when closed. All three report their active lifecycle to Memory Governance and are released when the operator leaves or is absent.
- Security now has a dedicated Runtime Workers child page covering each registered worker's purpose, lifecycle, safety context, required RAM/CPU, configured source, and current state. Administrators can apply audited Auto, On, or Off policy to supported workers; planned and queue-owned workers remain read-only, and the deployment defaults now match bounded NNLSL CPU and batch limits.
- Non-Neural Language Synthesis learning is now governed as short on-demand work instead of a continuously resident worker. Elora checks memory and CPU admission, processes a bounded language batch, resumes from a saved cursor when more remains, skips unchanged data, and reports why the worker stopped plus its measured CPU and shared-process memory change.
- Corrected runtime self-healing so an expired admin-page presence lease clears only demand-driven dashboard work and does not stop active Observer research. Independent child processes are protected from bulk cleanup, externally stopped work reports the responsible reason, and Memory Governance now separates parent and child RAM/CPU with explicit ownership and lifecycle state.
- Observer research now ties each accepted request to its own cycle and managed process. New work can queue behind an active child instead of being rejected by its process lock. Elora detects abandoned run records, stops work that has made no progress within its bounded stage window, releases the associated memory declaration, and preserves Runtime Memory runs as a distinct dashboard category.
- Observer now uses the memory it needs while running. When a run finishes, Elora reviews whether its information is already safely stored, retains only a compact reusable artifact when justified, and otherwise evicts the completed process memory. Any retained Virtual Memory artifact has an automatic expiry.

## Release chronology

### 0.2.8 — Governance Provenance and Governed Interaction
- Governance Provenance and continuous TOCTOU evidence across retained sessions.
- Governed Testing Edge interaction and public-safe Elora Schematic reporting.

### 0.2.7 — Operational Threat Intelligence and Elora Decisions
- Always-on Threat Intelligence across Observer Research, anchored by the first independently captured deterministic finding from the `2026-08-06` monitored run.
- Evidence-backed investigation spanning observations, Findings, grouped Cases, reports, public summaries, and Governance relations.
- Continued Elora Decisions lifecycle, notification, and cross-module integration work with operator-readable authority, outcome, and uncertainty explanations.
- Completed release window: `2026-08-06` to `2026-08-26`.

### 0.2.6 — Constrained Runtime and Resource Governance
- Managed Runtime Memory, CPU Governance, bounded child execution, and deterministic terminal release for constrained systems.
- Governed NNLSL resource contracts, self-healing admin workloads, and explicit runtime ownership evidence.
- Introduction of Elora Decisions, plus early Threat Intelligence evidence and investigation foundations supporting the `0.2.7` operational focus.

### 0.2.5 — Public Runtime Presence and Dashboard Telemetry
- Runtime Governance visibility through the Inference Governor, with public-safe observe, reason, recommend, and govern framing.
- Public dashboard hardening so live runtime, proof, KPI, and model-routing evidence behave more like bounded snapshot consumers than expensive request-time generators.
- Reviewer/operator explainability for Governor decisions without introducing runtime mutation on the public surface.

Context for this phase:
This line moved the public side of Elora from a runtime-status display toward a more legible governance evidence surface. The main work was making the dashboard easier to interpret, making Governor recommendations understandable to reviewers, and reducing the risk that public visibility features would create avoidable load or reveal implementation detail that does not belong on an open surface.

## 2026-07-10
- Long-running Observer research can now be checkpointed into persistent Elora Virtual Memory when its time and RAM thresholds are met. Elora evicts the live process, allows an explicit resume from saved cycle progress, and removes the checkpoint when it is no longer needed.
- Server-based Observer research now runs in disposable managed processes, allowing large temporary research memory to be physically discarded when a run finishes. Memory Governance distinguishes measured RAM from module declarations and records Observer's measured peak before release.
- Observer now stops optional post-run learning maintenance if it exceeds a bounded timeout, allowing completed research memory to be released instead of remaining live behind a finished report.
- Expanded Elora's runtime self-healing beyond Echo, Zombie Watcher, and PhyOS to Engine Overview and Performance.
- Expensive aggregate work can now run in a bounded child process. If it hangs, Elora terminates it, releases its managed state, stops passive page refresh, clears the page's transient work, and informs the operator.
- Added a reusable admin self-healing controller so future modules can adopt consistent request deadlines, cleanup, release, retry, and Elora notification behaviour.
- Normal navigation cleanup remains silent; intervention notifications are reserved for failures and timeout-driven stops.
- Added operator-presence awareness to runtime self-healing. Admin tabs now hold short leases; after the final tab closes, logs out, or expires and a grace period passes, Elora clears only demand-driven admin processes and caches that no longer serve an operator.
- Autonomous workers, active research, and public services are preserved. Returning operators receive an Elora notification describing the cleanup, and Memory Governance exposes the current presence and reclaim state.
- Added a fail-closed guard for the Elora Echo overview dashboard.
- If Echo overview data cannot load, the page now stops retrying in the background and shows a reportable error instead of remaining stuck on loading data.
- The memory-heavy Echo overview build now runs in a separate child process with a hard timeout, so a stuck load can be terminated and discarded instead of keeping memory tied up in the main admin process.
- Failed Echo overview loads now trigger cleanup for the managed Echo overview state so retained memory can be released after the failed request unwinds.
- The dashboard aborts active Echo fetches, clears chart surfaces, and releases Echo overview state when the failure circuit opens.
- The admin dashboard now includes a reusable Elora notification toast with the configured Elora avatar, so resource interventions can be surfaced consistently to operators.
- Echo uses that toast to tell the operator when loading has been stopped, including when the isolated child process was terminated.
- Operators can retry intentionally by changing an Echo filter or reopening the page, but passive failure no longer keeps the page refreshing repeatedly.
- Added regression coverage for the safe-error path, subprocess timeout termination, notification surface, and retry-stop behaviour.
- Extended the same managed-module fail-safe pattern to Zombie Watcher, PhyOS Dashboard, and PhyOS cycle options.
- These Engine Health modules now declare resource intent before expensive work starts, run heavier build steps in isolated child processes, and return bounded stopped/error payloads if loading fails or times out.
- Zombie Watcher and PhyOS now release their managed resources and show an Elora notification when loading is stopped, rather than continuing to refresh or hold memory after a failed build.
- Improved Elora notification visibility so intervention toasts have an opaque background and stay above admin dashboard content.
- Observer Research runs now register live managed memory only while the runner is active, then release it when the run completes, fails, or is cancelled; completed reports remain available from persistent storage rather than staying resident as live services.
- Observer report completion now uses a bounded learning-maintenance pass and performs a measured runtime-memory reclaim after queued run data is no longer live.
- Shared process-memory estimates for in-process workers are shown as estimates rather than being added together as separate allocations, preventing misleading managed-memory totals.
- Runtime Memory Governance now records module-reported RAM, observed runtime RAM, host memory context, and recent cleanup history so operators can identify RAM-heavy modules even after they have been cleared from the live pool.
- The Memory Governance dashboard now surfaces live module usage and recent cleanup events in a lighter registry-based view rather than relying on deep runtime scans.
- Added the first persistent binary virtual-memory layer under Runtime Memory storage. Eligible modules can checkpoint restart-safe state to disk before releasing RAM, while integrity checks, quotas, and explicit module eviction keep the accounting honest.
- Persistent virtual pages remain available after an engine restart and their disk usage is visible in the Memory Governance and Runtime Memory storage views. Automatic paging remains off until each module has a tested restore contract.

## 2026-07-09
- Added first-pass worker self-reporting for Runtime Memory Governance.
- Managed runtime workers can now declare their requested memory, requested CPU, enabled/disabled state, and lifecycle posture to the central governance layer before they run.
- Memory Governance visibility can therefore rely more on module-reported ownership and less on expensive runtime discovery work.
- Disabled or deferred workers remain visible with requested-resource metadata, helping operators understand which modules want memory even when those modules are not currently active.
- Active workers are treated as resident/protected, while idle or inactive worker records remain suitable candidates for future cache or virtual-memory handling.
- Worker lifecycle updates now flow through lightweight control-plane signals rather than adding another background scanner.
- Governance summaries now count module-reported worker resources in attribution and instrumentation status, so reported workers are not still shown as missing from the memory map.
- This supports the longer-term direction of running Elora on tighter-memory systems by making module admission and runtime-resource decisions explicit before work starts.
- Added regression coverage for worker resource declarations, admission records, lifecycle heartbeats, and idle-worker eligibility in the managed memory pool.

## 2026-07-07
- Added a shared Observer Evidence Core for report generation.
- Standard Observer, Runtime Memory Comparison, and Public Evidence reports can now expose the same baseline evidence shape before their specialized deep-dive sections.
- The shared core includes token accounting, runtime timing, Runtime Memory pipeline timing, resource pressure, and stage-level metadata.
- Research dashboard report pages and exported reports now show the same core evidence, so reviewers can compare normal Research runs and Memory Comparison runs with a consistent token/runtime/resource ledger.
- Runtime Memory Comparison reports keep their backend and memory effectiveness analysis, while normal Observer reports gain the shared evidence baseline.

## 2026-07-06
- Improved Observer Runtime Memory evidence report usability.
- Prompt and response comparisons now use readable evidence cards with scrollable excerpts instead of oversized comparison tables.
- Report sections now explain what is being measured, including the distinction between memory lookup time, model runtime, token volume, and behavioural evidence.
- Experiment Health now populates from available comparison evidence when older report payloads do not already include a health summary.
- Public/exported reports and in-dashboard reports now use the same prompt/response evidence layout for Runtime Memory comparisons.
- Dashboard token totals now include Memory Observer processing evidence where available, including observer-token, memory-context-token, and processed-token totals.

- Added a reusable Observer Governance Evidence framework for report generation.
- Observer reports can now describe which governed runtime state was assembled, why it was selected, whether validation passed, whether required state was missing or unavailable, how relationships were traversed, and whether the runtime stayed inside its intended authority boundary.
- Standard Observer, Runtime Memory Comparison, and Public Evidence reports now share the same governance evidence structure instead of treating governance as a Runtime Memory-only feature.
- Research dashboard report pages now show Governance Evidence directly, so internal review does not require downloading an HTML export.
- Runtime Memory Comparison reports can now compare governance evidence across backend/mode rows as another dimension alongside memory timing, behavioural telemetry, and resource evidence.
- Public reports expose governance metadata only: loaded/missing/stale/unavailable status, validation status, relationship counts, authority status, timings, and confidence.
- Public reports continue to exclude prompts, guardrail text, policies, runtime memory contents, user/session memory contents, operator notes, internal instructions, and raw runtime internals.
- Added a concise Governance Verdict so reviewers can quickly see whether the runtime evidence supports trust in the governed state that was intended for execution.
- Added regression coverage to keep governance evidence present across internal and public report renderers.

## 2026-07-04
- Expanded Observer Runtime Memory comparison exports into a public-safe engineering evidence report.
- Public reports now include Evidence Highlights, Engineering Interpretation, Experiment Health, Evidence Quality, Execution Environment, Benchmark Configuration, Reproducibility, statistical summaries, and lightweight visual comparisons.
- The report is now versioned as an Observer Evidence Report so future Observer research scenarios can reuse the same public evidence structure.
- Host hardware, execution environment, runtime metadata, storage metadata, accelerator flags, and resource statistics are separated more clearly for reproducibility.
- The report describes what was tested, how it was tested, where it was tested, and what was observed, while preserving the boundary around prompts, injected memory, raw guardrails, filesystem paths, secrets, stack traces, and private runtime notes.
- Runtime Memory evidence is now separated more clearly from inference timing and behavioural evidence so reviewers can distinguish memory pipeline behaviour from model generation behaviour.
- Report wording remains evidence-based and avoids claiming that any memory backend is superior unless a measured experiment supports that conclusion.
- Visual comparisons now use consistent categories for memory, behaviour, resources, and runtime without relying on external libraries.
- Final report polish reduces avoidable runtime placeholders, improves local runtime/version detection where available, adds behaviour chart coverage for stability and drift, adds an evidence fingerprint, and keeps public stage detail concise with expandable full detail.
- Added regression coverage to keep public evidence sections present, redacted, and able to render large merged comparison reports without dropping stages.

## 2026-07-02
- Added the first Runtime Memory binary-fragment research prototype.
- Runtime Memory now has a dedicated storage area so editable Markdown source, compiled binary fragments, SQLite comparison data, and benchmark exports can be inspected separately from other engine data.
- Markdown remains the source of truth, while compiled `.bin` fragments provide an experimental runtime representation for deterministic context assembly.
- The prototype compares Markdown, SQLite, and binary memory backends against the same source information and reports latency, consistency, guardrail/persona adherence, context size, and storage footprint.
- The benchmark explicitly avoids claiming that binary memory is faster or better until larger cold-start, warm-cache, and hardware-specific evidence exists.
- Added operator tooling for compiling, validating, rebuilding indexes, viewing statistics, exporting benchmark datasets, and running the comparison benchmark.
- Refactored the Runtime Memory implementation into smaller production-shaped modules before live use.
- Added a standalone public reference project for other builders and researchers who want to test or adapt the Runtime Memory Pipeline idea independently.

## 2026-07-01
- Added a follow-up database-pressure hardening pass focused on keeping background dashboard/admin warm work bounded over time.
- Reduced repeated research history hydration for run summaries by sharing one read path for related summary data instead of loading overlapping detail twice.
- Tightened diagnostic scan limits for research engine-health views so recovery and investigation surfaces remain bounded during unstable periods.
- Improved cache identity for parameterized engine-health views so cached diagnostic responses better match the requested view shape.
- Retired a live admin-facing legacy repair route from the normal request path while preserving controlled repair capability outside the public/admin surface.
- Reduced duplicate active/queued research reads across dashboard and observer surfaces by sharing a bounded activity snapshot.
- Reduced repeated observer-stage history reads by moving related summary extraction onto a bulk read path.
- Kept research utility views request-cached while avoiding unnecessary background warming after those pages are visited.
- Removed an unused future-route placeholder after confirming it was not part of the active route surface.
- Kept Elora Core and Runtime Intelligence admin views request-cached while avoiding extra background warm work from normal page visits.
- Reduced unnecessary cache variants by normalizing view parameters before serving cached Elora Core and Runtime Intelligence responses.
- Removed older retired/audit-only code paths from the active tree after confirming they were no longer imported by live routes or tests.
- Made normal admin visibility pages avoid recurring background warm jobs, leaving cached views on demand unless warm scheduling is explicitly enabled.
- Reduced research dashboard retry pressure by making run-list loading less likely to abort and immediately issue a second database-backed request.
- Added polling overlap guards for research runner status/watchdog reads so slow responses cannot stack repeated backend work.
- Reduced routine admin shell API pressure by keeping health checks side-effect free, moving full posture/config reads to explicit surfaces, and caching lightweight shell badge/config data.
- Added a bounded operator-facing API budget view that groups services by type and shows managed limits/recommendations from existing runtime telemetry without adding per-service polling.
- Added read/write/commit visibility to SQLite pressure telemetry so operators can identify database I/O pressure before applying stricter limits.
- Added an Engine Health performance hub so database I/O, API governance, and runtime-monitor detail are opened deliberately from one lightweight snapshot instead of being treated as one large default view.
- Grouped Runtime State into operator tabs so the existing runtime evidence is easier to inspect without adding new polling or backend fan-out.
- Changed the new performance/pressure surfaces to start idle and load only after an operator action, with opt-in live refresh that stops when the page is no longer active.
- Added passive SQLite runtime intelligence that checks total pressure deltas and only focuses on detailed caller/path evidence when a spike is detected.
- Tightened shared SQLite connection handling so scoped helper usage closes connections at the end of the block.
- Added a second pressure-hardening pass for runtime-state and cognitive-continuity loops so repeated status views and idle worker checks avoid unnecessary database writes.
- Reduced repeated admin/config/research read pressure by lengthening existing short-lived caches and reusing identity data already loaded for admin session checks.
- Added regression coverage around read-only idle worker checks, unchanged runtime-state persistence, one-time schema setup, and SQLite handle cleanup.
- Added focused regression coverage for bounded API warm-view behaviour.

## 2026-06-30
- Reduced avoidable SQLite connection pressure across boot-time and frequently polled runtime/admin paths by ensuring repeated state-store setup work is guarded per database path instead of rerunning on every short-lived access.
- Hardened runtime database tuning so path-level setup is not repeatedly issued for the same SQLite files during normal operation.
- Reduced authenticated admin request write pressure by caching short-lived identity/session checks and throttling routine `last seen` updates.
- Added clearer SQLite pressure attribution so operators can identify which code paths still drive high connect counts, not just which profile or database file is active.
- Followed the new caller attribution into the next hot paths by reducing repeated research schema checks, reusing continuity diagnostic reads more efficiently, and caching resolved database paths for high-frequency stores.
- Added short-lived read caching for repeated state and research summary reads during dashboard/status refreshes, plus schema-bootstrap guarding for Elora CORE storage.
- Added a clearer optimization layer for dashboard/admin refreshes: shared research snapshots for overlapping dashboard facts and a lazy per-request admin metadata snapshot for repeated admin settings reads.
- Followed live telemetry after the optimization pass by guarding admin schema bootstrap once per process, removing overly broad admin metadata preloading from generic admin polls, and caching research run list reads during abort/retry loops.
- Added follow-up Fabric storage hardening so routine worker/host heartbeat evidence is retained more selectively and repair/replacement workflows are safer around live SQLite sidecar files.
- Hardened the research dashboard against heavy all-time history reads by keeping summary work bounded, avoiding background warming of expensive dashboard aggregates, and coalescing duplicate cache builds during abort/retry loops.
- Added focused regression coverage for the connection-pressure reductions and observability improvements.

## 2026-06-25
- Expanded the public runtime/dashboard narrative around the Inference Governor so visitors can follow an `Observe -> Reason -> Recommend -> Govern` flow instead of starting from raw technical telemetry.
- Added a dedicated public-safe `Runtime Governance` panel for interpreted Observation, Recommendation, Runtime Health, Research State, Active Policies, Recent Decisions, and bounded Operator Actions visibility.
- Improved public decision explainability so recent Governor decisions now read as interpreted evidence reports with clearer reasoning, expected outcomes, confidence, and safety-bound policy posture.
- Preserved the public boundary by keeping mutation disabled and hiding raw operational identifiers, topology details, and developer-only evidence behind collapsed review layers.
- Added a lighter-weight governance evidence API path so interpreted Governor state can be read without forcing heavier KPI, proof, or model-routing rebuild work.
- Split dashboard section refresh into more controlled sequenced rebuild behavior so public-safe evidence refreshes do not fan out into avoidable concurrent rebuild pressure.
- Added section-index/freshness visibility so reviewers can understand when dashboard evidence is ready, restored, queued, warming, or pending without mistaking placeholder state for live evidence.
- Tightened proof and continuity presentation so empty or placeholder payloads no longer overwrite more meaningful preserved evidence during refresh windows.

## 2026-06-23
- Continued hardening the public dashboard as a snapshot-consumer surface rather than a request-time generator, reducing the chance that one public visit triggers unnecessary full evidence rebuilds.
- Improved section-level freshness and hydration handling so KPI, proof, and model-routing evidence can restore independently and explain their state more clearly to reviewers.
- Added stronger public review context around the dashboard to explain the runtime safety boundary, the purpose of the surface, and why the evidence shown matters.
- Expanded public-safe Inference Governor visibility with clearer CPU/runtime observability framing, benchmark progress wording, and bounded detection evidence suitable for later optimization research.
- Added public-safe cycle-timing/reporting milestone coverage so Observer runtime analysis can be discussed as stage-timing evidence without exposing internal implementation paths.

## 2026-06-22
- Moved the public dashboard further toward restored-snapshot and fail-soft behavior so populated evidence is preserved during cold starts, pending refreshes, and partial backend rebuild windows.
- Reduced startup and hydration contention by separating lighter public telemetry from heavier dashboard evidence sections and allowing those sections to recover asynchronously.
- Added public-safe visibility for the Source of Truth -> Snapshot -> Dashboard Display direction so the dashboard can be understood as a consumer of governed evidence rather than the producer of it.

## ------------- 0.2.4 --------------
### Release Focus
- Constitutional governance baseline plus cognitive substrate expansion.

Context for this phase:
This line of work combined three threads that matter together: strengthening governance boundaries around interaction and symbolic learning, preserving historical research/runtime evidence during rebuild activity, and making more of Elora's internal learning and runtime posture legible through public-safe surfaces. The result was not just new features, but a cleaner explanation of how Elora learns, how she is constrained, and how continuity is preserved when subsystems have to be repaired or restructured.

## 2026-06-18
- Reworked the public runtime dashboard monitor into a more terminal-like governed evidence surface with a dedicated `Model Runtime Monitor` replacing the earlier static center placeholder.
- Added a bounded runtime evidence panel capable of showing public-safe request/output excerpts, decision state, intervention reasoning, compaction posture, and Adaptive Cache status in one live area.
- Tightened watcher behavior so the live stream reads more like an operator terminal:
  - chronological append flow
  - overflow-only auto-follow
  - single-line terminal-style event rows
  - stronger emphasis for `Decision` and `Intervention` evidence
- Improved watcher evidence retention so refusal/clarify/governance outcomes remain visible even after the monitor falls back into maintenance or learning telemetry.
- Reduced duplicate maintenance/cache chatter in the watcher so the stream stays focused on meaningful runtime evidence instead of repeating the same cache update in multiple forms.
- Added a compact inline runtime summary strip (`Model | Stage | Decision | Intervention`) to reclaim vertical space for the live stream.
- Added a header-level `LIVE` indicator beside `Runtime Evidence` and removed browser-specific CSS causing Firefox client-side warnings.
- Expanded the public-safe Inference Governor milestone track with benchmark and runtime-detection progress, including:
  - model-aware CPU benchmark lane direction
  - repeated-run comparison posture
  - clearer stock-runtime observability boundaries
  - improved operator readability for benchmark/detection evidence

## 2026-06-17
- Expanded the public homepage into an auto-refreshing governed KPI dashboard with:
  - HCU topology preview
  - Cognitive Pulse runtime rail
  - grouped KPI sections
  - proof panels
  - embedded changelog/about technical disclosure surfaces
- Hardened current-job runtime telemetry so the dashboard can more accurately prefer:
  - active stage token totals
  - cumulative run totals for completed research-linked jobs
  - narrower live queue interpretation when stale queued rows exist
- Expanded runtime-summary visibility with public-safe context posture including compaction ratio, inflight compute-saved percentage, supported context window, and inflight context usage when available.
- Added research-step fallback extraction so context-compaction and related runtime evidence can still surface even when flat job-level counters are incomplete.
- Expanded the Project Snapshot view with a datastore inventory summary covering grouped public-safe roles across control plane, runtime, research, learning, and cognition.
- Added public-safe milestone coverage for the revised Observer intervention-measurement direction where efficiency, recovery, and quality are treated as separate reporting dimensions instead of one raw compute delta.
- Added early public-safe milestone coverage for the Inference Governor detection and observability lane, including host/runtime posture visibility and a dedicated review surface for later CPU-aware optimization research.

## 2026-06-16
- Formalized the Inference Governor as a distinct execution-governance boundary between AI Runtime cognition and infrastructure/control-plane behavior.
- Added milestone coverage for explicit Governor contracts, adapter seams, feature flags, and runtime snapshot helpers so execution policy can be observed through one cleaner boundary.
- Added public-safe Governor UI/status visibility milestones covering queue/model/latency posture, inflight state, compatibility posture, and bounded compute-efficiency context.
- Added CPU profiling architecture milestone coverage for future observability-first execution research, including TTFT, total runtime, per-vCore CPU use, RAM pressure, and memory-bandwidth context.

## 2026-06-15
- Expanded the governed communication-foundation pack into a structured symbolic foundation with `84` approved single-word items for early pack-only operator interaction.
- Added public-safe symbolic-layer scaffolding so pack-driven operator replies can be assembled through bounded template rules rather than loose fragment ordering alone.
- Added anchor/template groundwork for deictic reference, scoped term meaning, and stricter symbolic status replies during non-neural operator communication trials.
- Moved passive NNLSL signal learning further away from live operator vocabulary by storing observed terms as review candidates instead of writing them straight into the active lexicon.
- Archived the previous direct-write passive lexicon backfill path for audit reference while keeping the new governed candidate-review boundary live.

## 2026-06-14
- Tightened operator communication governance so bounded symbolic replies no longer fall back to menu-style interpretation prompts during ambiguous operator exchanges.
- Hardened live lexicon sourcing for operator communication so governed/manual language sources are favored over stale or automatically accumulated residue from earlier learning passes.
- Changed automatic lexicon backfill posture so newly observed language stays in draft review state until explicitly promoted through governed operator pathways.
- Added public-safe milestone coverage for retiring legacy interpretation-menu behavior from the active operator path while preserving audit/reference continuity.
- Fixed a runtime-intelligence cutover issue where a newly created empty runtime-learning store could be preferred over a populated legacy store, causing CORE runtime-intelligence surfaces to show zeroed learning totals despite preserved history.
- Added regression coverage and deploy-path guidance so runtime-intelligence history remains visible across storage-domain migration and rename states.

## 2026-06-13
- Restored research KPI reporting across rebuilt environments by combining live telemetry with preserved read-only historical archive totals instead of treating rebuilt stores as empty new histories.
- Expanded public-safe runtime totals so archive-backed research evidence can contribute to long-horizon counts for runs, steps, runtime, tokens, savings, interventions, and successful repairs while active-job state remains live.
- Added historical research archive milestone coverage for preserved runs, reports, model exams, and exportable cycle bundles under isolated read-only posture.
- Broadened research visibility so governance-linked runtime work remains visible even when primary research storage is degraded or mid-rebuild.

## 2026-06-12
- Added explicit pause/resume boundaries for autonomous lesson execution so manually stopped training does not silently re-arm.
- Added communication-foundation language-pack import milestone coverage for governed lexicon bootstrap workflows and bounded symbolic vocabulary activation.
- Expanded split-store fallback and cleanup milestone coverage so governance, audit, runtime, memory, and related stores can be reconciled away from legacy persistence with a safer migration posture.

## 2026-06-08
- Tightened autonomous communication training so early background lessons stay on greeting-foundation work until stable retained basic greeting memories exist.
- Added stronger symbolic communication-memory retention for passed training lessons, including learned token/meaning structure needed for later reuse rather than only prompt/response storage.
- Added greeting-foundation progress visibility in both Training & Education trials and Runtime State, including curriculum focus, stable greeting-memory count, and latest retained greeting-memory id.
- Improved training-worker runtime summaries so communication-memory and greeting-foundation posture can be checked directly during soak/review.

## 2026-06-05
- Added dedicated training-and-education worker visibility milestones across Runtime State and the public-safe dashboard so symbolic lesson progression can be observed without exposing operator content.
- Added normalized training-worker summary signals for dataset, lesson mode, difficulty, education stage, score/pass posture, retained communication promotion, and dominant bounded failure reasons.
- Added public-safe training worker placement/resource posture coverage including current vCore/cpuset selection plus RAM and I/O snapshots.
- Improved runtime worker grouping/readability so language-expression training workers appear as a first-class `Training + Education` family rather than a generic internal bucket.
- Improved training-cycle runtime interpretation so completed lesson items and queued lesson work are reflected more accurately in worker activity posture.
- Added symbolic interaction provenance milestone coverage so bounded replies retain learned-fragment attribution, source artifact family, and phrase-level provenance for operator audit visibility.
- Added non-neural-first interaction policy telemetry milestone coverage so LLM avoidance posture is explicit and reviewable rather than inferred indirectly.
- Added governed admin-chat alignment milestone coverage so the main popup chat returns to the Elora interaction path while direct diagnostics remain a separate bounded surface.

## 2026-05-30
- Added Cognitive Process Supervisor milestone coverage so replay, reflection, and recurrence continuity work can be monitored as a coordinated governed process family rather than as isolated background loops.
- Improved public-safe runtime interpretation of continuity-worker health, replay intake, and bounded learning progression during live operation.

## 2026-05-29
- Added replay-score backfill hardening milestone coverage so preserved continuity sets recover more gracefully when older score fields have degraded or become low-information.
- Added continuity placement-policy and safe-zone benchmarking milestone coverage so worker rollout can be reviewed against safer placement envelopes before broader execution increases.
- Expanded public continuity visibility with more coherent process-isolation and worker-card framing suitable for dashboard interpretation without exposing sensitive internals.
- Added maturity milestone coverage for reflection, recurrence, consistency, and promotion-gate surfaces so continuity health is reviewable through bounded telemetry rather than opaque queue state alone.

## 2026-05-27
- Added a separate P3 integrity/system worker-setting milestone track to strengthen learning safety and runtime stability through planned integrity audit, consistency, worker-health, and bounded recovery workers.
- Added planned runtime-inventory anchors for these integrity/system workers so readiness posture can be surfaced before execution rollout.
- Added autonomous-continuity milestone coverage for bounded reflection/recurrence worker visibility in Runtime State, including throughput, lag, and replay-safe health signals.
- Added continuity backlog-risk milestone coverage with healthy/elevated/critical posture and explicit stalled/lagging/zero-throughput counters.
- Added public-safe autonomous continuity proof milestone coverage in dashboard telemetry (`autonomous_continuity`) with sanitized progression metrics only.
- Added public learning-presence milestone coverage where the Cognitive Pulse shifts to learning tone during active continuity learning and the insights panel switches from execution-focused to learning-focused cards.
- Added learning-momentum badge milestone coverage (idle/healthy/elevated/critical) for clearer public interpretation of active learning posture.
- Added public proof-panel expansion milestone coverage with a dedicated Autonomous Continuity proof card.
- Updated public KPI runtime-unit milestone coverage so Total Research Runtime is shown in hours instead of seconds for clearer long-horizon readability.
- Added continuity hygiene milestone coverage with bounded backlog rehydration and stale continuity-artifact lifecycle cleanup posture.
- Added continuity-runtime visibility milestone coverage where replay/reflection/recurrence/hygiene workers are surfaced together for easier operator interpretation.
- Added worker-inventory governance milestone coverage with explicit functional grouping, rollout-phase tagging, governance-gate posture, and CPU-cap readiness markers.
- Added P3 continuity-expansion milestone anchors (planned/disabled) for replay relevance, lexicon drift, continuity compaction, and runtime resource optimization tracks.
- Added Runtime State navigation/readability milestone coverage with grouped worker views and faster section-jump controls.

## 2026-05-21
- Added the first public runtime KPI surface foundations around HCU topology preview, Cognitive Pulse, and grouped public-facing runtime interpretation.
- Marked the homepage direction change away from a generic landing-page hero and toward a public-safe operational schema showing governed runtime, research, and learning presence.

## 2026-05-28
- Added runtime scheduler decision-audit milestone coverage with durable bounded decision logs and summary counts (total/allowed/blocked) to support safe decision-only rollout before constrained execution.
- Added Runtime State scheduler-visibility milestone coverage so operators can see scheduler mode, recent decision timing, reason-code context, and blocked reasoning in one panel.
- Added live decision-emission milestone coverage where replay worker cycles now append decision-audit records continuously (including idle/queue-empty cycles) for reliable scheduler heartbeat visibility.
- Added scheduler guardrail milestone coverage with explicit stale-heartbeat and unexpected blocked-reason spike checks surfaced in runtime telemetry before constrained fan-out phases.
- Added decision-only soak activation milestone coverage with live guardrail pass-state telemetry to support day-2 go/no-go review.
- Added constrained-pilot milestone scaffold with explicit move-cap, cooldown, rollback-switch, and simulation-only controls before execution-path rollout.
- Added P0 worker-fanout observability milestone coverage by expanding runtime worker telemetry with placement and execution fields (`mode`, `pid`, `cpuset/vCore`) plus read/write throughput and IOPS indicators.
- Added host resource context to runtime worker summary (per-core CPU, iowait, and related pressure indicators) to support safe pre-fanout scheduling analysis.
- Updated Runtime State worker tables with Phase-0 fanout-ready columns so both current workers and planned P3 worker families can be surfaced under one contract.
- Added continuity-state consistency shadow-worker milestone coverage with bounded diagnostic checks for queue/lease health and replay-stage consistency posture before constrained fanout moves.
- Added historic cognitive-experience requeue milestone coverage so previously deferred continuity events can be reintroduced in bounded batches for governed learning progression.
- Added emergence-monitor operator-feedback milestone coverage with persistent action outcomes, dismissible success/failure toasts, and a short auto-refresh countdown for clearer live-state interpretation.
- Added queue-movement visibility milestone coverage with lightweight delta reporting (queue depth, queued total, consumed total) between refresh cycles.
- Added admin route-hardening milestone coverage to ensure cognitive-experience queue actions resolve through the intended admin-governed path instead of generic API fallback behavior.

## 2026-05-20
- Added constitutional-governance baseline milestone coverage with immutable root posture, signed policy-version change flow, role-gated approvals, and emergency-lock controls.
- Added constitutional fail-closed interaction milestone coverage where memory influence is withheld under degraded/unavailable governance dependency posture.
- Added memory lifecycle-governance milestone coverage replacing hard-delete behavior with tombstone-only transitions while preserving continuity/audit evidence.
- Added operator memory-consent milestone coverage with per-operator/profile opt-in, retention/classification controls, and consent-aware runtime access behavior.
- Added governed cognitive-artifact substrate milestone coverage for dream/self-memory/response-seed/lexicon-response records with role-gated admin APIs, hash-chain event lineage, and fail-closed write posture before emergence rollout.
- Added governed emergence rollout-phase milestone coverage (`shadow`, `advisory`, `constrained_execution`) with explicit phase-gated capability posture rather than implicit runtime promotion.
- Added constitutional policy-change governance milestone coverage with propose/approve/reject/rollback workflows and replayable audit chronology for policy evolution.
- Added dependency-readiness and lock-state milestone coverage so governance dependencies can hard-block write-capable emergence posture when evidence requirements are not satisfied.
- Added constitutional hash-anchoring milestone coverage for policy snapshots and governance events to strengthen tamper-evident review continuity.
- Added role-separation milestone coverage for constitutional operations so higher-impact governance mutations remain scoped to authorized approval tiers.
- Added cognitive-artifact registry maturity milestone coverage with stronger lineage framing for artifact parent/child relationships and lifecycle-state transitions.
- Added dream-fragment self-edit safety milestone coverage where amendment behavior remains sandboxed, non-authoritative, and bounded by constitutional write posture.
- Added autonomous dream-amendment proposal milestone coverage where amendment intent can be formed in degraded conditions but persistence remains blocked until governance posture is healthy.
- Added deterministic lexicon-only interaction milestone coverage (no-LLM path) for bounded response synthesis under governed interaction mode.
- Added symbolic self-construction gate milestone coverage so dream-fragment writes require explicit worthiness scoring and can be skipped with explainable decision metadata.
- Added cognitive worker v1 milestone coverage for opportunistic, score-bounded runtime synthesis that remains proposal-first under blocked governance posture.
- Added cognitive worker request/priority governance milestone coverage for bounded queue/request behavior, cooldown budgets, and controlled threshold-lowering via governed priority boosts.
- Added cognitive worker cross-runtime experience queue milestone coverage so governance/research/runtime anomalies and learning events can feed bounded cognitive synthesis opportunities.
- Added emergence-monitor load-readiness milestone coverage with explicit go/no-go stage semantics and safety reason codes for operator interpretation.
- Added cognitive-substrate navigation/readability milestone coverage across CORE surfaces for clearer operator access to constitutional identity, emergence monitoring, and artifact-kind views.
- Added replay/trace metadata expansion milestone coverage for cognitive and symbolic decisions so blocked/persisted outcomes are auditable across interaction flows.
- Added public-safe operator-surface milestone coverage for Cognitive Worker controls and queue-state visibility in emergence monitoring workflows.
- Added regression-hardening milestone coverage across constitutional, cognitive-artifact, and interaction-runtime paths for blocked-write, healthy-write, and proposal-only behavior continuity.

## 2026-05-19
- Added Elora CORE learning-dashboard default milestone coverage with KPI-first posture and direct evidence inspection workflow.
- Added deterministic learning-KPI aggregation milestone coverage for health composites, lexicon growth windows, validation ratios, trust-tier mix, method usage, and worker posture signals.
- Added scoped nested-sidebar milestone coverage for area-focus navigation and persistent grouped stacks in CORE.
- Added classical-method impact telemetry milestone coverage tied to NNLSL method chains (Markov/n-gram, evolutionary optimization, semantic translation, routing, and classical reasoning).
- Added KPI derivation hardening milestone coverage with improved worker-state interpretation and bounded backfill behavior when primary interaction traces are sparse.
- Added public-homepage KPI restructure milestone coverage with grouped runtime/research/governance/learning categories and stronger production-style metrics.
- Added trend-surface milestone coverage using bounded current-window vs prior-window comparisons for clearer movement interpretation.
- Added governance rollup milestone coverage for bounded all-time decision/clarify totals in public status surfaces.
- Added HCU preview UX-readability milestone coverage with cleaner inactive-state wording, topology-focused surface metrics, and subtle preview motion cues.
- Added runtime-summary consistency milestone coverage for queue-depth and token-card behavior under empty/stale research-edge conditions.

## ------------- 0.2.3 --------------
### Release Focus
- NNLSL deterministic method-chain and bounded pre-helper governance contracts.

## 2026-05-18
- Added NNLSL deterministic-method milestone coverage for bounded semantic translation, Markov/n-gram synthesis, and evolutionary optimization tracks with replay-stable method evidence.
- Added method-router milestone coverage for deterministic arbitration across classical method candidates with stable tie-break and hash contracts.
- Added replay-determinism hardening milestone coverage with precision/normalization contracts for method outputs and stable cross-run evidence comparison.
- Added explain-verify closure milestone coverage for unknown/ambiguous outcomes, including explicit follow-up context signals and runtime trace visibility.
- Added trust-tier semantics milestone coverage with canonical confidence tiers carried across runtime evidence surfaces.
- Added bounded HCU resource-contract milestone coverage for pre-helper eligibility, runtime-priority framing, and deterministic fallback posture when contracts are not satisfied.
- Added operator-documentation and panel-routing milestone coverage for ML/NNLSL technique visibility and direct handbook jump-link access from interaction surfaces.

## ------------- 0.2.2 --------------
### Release Focus
- Security and readiness hardening across startup, policy gates, and operator controls.

## 2026-05-14
- Added startup code-health milestone coverage with a dedicated bring-up validation phase that checks source integrity before full admin navigation release.
- Added startup safety-gate milestone coverage so required code-health failures can hold setup posture in blocked state until resolved.
- Expanded startup progress-page milestone coverage with explicit code-health status and code-error visibility during warmup hold.
- Expanded Runtime Intelligence milestone coverage with startup code-health memory signals in summary and startup interpretation surfaces.
- Added operator control milestone coverage for startup code-health enable/require posture and bounded scan limits.
- Added startup code-health regression-test milestone coverage for failure detection, disabled-mode behavior, and required-gate blocking semantics.

## 2026-05-13
- Added persistent Elora reasoning visibility at the top of admin pages so deterministic decision/method context remains visible across navigation.
- Added cross-page interaction-trace continuity so method context can recover after page transitions without waiting for a new chat response.
- Added explicit handoff-explainability milestone coverage where Elora can report that an LLM attempt was rejected and continue with deterministic fallback output.
- Added interaction-handoff observability milestone coverage with richer rejection/candidate metadata for replay/audit review.
- Added security-surface modularization milestone coverage for separated API policy controls and safer admin/public boundary handling.
- Added operator readiness milestone coverage with a structured capability matrix for missing prerequisites and gate posture visibility.
- Added top-level Security surface milestone coverage so security controls/readiness are first-class navigation instead of nested settings tabs.
- Added feature-gate enforcement milestone coverage for selected high-risk admin actions (Fabric setup, SMTP controls, governance policy mutations, and local workerhost deployment) so functionality can remain visible but blocked until requirements are met.
- Added capability-transition notification milestone coverage so operators receive explicit readiness-state changes in active notifications.
- Added local workerhost policy-gate milestone coverage requiring explicit enablement before local Docker-socket deployment actions are allowed.
- Added staged MFA rollout milestone coverage with disabled-by-default policy controls, role-scoped enforcement toggles, and operator-facing readiness visibility.
- Added startup hardening milestone coverage with restart-bound admin session revocation controls, first-privileged-login startup reporting, and warmup hold behavior to reduce avoidable operator load during engine bring-up.
- Added key-setup hardening milestone coverage with a local unsaved key generator surface and a safety gate that restricts broader admin actions when critical key posture is incomplete.

## 2026-05-12
- Added API governance inventory milestone coverage with deterministic route discovery, architecture reporting, and explicit service-branch mapping visibility.
- Added CI governance guard milestone coverage to prevent API-like coverage regressions in route registration and service mapping.
- Added runtime-governor hardening milestone coverage for stronger pressure-response decisions (including latency-heavy route handling) with bounded operator alerting.
- Added adaptive-cache isolation milestone coverage so high-cost cache analytics/tuning can be independently throttled/degraded without broadly impacting core runtime surfaces.
- Added startup/runtime telemetry fidelity milestone coverage so Runtime State and Runtime Intelligence now surface a broader bounded API/service inventory by default.
- Added refresh-loop anti-overlap milestone coverage across Startup, Runtime State, and Runtime Intelligence surfaces to reduce self-induced polling contention.
- Added adaptive-cache interaction safety milestone coverage so expensive cache execution is explicit/manual rather than implicitly re-triggered during basic page refresh/switch interactions.
- Added service-attribution accuracy milestone coverage to reduce pressure-score concentration from wildcard API buckets and improve per-surface runtime diagnosis.
- Added scanner/topology alignment milestone coverage so wildcard/prefix API discovery paths map more reliably to governed service branches.
- Updated API discovery baseline evidence with zero API-like uncovered/unmapped governance gaps under current branch map posture.
- Added prior-art anchor milestone for governed LLM handover model execution (`route=llm_rag_research_summary`) with explicit selected-model usage under deterministic policy boundaries.

## 2026-05-11
- Added NNLSL worker-state parity milestone coverage so interaction-signal and lexicon worker health/status are visible consistently across runtime snapshots.
- Added CORE lexicon-surface milestone coverage with richer deterministic entry visibility (semantic class, confidence posture, usage counts, and governance tags).
- Added unknown -> explain -> verify blueprint milestone coverage for deterministic unsupported-answer handling and bounded claim-adjudication outcomes.
- Added ERIS learned-overlay milestone coverage where learned runtime recommendations are visible alongside baseline worker specs while baseline remains authoritative.
- Added Natural Language Signals trial milestone coverage with canonical registry normalization, confidence scoring, and broader governed interaction-source ingestion.
- Added Human Interaction signal-surface milestone coverage with filterable/paginated operator views and controlled rebuild workflows.
- Added response-correlation signals trial milestone coverage with risk/severity distributions and provenance-aware replay/audit framing.
- Added autonomous interaction timer milestone coverage moving from loose cooldown posture to deterministic slot-based questioning cadence.
- Added deterministic signal-seeded questioning milestone coverage with high-risk exclusion and fallback safety when draft-shape checks fail.
- Added CSV export milestone coverage for Human Interaction signal surfaces and NNLSL lexicon review workflows.
- Added learning-capacity expansion milestone coverage for signal/lexicon retention and larger bounded operator-inspection windows.
- Added NNLSL-assisted interaction-translation milestone coverage with bounded semantic guidance, lexicon evidence linkage, and deterministic override rules under governance constraints.

## ------------- 0.2.1 --------------
### Release Focus
- Runtime observability, Curiosity governance lifecycle, and ERIS expansion.

## 2026-05-08
- Added trial interaction capture milestone coverage for Elora `[Question]` prompts and operator answers stored for analysis-only (non-persistent learning).
- Added permission-gated follow-up questioning milestone coverage (`[Question][Permission]`) with explicit consent states for safer bounded dialogue flow.
- Added operator quick-consent milestone coverage in admin chat (`Yes, proceed` / `Not right now` / `No`) to reduce ambiguity in consent interpretation.
- Added autonomous no-response follow-up milestone coverage for pending trial questions in active-operator windows.
- Added autonomous offline anti-spam milestone coverage so only one offline-targeted message is emitted before hold-until-active behavior.
- Added chat avatar rendering stability milestone coverage for fixed 1:1 presentation without flex compression artifacts.
- Added Curiosity governance hardening milestone coverage for Elora-only proposal origination and explicit human-confirmed preparation flow.

## 2026-05-07
- Added Curiosity governance milestone coverage for signal-proposal lifecycle controls (suggest, propose, approve, reject, cancel, delete) under split-authority review posture.
- Added approved-signal catalog integration milestone coverage so accepted Curiosity signals feed tracked learning-visibility surfaces.
- Added Curiosity auto-suggestion milestone coverage for detecting and proposing new signals from active focus recommendations.
- Added Curiosity operator UX milestone coverage for clearer proposal management and approval workflow handling in CORE.
- Added safe deletion guardrail milestone coverage to prevent pending/active-run proposal removal side effects.
- Added observer prefill and resume continuity milestone coverage for queue-origin learning runs.
- Added admin `Approve + Prepare` milestone coverage to preserve governed approval plus explicit pre-run human confirmation.
- Added CPU-safe model posture milestone coverage for Curiosity proposal prefill/dispatch behavior and operator-visible clamp explainability.

## 2026-05-06
- Added public-safe Elora Human Interaction milestone coverage for governed trial-mode operator chat.
- Added autonomous operator-messaging milestone coverage so Elora can post without requiring chat-window activity.
- Added safety-first runtime-priority milestone coverage where interaction remains secondary to active research/repair/runtime-critical work.
- Added anti-spam/autonomy-governance milestone coverage for bounded autonomous messaging cadence.
- Added offline delivery milestone coverage so Elora can leave operator-targeted messages for next sign-in.
- Added pending-message visibility milestone coverage with launcher unread count while chat is closed.
- Added message-retention milestone coverage by removing operator UI clear action from Elora interaction chat.
- Added public-safe milestone coverage for ERIS runtime-state expansion with stronger worker/process/pressure learning visibility.
- Added runtime intelligence visibility milestones aligned to Engine Health and Elora CORE workflows.
- Added cache-backed runtime-view milestone coverage for lower read pressure during active learning cycles.
- Expanded Glass Box chronology coverage with runtime-learning summaries, profile posture snapshots, and traceability visibility.
- Added deterministic Curiosity milestone coverage in Elora CORE with focus ranking and bounded run-history visibility.
- Added governed Curiosity queue milestone coverage with proposal, approval, rejection, and cancellation lifecycle controls.
- Added split-authority governance posture coverage for Curiosity approvals, including proposer/approver separation.
- Added Curiosity runtime posture-state visibility coverage (`idle`, `scheduled`, `triggered`, `queued`, `running`, `cooling_down`) with cooldown and execution-window context.
- Added runtime worker planning visibility upgrades for compute/RAM continuity diagnostics.
- Added Curiosity Research governance hardening coverage for mandatory learning-intent fields, proposal expiry/review lifecycle, and stale auto-archive behavior.
- Added Elora Translate observe-first trial milestone coverage with explicit operator-visible translation traceability.
- Added machine-language-gated reverse translation milestone coverage so human-readable outputs are not unnecessarily transformed.
- Added replay/report translation visibility milestone coverage for prompt/output comparison and translation-status auditability.
- Added research dashboard translation-tag milestone coverage (`translate.observe`, `translate.off`, `translate.active_scaffold`) for run-level filtering and comparison.

## 2026-05-05
- Added state-adapter-first control-plane milestone coverage for expanded read-scope aggregation and reduced high-fanout reads.
- Added architecture inventory/API-reduction milestone coverage for control-plane simplification progress.
- Added read-only `viewer` onboarding milestone coverage for public-safe demonstration posture.
- Added stricter disclosure-boundary milestone coverage for internal research/process documentation access.
- Added operator readability milestone coverage for state-view framing and outbound-integration clarity.
- Added loading UX unification milestone coverage to remove overlapping loader behavior on heavy surfaces.
- Added refresh-governance milestone coverage for event-driven updates, dashboard read deduplication, and navigation-exit cleanup.
- Added telemetry overhead reduction milestone coverage for bounded footprint sampling and role-aware polling behavior.
- Added scheduler idle-churn reduction milestone coverage for lower background wake pressure.

## 2026-05-02
- Added research dashboard pressure-reduction milestone coverage via leaner aggregated reads and selective payload posture.
- Added cache lifecycle hardening milestone coverage for stale pruning, bounded retention, and improved cache-footprint observability.
- Added research queue self-heal milestone coverage for stalled-run recovery and continuity safeguards.
- Added ML status semantics milestone coverage for clearer treatment of legacy vs active learning-state interpretation.
- Added recurring non-neural backlog learning milestone coverage for completed-run continuity.
- Added model-exam timeout resilience milestone coverage to reduce false-failure behavior during cold-start conditions.

## 2026-05-01
- Added request-on-entry plus event-driven refresh milestone coverage as the preferred heavy-surface update model.
- Added refresh-controller capability milestone coverage (state-change push, visibility refresh, debounce, bounded fallback).
- Added task-manager observability milestone coverage for active/background runtime diagnosis.
- Added background-loop observability milestone coverage with clearer lifecycle posture.
- Added runaway safeguard milestone coverage for unscheduled activity and idle overhead reduction.
- Added autoscale/control-loop efficiency milestone coverage for safer low-overhead background behavior.

## ------------- 0.2.0 --------------
### Release Focus
- Model Exams + CORE learning foundation with adaptive runtime learning maturity.

## 2026-04-30
- Added observer runtime stability milestone coverage for fallback-path reliability hardening.
- Added observer model-trace visibility milestone coverage in step/report outputs.
- Added observer dashboard identity-tag milestone coverage for faster model-version inspection.
- Added learning/default profile-lane milestone coverage for side-by-side model behavior comparison.
- Added gated learning-promotion milestone coverage with deterministic eligibility checks before baseline merge posture.
- Added editable promotion-threshold workflow milestone coverage for safer operator review sequencing.

## 2026-04-28
- Added adaptive cache tracking/selection milestone coverage with stronger model-identity traceability.
- Added host-resource-aware pressure signal milestone coverage for CPU-first and constrained-compute operation.
- Added profile-bootstrap parsing resilience milestone coverage for smaller model-size naming formats.
- Added adaptive cache visibility milestone coverage through health-strip/feed readability and clearer low-utilization interpretation.
- Added stage-level observer routing milestone coverage with observer-selection visibility in run evidence.
- Added observer context hardening milestone coverage for improved grounded assessment behavior.
- Added observer quality/alignment scoring milestone coverage for deterministic governance-learning interpretation.
- Added observe-only policy-breach preview milestone coverage for no-block learning visibility.
- Added policy-template and control-hit provenance milestone coverage for governance-learning traceability.
- Added cumulative policy-control learning milestone coverage for longitudinal breach familiarity tracking.
- Added Governance Learning panel/widget milestone coverage across Observer Research and Elora CORE surfaces.
- Added compact readiness scoring milestone coverage for engine-only governance-learning evaluation.
- Added governance-training record/scenario milestone coverage for breach-vs-near-breach comparative evaluation.
- Added learned Echo threshold profile milestone coverage and improved correlation visibility.
- Added operator threshold confidence-band and stability-envelope visibility milestones.
- Added prior-art anchor milestone for observer model selection/routing where observer model can be selected per stage and recorded in run evidence.

## 2026-04-27
- Added learning-efficacy visibility milestone coverage in Engine Health.
- Added Pattern Analysis milestone coverage for recurring instability trends and transition-state interpretation.
- Added learning-integrity hardening milestone coverage (idempotent updates and duplicate-cleanup posture).
- Added observer stage-memory milestone coverage for iterative historical guidance in governance-learning workflows.

## 2026-04-26
- Added CORE model-intelligence milestone coverage for strengths/weaknesses and learned-parameter interpretation surfaces.
- Added Pattern Analysis module milestone coverage for runtime-pattern linkage and longitudinal model/profile trend visibility.
- Added Model Exams paired-evaluation milestone coverage for baseline-vs-learning comparison posture.

## 2026-04-25
- Added Elora CORE page-separation milestone coverage (`Overview`, `Machine Learning`, `Buckets`).
- Added bucketed-learning portability/hardware-aware continuity milestone coverage.
- Added reliability hardening milestone coverage for degraded-safe render behavior and section/toggle stability.
- Added Model Exams usability milestone coverage for lower-friction operator workflow.

## 2026-04-24
- Added dedicated Model Exams signal-generation milestone coverage (packs, runs, events, export direction).
- Added Elora CORE coordination/control-view milestone coverage with explicit boundary framing.
- Added CORE persona/readability milestone coverage as presentation-layer behavior only.
- Added Echo learning persistence and scheduled/on-demand refresh milestone coverage.
- Added prior-art anchor milestone for model-learning implementation foundation (Model Exams + CORE learning signals as deterministic non-neural learning inputs).

## Previous Versions (0.18 and earlier)

## ------------- 0.18 --------------

## 2026-04-22
- Added Adaptive Cache milestone coverage for bounded compaction/reconstruction and profile-aware tuning visibility.
- Added cache observability milestone coverage for reduction trends, activity trends, and constrained-compute impact indicators.
- Added cross-surface Echo-to-Cache linkage milestone coverage.
- Added Engine Health overview presentation milestone coverage for faster grouped operator scanning and chart readability.

## 2026-04-21
- Added dedicated Echo early-warning milestone coverage for instability precursor visibility.
- Added separate Echo Frequency learning milestone coverage for model operating-band research posture.
- Added bounded runtime stabilization handoff milestone coverage for safer adaptive response behavior.
- Added Echo documentation/research-method milestone coverage for grading/math/runtime framing.

## 2026-04-20
- Added security posture verification milestone coverage for admin/session boundary handling.
- Added filesystem/listing efficiency milestone coverage for lower repeated overhead.
- Added job-store efficiency milestone coverage under frequent polling conditions.

## 2026-04-19
- Added mode-aware Engine Health snapshot milestone coverage with latest-stage/latest-cycle and bounded rolling-window views.
- Added vibrancy-state milestone coverage for lock/evasion/low-vibrancy/flowing interpretation in runtime-health analysis.
- Added staged AI report-generation milestone coverage replacing single-pass drafting with sectioned synthesis and follow-up chart-spec assembly.
- Added secure report-context access milestone coverage with one-time signed tokens, bounded lifetime, and run/user binding semantics.
- Added dedicated AI-reports surface milestone coverage with persisted lifecycle states, pagination, filtering, and export-ready records.
- Added research-report UX simplification milestone coverage to separate human report flow from AI writer operations.
- Added batch-export layout milestone coverage with per-run folder structure and optional CSV bundle inclusion metadata.

## 2026-04-17
- Added observer comparison-analysis milestone coverage with export chronology alignment.
- Added Engine State visibility milestone coverage and stronger constitutional-halt signal interpretation paths.
- Added intervention telemetry consistency milestone coverage across research/operator surfaces.

## 2026-04-15
- Added runtime/admin contention-reduction milestone coverage under active inference.
- Added governance/dashboard read-path efficiency milestone coverage.
- Added queue-worker recovery milestone coverage for safer long-run operations.

## 2026-04-14
- Added intervention escalation milestone coverage for broader same-cycle repair handling.
- Added failed-repair termination visibility milestone coverage and clearer repair-boundary interpretation.
- Added pre/post intervention comparison milestone coverage in reporting surfaces.

## 2026-04-12
- Added background reindex milestone coverage with progress-state visibility.
- Added admin render/read efficiency milestone coverage for configuration and system-info paths.

## 2026-04-11
- Added governance replay direct-load reliability milestone coverage.
- Added execution-monitor live runtime visibility milestone coverage.
- Added terminal-style output and compact telemetry milestone coverage for operations readability.

## 2026-04-10
- Added researcher read-only scope-expansion milestone coverage across broader AI-runtime and lab inspection surfaces.
- Added write-boundary hardening milestone coverage so research-role actions remain enabled only on approved research/profile workflows.
- Added non-research surface UI hardening milestone coverage with disabled controls and no-edit posture for protected areas.
- Added tape-security enforcement milestone coverage for explicit deny-on-mutation behavior under read-only researcher posture.
- Added denied-attempt audit milestone coverage for replayable accountability when protected mutation actions are attempted by restricted roles.

## 2026-04-09
- Added browser-assisted research hardening milestone coverage in public-safe form.
- Added research job lifecycle and model-consistency milestone coverage.
- Added observe-only intervention-probe milestone coverage for per-step potential-action interpretation.
- Added long-context continuity milestone coverage for multi-turn runtime operation.

## 2026-04-07
- Added speed-control milestone coverage for throughput-oriented research runs.
- Added dashboard-first research landing milestone coverage.
- Added graduated warning-band milestone coverage for constraint-first runtime interpretation.

## 2026-04-06
- Added report comparability/version milestone coverage.
- Added comparative visualization milestone coverage for stability/resource/intervention interpretation.
- Added queued-run orchestration milestone coverage for sequential long-window execution.

## 2026-04-05
- Added cross-strategy comparison and reference-delta reporting milestone coverage.
- Added observer signal dictionary milestone coverage for interpretation consistency.
- Added pre-inference planning parity milestone coverage across production/research paths.
- Added observer runtime/reporting/scenario/lifecycle milestone coverage in public-safe chronology form.

## 2026-04-03
- Added inflight runtime evidence milestone coverage and replay/readability improvements.
- Added asynchronous report-generation milestone coverage for constrained environments.
- Added bounded browser-assisted proposal-integrity and telemetry milestone coverage for experimental research paths.

## 2026-04-02
- Added pre-generation inflight control milestone coverage to distinguish bounded pre-generation controls from future true token-step orchestration.
- Added inflight apply-timing milestone coverage with requested-vs-executed timing capture for replay clarity.
- Added inflight decision-evidence milestone coverage with richer reason labeling and multi-reason traceability.

## 2026-03-31
- Added admin/session security-hardening milestone coverage for resilient secret handling and encrypted-at-rest metadata posture.
- Added trusted-proxy and host-header sanitization milestone coverage for safer endpoint derivation and transport checks.
- Added logout/session-invalidation hardening milestone coverage to reduce sticky-session and auth-drift edge cases.

## 2026-03-29
- Added public lab-status performance milestone coverage with lighter polling payload posture for dashboard efficiency.
- Added on-demand job-detail replay milestone coverage so deep replay payloads load only when a specific run is opened.
- Added bounded public telemetry-read model milestone coverage for lower CPU pressure under status polling.

## 2026-03-28
- Added top-level Execution Monitor milestone coverage as a dedicated runtime-visibility surface in admin navigation.
- Added governed execution-lifecycle strip milestone coverage with commit-state emphasis (`approved`, `pending`, `denied`).
- Added guided monitor-flow milestone coverage for deterministic walkthrough of assignment->proposal->commit execution stages.

## ------------- 0.17 --------------

## 2026-03-24
- Added runtime-mode modularity milestone coverage with explicit software/hardware-backed posture scaffolding.
- Added attestation-policy scaffold milestone coverage for future hardware-trust posture integration.
- Added runtime-security framing milestone coverage to separate capability posture from deployment-state assumptions.

## 2026-03-23
- Expanded public replay-depth milestone coverage so longer runs preserve fuller evidence chronology in lab surfaces.
- Added integrity-fairness denominator milestone coverage to prevent misleading zeroed metrics on non-evaluable legacy runs.
- Added large-window rollup fidelity milestone coverage for more accurate totals/percentages across high-volume periods.

## 2026-03-22
- Added Engine Crusher milestone coverage for deterministic high-volume lab load simulation.
- Added fixed-batch structure milestone coverage for consistent run comparability across stress suites.
- Added operator pacing-control milestone coverage for queue-safe simulation scheduling.

## 2026-03-20
- Added Agent Simulator harness milestone coverage for deterministic multi-step loop testing without model inference dependency.
- Added simulator API and persistence milestone coverage so runs flow into existing Jobs and Replay evidence surfaces.
- Added synthetic-lab evidence continuity milestone coverage for repeatable governance validation workflows.

## 2026-03-19
- Added Fabric/WorkerHost modularization milestone coverage for cleaner lifecycle routing and control-plane maintainability.
- Added worker registration/heartbeat enrichment milestone coverage including policy posture and inference-node inventory visibility.
- Added GPU-readiness continuity milestone coverage for runtime placement and host-capability interpretation.

## 2026-03-15
- Added tape-provenance hardening milestone coverage with deterministic tape-identity capture at commit boundaries.
- Added tape-hash admissibility milestone coverage with explicit mismatch/missing violation semantics.
- Added replay completeness milestone coverage for distinguishing full tape-snapshot presence in governance evidence.

## 2026-03-13
- Added tape-runtime architecture milestone coverage with tape registry, assignment, and loaded-tape visibility posture.
- Added Tape Library admin-surface milestone coverage for tape management and runtime identity mapping.
- Added runtime modularity milestone coverage linking worker behavior context to tape-centered governance framing.

## 2026-03-08
- Added public lab-status API milestone coverage for website-facing validation and health summaries.
- Added optional token-gated access milestone coverage for controlled server-to-server public status pulls.
- Added signed public-payload milestone coverage and curated sanitized output posture for safe external consumption.
- Added timeline-first replay investigation milestone coverage for faster governance-review workflows.

## 2026-03-07
- Added Governance Replay V2 scaffold milestone coverage with timeline-first incident review layout.
- Added replay migration-bridge milestone coverage using existing jobs/replay APIs for read-only transition posture.
- Added beta navigation milestone coverage while preserving legacy replay fallback path.

## 2026-03-06
- Added policy snapshot v1-shape milestone coverage with richer confidence/authority/risk explainability blocks.
- Added commit evaluator rule-evidence milestone coverage with explicit policy evaluation pass/fail outputs.
- Added chat-admission policy-gate milestone coverage to make enforcement posture operationally testable.
- Added governance policy UI expansion milestone coverage for clearer operator policy-control interpretation.

## 2026-03-03
- Added Governance Incident Map milestone coverage as a topology-first admissibility analysis surface.
- Added layered topology refinement milestone coverage to reduce visual crossing and emphasize commit-boundary authority flow.
- Added focused incident-map scope milestone coverage by removing non-admissibility nodes from primary analysis flow.
- Added full-screen incident-map milestone coverage for higher-signal operator investigation sessions.

## 2026-03-02
- Added centralized commit-enforcement milestone coverage so async and direct chat paths share one governance boundary.
- Added proposal/commit lifecycle-event milestone coverage for replay timeline clarity across decision phases.
- Added commit-snapshot fidelity milestone coverage with stronger config/policy capture for deterministic recompute.
- Added worker-scoped policy-override milestone coverage under controlled governance evaluation semantics.

## 2026-02-28
- Added commit-stage enforcement milestone coverage where inference remains proposal-only until final commit validation succeeds.
- Added blocked-commit termination milestone coverage for policy-failure outcomes in governed flows.
- Added replay-event persistence milestone coverage for risk/anomaly reconstruction chronology.
- Added deterministic commit-contract milestone coverage (`commit_eval_v1`) for no-rerun recompute semantics.

## ------------- 0.16 --------------

## 2026-02-24
- Added admin session-signing hardening milestone coverage with resilient fallback-key persistence semantics.
- Added stricter session-validation and throttle-race protections milestone coverage for auth robustness.
- Added proxy-header trust-control milestone coverage and aligned secure-transport handling for cookie/security posture.

## 2026-02-19
- Added authenticated admin-chat bridge milestone coverage decoupling internal dashboard chat from public routes.
- Added governance summary API milestone coverage for 24-hour risk/cost telemetry interpretation.
- Added Fabric status API milestone coverage for dashboard dependency visibility.
- Added worker lifecycle bearer-token enforcement milestone coverage across control-plane operations.

## 2026-02-14
- Added first-run bootstrap-admin milestone coverage with explicit super-admin creation flow.
- Added Fabric module-availability checks milestone coverage with clear unavailable-state responses.
- Added worker container-name and metadata passthrough milestone coverage for plugin-connected deployment paths.

## ------------- 0.15 --------------

## 2026-02-12
- Added Fabric provision-mode split milestone coverage (`vm` vs `container`) for clearer lifecycle routing.
- Added worker mode persistence/visibility milestone coverage for operational ownership clarity.
- Added container-provision eventing and UI split milestone coverage for VM vs container orchestration flows.

## 2026-02-10
- Added Fabric setup gating milestone coverage so worker operations require initial platform configuration posture.
- Added setup persistence fallback milestone coverage plus encrypted-at-rest handling for sensitive admin secrets.
- Added provisioning-failure observability milestone coverage so worker lifecycle remains visible under failure states.

## 2026-02-09
- Added session-job reuse milestone coverage to avoid per-reply job fragmentation in active chats.
- Added retention-based history milestone coverage and live runtime event-stream visibility for chat runs.
- Added normalized source-attribution milestone coverage for runtime/audit provenance clarity.

## 2026-02-05
- Added pipeline runtime scaffolding milestone coverage (nodes, registry, artifacts, events).
- Added runtime test path milestone coverage with artifact/event output and model-backed inference wiring.
- Added guardrail-stage milestone coverage with configurable abort/restricted behavior and explicit violation eventing.

## 2026-02-03
- Added active-pipeline minimum-source enforcement milestone coverage.
- Added mandatory Justification stage milestone coverage in baseline pipeline posture.
- Added governance-pipeline visual and builder-scaffold milestone coverage for structured workflow design.

## ------------- 0.14 --------------

## 2026-01-31
- Added memory-to-prompt augmentation milestone coverage under permissioned context controls.
- Added behavior-driven prompt/source-gating milestone coverage for GPT/RAG runtime shaping.
- Added soul-reflection scheduler/manual trigger milestone coverage with bounded assistant-response logging support.
- Added safe math shortcut milestone coverage for constrained price-range queries using context signals.

## ------------- 0.13 --------------

## 2026-01-29
- Added API-route modularization milestone coverage splitting admin/public/chat paths for maintainability.
- Added admin UI scaffolding milestone coverage with login and forced password-change posture.
- Added bootstrap-credential and signed-session-cookie milestone coverage with baseline password policy hardening.

## ------------- 0.12 --------------

## 2026-01-24
- Added short-lived job token model milestone coverage with TTL and minimal in-memory history posture.
- Added stage-event streaming milestone coverage and SSE completion payload enrichment with session context.
- Added job start/status polling milestone coverage with local SQLite-backed persistence.
- Added default prompt-tightening milestone coverage to reduce duplicated system-prompt governance text.

## ------------- 0.11 --------------

## 2026-01-20
- Added core module reorganization milestone coverage into API/core/services boundaries.
- Added required API-key posture milestone coverage (no permissive default fallback).
- Added signed-request verification milestone coverage using timestamped HMAC request integrity checks.
- Added loopback-only dev bypass milestone coverage and max-body-size enforcement for safer ingress controls.

## 2026-01-02
- Added prompt-injection detection milestone coverage with safe refusal behavior in chat flows.
- Added enriched failure-log milestone coverage with hashed input excerpt and injection-suspicion indicators.
### 2026-09-13 — Comparison proposals

Elora can propose document comparisons for review. Send opens review for recognised comparison drafts; model review is an explicit alternative. Saved comparisons run without a model, and edits to the message require renewed review.
