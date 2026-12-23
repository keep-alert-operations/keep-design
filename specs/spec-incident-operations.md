# Incidents

**Later user decision — 2026-11-10 (REV-70):** an incident can carry one ServiceNow ticket link, which editors link, change or unlink and can start from ServiceNow's prefilled new incident form; Keep never calls ServiceNow; see [section 15](#15-detail-and-mutation-ux-i3-i5) and the [register](../decisions/design-register.md#rev-70--servicenow-tickets-on-incidents-2026-11-10).

**Later user decision — 2026-11-03 (REV-59):** an alert opened from an incident's linked alerts keeps that incident as its path; see [section 15](#15-detail-and-mutation-ux-i3-i5) and the [register](../decisions/design-register.md#rev-59--incident-path-on-alert-details-2026-11-03).

**Later user decision — 2026-11-01 (REV-56):** incident list rows show their link counts as the detail computes them; see [section 14](#14-incident-list-and-search-i5) and the [register](../decisions/design-register.md#rev-56--link-counts-on-incident-list-rows-2026-11-01).

**Later user decision — 2026-10-30 (REV-53):** a Reports page shows how incidents were handled in a chosen period, computed on request from lifecycle cycles and assignment activity; see [section 20](#20-incident-reports-i5-n3-rev-53) and the [register](../decisions/design-register.md#rev-53--incident-reports-by-period-2026-10-30).

**Later user decision — 2026-10-27 (REV-46):** an incident resolves automatically when all its linked alerts are resolved; see [section 4](#4-lifecycle-cycles-and-timestamps-i2) and the [register](../decisions/design-register.md#rev-46--resolve-an-incident-when-all-its-linked-alerts-resolve-2026-10-27). This supersedes the earlier "no automatic resolution merely because every linked alert resolved" rule.

**Later user decision — 2026-09-30 (REV-35):** automatic directory synchronization is nice-to-have and is not deployed. Explicit trusted publication supplies identity updates; the five-minute LDAP-change propagation target is deferred. See [worker scope](spec-worker-scope.md#4-directory-synchronization-is-nice-to-have).

**Later scope correction — 2026-09-30:** [Worker scope](spec-worker-scope.md) (REV-34) supersedes timer-driven maintenance release, automatic assignment cleanup, inactivity/retention worker deployment and asynchronous operator provisioning below. Earlier automation algorithms are retained as deferred design references; unaffected authorization, explicit commands, history access and recovery safeguards remain normative.

The 2026-09-30 [Kafka-first pipeline](spec-kafka-alert-pipeline.md) governs alert transport, gateway admission, UTC ordering, manual correlation, search reconciliation and cutover (REV-33). Unrelated product behavior remains unchanged.

Severity cannot change after creation; status and assignment are independent; correlation-created incidents start unassigned; incidents have no owning team; one active incident may own an alert; reopening is blocked by ownership or originating-rule/group conflicts; resolving an incident leaves alert statuses unchanged and requires fresh transitions for later automatic reuse; suppression preserves links; unchanged repeats do not reset incident inactivity. There are no notifications or incident acknowledgements. An incident resolves automatically when a linked alert's resolution leaves every retained linked alert resolved (REV-46, section 4).

## Creation, content, assignment, and lifecycle

### 1. Creation and origin (I1)

Manual creation requires a title and explicit severity (`critical`, `high`, `medium`, or `low`); description and initial alert selection are optional. There is no preselected severity because it becomes immutable. Manual incidents start `open` and unassigned; assignment is a subsequent action. Correlation-created incidents also start `open` and unassigned. Creation plus any requested initial links succeeds or fails together. Creation origin is immutable: a manual incident cannot be adopted as a correlation rule's incident, and manually adding alerts never changes incident origin or grouping context. No empty placeholder incident is left after failed creation.

### 2. Text validation and generated content (I1, I5, C4)

Trim surrounding title whitespace; require a single-line title of 1–200 Unicode code points. Duplicate incident titles are allowed; identity uses the incident identifier. Descriptions are optional plain text up to 10,000 code points, with line breaks preserved; an omitted description is empty. Render content as text, without HTML or Markdown interpretation. These limits apply to manual content and subsequent edits. For automatic titles, use the rule name alone without grouping, or the rule name followed by configured grouping fields in their configured order as `field=value` pairs.

Separate the rule name from grouping text with an em dash and separate pairs with commas; replace generated line breaks with spaces. Render values as text and retain the full typed grouping context independently; titles never determine group identity. Truncate an oversized generated title to 199 code points plus an ellipsis. Rule-provided descriptions use the same 10,000-character limit and are validated on rule creation/edit. Require explicit rule severity selection with no preselected value.

These formatting/validation decisions do not change rule matching or overwrite existing incident content on later rule edits/additions. Grouping fields use the alert catalog and shared CEL type profile.

### 3. Assignment and permissions (I5)

**Current scope (REV-34, REV-35):** Automatic assignee cleanup and the five-minute LDAP target are deferred; known-ineligible assignees are masked, not cleared; see [worker scope](spec-worker-scope.md#2-assignment-and-data-lifetime-automation). Commit-time permission and eligibility checks below remain normative.

Any user with effective tenant `edit` permission or higher may assign, reassign, or clear assignment on an active or resolved incident. Assignees must satisfy the already agreed effective-edit eligibility rule; picking a user grants no access. Offer an explicit Assign to me action and an unassigned option, with no automatic assignment on investigation or reopening. Reopening preserves the assignee if still eligible. Revalidate actor permission and assignee eligibility when the change is committed. On detected permission loss, clear only the still-ineligible current assignee, preserve history, and leave status and links unchanged. Automatic eligibility cleanup does not count as incident activity. Identity supplement 6–11 selects shared freshness, outage and eligibility-cleanup configuration; its five-minute normal-operation target and last-known-data policy apply here. Do not introduce a separate incident-specific polling interval.

### 4. Lifecycle cycles and timestamps (I2)

Keep immutable creation time and a separate lifecycle cycle for initial creation and every successful reopening. Each cycle records opened time, first entry into `investigating` (nullable), resolution time (nullable), and resolution cause (`manual`, `inactivity` or `alerts_resolved`). Returning from investigating to open preserves that cycle's first-investigation time; investigating again does not overwrite it. Reopening starts a new cycle with fresh opened time and empty investigation/resolution values, while retaining earlier cycles. Keep the latest status-change time and append each real transition with actor and timestamp. A repeated request for the current status is a no-op. System expiry uses `resolved`, not a fourth lifecycle status. No resolution note is required; users may add one separately.

**Resolution when all linked alerts resolve (REV-46).** When a currently linked alert's accepted firing-to-resolved transition (source, manual or bulk command, or source-inactivity expiry) leaves every retained linked alert of an active incident resolved, resolve that incident in the same transaction at its decision time, with system actor and cause `alerts_resolved`. Apply the same ownership release, originating-rule/group evidence reset, fresh-transition boundaries, retention deadline and unchanged alert statuses as manual resolution, and record the activity. Status alone decides; suppression and acknowledgement do not. Only an alert transition triggers it: unlink, Move, linking resolved alerts, creation and empty incidents leave the incident active, and unavailable references are ignored. A later re-firing alert does not reopen the incident.

## Alert links and moves

### 5. Linking and unlinking (I3)

Link changes are allowed only on active (`open`/`investigating`) incidents; reopen a resolved incident before changing its membership. Within the same tenant, users with edit permission or higher may manually link firing or resolved alerts, including acknowledged and suppressed alerts. Manual linking does not require a correlation-condition match. It cannot steal an alert from another active incident. Linking an already-linked alert or unlinking an absent link is a no-op. A successful unlink ends current membership but preserves the link/unlink history and establishes the previously agreed fresh-transition boundary for automatic correlation. It does not change alert status, suppression, assignment, or incident status; an empty incident remains available under the settled rules.

Linking also starts from the alert (REV-48): the alert page and the Feed and preset row ⋯ menus offer Link to incident, which chooses one active incident for that alert. When another active incident owns the alert, that action is an explicit Move under section 6, never an implicit one. See the [register](../decisions/design-register.md#rev-48--link-an-alert-to-an-incident-from-the-alert-2026-10-28).

**Later user decision — 2026-12-23 (REV-90):** the same action can create the incident. The dialog offers Existing incident and New incident; New incident takes a title (starting as the alert's name), an optional description and an explicit severity with none preselected, and creates the incident with the alert linked under section 1. When another active incident owns the alert, creating is an explicit Move under section 6. A conflict keeps the typed values, and the dialog shows the alert's current incident before the user tries again. See the [register](../decisions/design-register.md#rev-90--link-an-alert-to-a-new-incident-2026-12-23).

### 6. Explicit moves and selections (I3)

Offer an explicit Move action between two active incidents in the same tenant. Validate both incidents and all selected alerts, then transfer ownership atomically: end source membership, establish the unlink boundary, and add destination membership without an intermediate unowned state visible to other transactions. Manual destination attachment is allowed despite that automatic-reentry boundary. No implicit move occurs during ordinary Link. A multi-alert link/unlink/move request is all-or-nothing, with at most 100 distinct alerts per request, including initial manual-creation selection; reject duplicates in the submitted selection. This limit does not cap automatic correlation additions, which retain the agreed all-eligible-alert policy. On conflict, identify conflicting alerts and their accessible active incidents and change nothing. Limit this initial bulk support to alert membership; mass incident status/assignment changes are not included.

**Move to a new incident (REV-90).** An explicit Move may create its destination. The new incident and the transfer of all selected alerts from one active source incident commit together or not at all, so a conflict leaves no empty incident and no changed ownership. The source's expected revision is required. The new incident records its creation with the source incident's ID, and the source records the move. Creation under section 1 still never takes an alert from another active incident.

### 7. Linked-alert presentation (I3, I5)

The incident detail shows all linked alerts, including resolved and suppressed ones, and their status, suppression indicator, and history access. Display `total linked` and the suppressed subset distinctly, counting each logical alert once. The manual-selection dialog offers an explicit Include suppressed toggle, off initially; selecting a suppressed alert never clears suppression. Use the managed catalog in the [alert supplement](spec-alert-operations.md); do not invent additional source fields.

Cross-tenant alerts are neither discoverable nor selectable. After counterpart retention purge, show a minimal unavailable-reference entry rather than silently losing the relationship; distinguish its unknown current state and show the unavailable subset separately from the known suppressed subset. Link-reference totals remain distinct logical identifiers, including unavailable references. Unavailable references are historical only: they cannot be claimed or moved. Reopening checks actual retained alerts for ownership conflicts, retains unavailable references as history, and never recreates purged alerts.

## Notes, audit, and incident inactivity

### 8. Incident notes (I5)

Users with tenant edit permission or higher may add, edit, and delete any incident note, including on resolved incidents. Notes are plain text, limited to 10,000 Unicode code points, and must contain non-whitespace content. Preserve line breaks and display text safely. Editing appends a revision; deletion hides the current note and adds a deletion record rather than erasing prior revisions. Incident readers may inspect the revision/deletion history, with actor and time. Search only current, non-deleted note text. Alert-note policy is independently selected in alert supplement 18 and preserves the same editor/revision/search rules.

### 9. Audit and accountability (I2–I5)

**Later user decision — 2026-12-07 (REV-79):** a change the user approves in the
[Keep assistant](spec-assistant.md) is recorded with the user as the actor and marked
"via assistant", with `via` and the proposal id in the incident activity's
`evidence`. See [REV-79](../decisions/design-register.md#rev-79--keep-assistant-2026-12-07).

Record incident creation, effective content/status/assignment changes, note revisions/deletion, link/unlink/move, reopen, and automatic expiry. Include prior/new values or relationship change, actor (user or system), authoritative timestamp, cause, and originating command/event reference. Keep stable actor identifiers plus the display label captured at the action, so later LDAP renames or deletion do not rewrite history. Preserve originating rule/group snapshots and lifecycle cycles. Do not generate duplicate change records or refresh inactivity for retries/no-ops. These are incident activity records available to incident readers; standalone tenant/platform access audit follows [Tenant and access completion](spec-tenant-access.md), while incident activity visibility and retention remain as selected here.

### 10. Inactivity period and scope (I4)

**Current scope (REV-34):** No sweep resolves inactive incidents; the 30-day period only sets stored deadlines kept for compatibility; see [worker scope](spec-worker-scope.md#2-assignment-and-data-lifetime-automation). The scope rules below define that stored state.

Use a fixed incident inactivity period of **30 elapsed days (30 × 24 hours)** across tenants in the initial design, with no per-tenant, per-severity, or per-incident override. Start the timer at successful creation or reopening. It applies only to active incidents, including empty incidents and those with firing, resolved, or suppressed linked alerts. There is no pause or keep-open exemption. Alert supplement 19 separately selects 30 days of source inactivity; valid unchanged repeats refresh the alert timer but never the incident timer.

### 11. What resets incident inactivity (I4)

Reset for an actual user change to incident title, description, assignee, status, notes, or membership; an actual automatic alert addition; and an accepted firing-to-resolved or resolved-to-firing transition of a currently linked alert. A move counts for both active incidents. Do not reset for unchanged deliveries, allowed alert-content/metric updates without a lifecycle transition, alert assignment/notes, suppression changes, rule edits, reads/searches, retries/no-ops, or automatic assignee clearing.

Use the authoritative transaction timestamp of successful incident actions/new links and the accepted transition's system-arrival time for source-driven alert lifecycle changes (authoritative action time for manual alert transitions). Update last qualifying activity as part of the transaction handling each qualifying action or accepted transition, without waiting for a scheduled expiry check. Advance activity time monotonically with the maximum qualifying timestamp; delayed processing/replay cannot refresh it merely to worker catch-up time.

Resolved incidents have no active timer, and post-resolution edits do not reopen them or move their resolution time.

### 12. Expiry and races (I4, I2)

**Current scope (REV-34):** Automatic inactivity resolution and its hourly check are not deployed, so incidents resolve by explicit command or when all linked alerts resolve (REV-46, section 4); see [worker scope](spec-worker-scope.md#2-assignment-and-data-lifetime-automation). This section is the design for future automation.

An active incident becomes eligible for automatic resolution at `last qualifying activity + 30 days`, including that exact cutoff. At execution, recheck current status and last activity atomically; skip a stale expiry attempt if a qualifying action has extended the deadline. Resolve at the successful transaction's timestamp, with system actor and cause `inactivity`, retaining the deadline that caused the action in history. Apply the same ownership release, originating-rule/group evidence reset, fresh-transition boundaries, and unchanged alert statuses as manual resolution.

A delayed job does not backdate resolution or reopen an already resolved incident. A late historical source transition cannot undo a committed expiry; explicit reopening must pass the normal conflicts. Resume overdue checks after downtime. Run the due-incident expiry check hourly. Query active incidents whose recorded last qualifying activity is at least 30 elapsed days old; do not reread their activity histories to discover activity. The hourly cadence controls only the delay after the 30-day deadline: under normal operation, resolution can occur roughly up to one hour later.

This is not an availability guarantee before N3 is designed. Qualifying activity is maintained when the change is handled, independently of the expiry check.

## Retention, search, and screens

### 13. Incident retention and deletion (I4–I5, R1–R4)

**Current scope (REV-34):** Retention purge is not deployed, so resolved incidents are not purged at the 90-day deadline; see [worker scope](spec-worker-scope.md#2-assignment-and-data-lifetime-automation). The no-delete, deadline-recording and unavailable-reference rules below remain normative.

Retain a resolved incident and its incident-owned notes, revisions, lifecycle cycles, and activity for **90 elapsed days from its latest successful resolution**; resolution by inactivity follows the same policy. Reopening before purge cancels the old deadline; the next resolution starts a new 90-day period. Post-resolution content edits do not extend retention. Before purge, atomically recheck that the incident is still resolved and its latest-resolution deadline is due; a stale job must never delete a reopened incident.

There is no manual Delete incident action, including for admins; resolve the incident and use retention. Incident purge does not delete linked alerts. If one side of a relationship outlives the other, retain only minimal counterpart identity and link provenance with the surviving parent, mark the counterpart unavailable, and do not preserve/recreate its full expired content. Those references expire with the surviving parent. System completion 19–20 now selects cross-resource application purge, tombstones and replay protection; infrastructure backups remain under the supplied owner contract.

This resolves incident-specific durations and parent-owned history retention, not alert or standalone audit retention.

### 14. Incident list and search (I5)

Default to active incidents, sorted by last qualifying activity descending, then immutable incident identifier as a deterministic tie-breaker. Support Active, Resolved, and All views; filters for status, severity, assignee (including unassigned/me), creation source, originating rule, linked alert identifier, and created/activity/resolved time ranges. Offer sorting by creation time, last activity, fixed severity rank, and resolution time. Support exact incident-identifier lookup and search current title/description and current non-deleted note text using case-insensitive ANDed text terms; no incident CEL, regex, fuzzy matching, or advanced query language in the initial design. Use cursor pagination, default 50 and maximum 200 rows. Each row shows its section 7 link totals, counted per section 16 in the page's read; a row whose retained linked alert lacks current maintenance proof shows its total without a suppressed count instead of failing the page (REV-56). The list is a live view rather than a frozen cross-page snapshot; refresh from the first page to see reordered updates, preserve explicit selection by identifier, and do not promise snapshot pagination across concurrent changes.

### 15. Detail and mutation UX (I3, I5)

**Alert path (REV-59).** Opening an alert from the linked-alerts table shows Incidents and the incident title as the alert detail's breadcrumb, with a Back to incident action. Previous and Next step through the visible page of linked alerts, skipping unavailable references. The source is remembered for the opened alert in the browser tab, so a direct alert link starts at Feed.

**ServiceNow ticket (REV-70).** When `KEEP_SERVICENOW_URL` is set, or a ticket is already linked, the Status and Assignee panel ends with a ServiceNow ticket row. A linked ticket shows its number (or "ServiceNow ticket") as a link opening the stored address in a new tab, with who linked it and when. Editors get Create in ServiceNow… and Link existing ticket… while none is linked and Change… (Link a different ticket…, Unlink ticket) once one is, in every status. Link accepts a link under the configured ServiceNow or a bare ticket number and checks it as the user types; Create opens ServiceNow's new incident form prefilled with Ticket Title and Description and then links the created ticket in its second step. The ticket command follows section 18; a stale revision keeps the dialog's entry and shows the other person's ticket. See the [register](../decisions/design-register.md#rev-70--servicenow-tickets-on-incidents-2026-11-10).

**Current scope (REV-34):** Inactivity and retention deadlines are stored but not enforced, so do not present them as upcoming automatic actions; see [worker scope](spec-worker-scope.md#2-assignment-and-data-lifetime-automation). Other detail and mutation rules below remain normative.

Detail includes editable title/description, read-only severity and origin, independent status/assignee controls, link totals/table, current notes and revision access, lifecycle cycles, and chronological activity. Show last qualifying activity and inactivity deadline for active incidents; show resolution cause/time and retention deadline for resolved incidents. Conflicting reopening links to the blocking rule/group incident and conflicting alert owners, as already agreed. Keep user drafts on conflict and require review/retry rather than silently overwriting. Apply successful authoritative mutation responses immediately and refetch affected lists/counts; do not wait for Elasticsearch. The preset and alert technical specifications define feed filtering, captured query clocks and SSE delivery.

## Processing and persistence

### 16. Authority and search (I5, D3–D5)

Read incident details, lists, notes, activity, membership and counts from PostgreSQL. Use transactional incident-owned search text for current title/description/non-deleted notes, with case-insensitive token matching, plus exact identifier lookup. Select tenant-prefixed indexes for common status/activity, severity, assignee, origin and link lookups, and the bounded digest/full-token search index selected in system completion 8/15. Update search text in the same transaction as searchable incident content.

No separate Elasticsearch incident projection is required initially. Alert feeds/current-note search use Elasticsearch; alert details/history are authoritative in PostgreSQL under alert supplement 20/24. Incident counters are computed from unique retained membership references and authoritative current alert state; unavailable references have a separate count, not an assumed suppression state. The alert supplement supplies shared logical mappings; shared system sections 8/15 define incident physical records and indexes.

### 17. Atomic ownership, revision, and retries (I2–I5, D4)

Treat each incident's metadata, notes, cycle and membership mutations as versioned PostgreSQL operations. Lock/recheck all affected incidents and alerts in one transaction for create-with-links, link/unlink/move, resolution, and reopening. Enforce one active claim per `(tenant, alert)` and one active incident per correlation context with database constraints; the latter uses the immutable rule/grouping-revision context provided by correlation, whose logical identity is selected in the correlation supplement as tenant, rule, grouping generation and full typed group key; system completion 15–17 selects physical layout.

Commit state, audit, reentry/reset boundaries, and required outbox records together. All writers, including correlation/expiry workers, must enforce these boundaries; delayed Kafka/Redis delivery cannot temporarily permit invalid claims. Advance the incident revision on every effective aggregate change, including last-activity changes; no-ops do not advance it. Linked-alert field changes keep their own alert revisions. Read incident detail and counters from one consistent database snapshot.

The correlation supplement selects the common tenant coordinator, lock order and fixed cross-rule arbitration; independent worker-local ordering is insufficient. The alert supplement supplies alert event contracts; system completion 15–18 selects physical integration.

### 18. Command and conflict contract (I2–I5, U5)

Require an expected incident revision on mutations to an existing incident (both incident revisions for Move, and the source's for a Move to a new incident) and a command idempotency key for creation/mutations. Scope each key by tenant, actor or system producer, and operation; reauthorize retries before returning a saved result. Keep successful command identity/result with incident activity through its retention lifetime; a matching retry returns the prior outcome without a new activity timestamp, and reusing a key with different content conflicts.

A stale revision, invalid lifecycle/link target, or ownership conflict returns HTTP 409 with a machine-readable reason and authorized current version/conflict references; the operation is atomic and changes nothing. Invalid fields/selection limits return 422. Inaccessible or cross-tenant resources return 404; a visible resource with insufficient write permission returns 403. A successful creation returns 201 and its authoritative representation; other successful commands return 200, including no-ops.

Do not expose an incident deletion endpoint. System completion 5–10/20 now selects exact routes, shared envelopes and post-purge command fences; identity/session protection remains in its normative supplement.

### 19. Authorization changes and event delivery (I5, A2–A4, U4)

**Current scope (REV-34, REV-35):** The permission-loss cleanup job and five-minute LDAP enforcement are deferred; authorization uses the last trusted published checkpoint; see [worker scope](spec-worker-scope.md#4-directory-synchronization-is-nice-to-have). Fail-closed checks and SSE refresh below remain normative.

Check current product grants and the identity integration's trusted membership view for every incident mutation and assignment choice. Fail the write closed when a trustworthy authorization decision cannot be obtained. A permission-loss cleanup job rechecks current assignee and effective permission inside the transaction so it cannot clear a replacement assignee or a user who regained another sufficient grant. Commit cleanup/audit/outbox together. Refresh the incident after committed version changes; use the shared SSE invalidation/reconciliation channel selected in technical supplement 18–21, with mutation-response/refetch behavior already defined above.

The identity configuration defines five-minute normal-operation LDAP enforcement and last-known identity fallback during refresh outages. A cached membership view accepted under that policy can support a trustworthy authorization decision; absent required evidence still fails closed. Use the identity configuration and shared live-update protocol for enforcement.

Correlation context and coordination are now defined in [Correlation rules](spec-correlation-rules.md); the incident product policies above remain unchanged.

### 20. Incident reports (I5, N3; REV-53)

The Reports rail item opens the incident report of the current tenant ([system completion 3](spec-system-completion.md#3-navigation-and-visual-system)). Every tenant reader (view, edit or admin) can open it, including the breakdown by assignee; it has no write actions. The period is the last 24 hours (rolling); 7, 30 (the default) or 90 calendar days in the viewer's time zone, including today; or a custom range of whole local days ending at most today. Compare with previous period, on by default, adds the period of the same length (the same number of local days, or 24 hours) just before it.

Reports reach back at most 90 days, the incident retention horizon (section 13), although purge is not deployed. The horizon is the first local midnight at or after 90 days before the database clock. A period that starts earlier is reported from the horizon, and the page names the covered and requested ranges. Comparison is unavailable when the previous period would start before the horizon, so never for 90 days.

Figures count the lifecycle cycles (section 4) of incidents whose identity is not retired, for the period `[from, to)`:

- **Opened**: cycles opened in the period, split into new incidents and reopenings. **Resolved**: cycles resolved in the period, whatever the cause.
- **Time to first response**: for cycles opened in the period, from opening to the earlier of the cycle's first move to Investigating and its first assignment to a user recorded within the cycle. An assignee carried over a reopening is not a response. Median and 90th percentile; cycles without a response yet are counted as waiting.
- **Time to resolve**: for cycles resolved in the period, resolution time minus opening time; median and 90th percentile.
- **Reopen rate**: the share of cycles resolved in the period that are followed by another cycle of the same incident opened before the period ends.
- **Resolution cause**: Manual, All alerts resolved (`alerts_resolved`, REV-46) and Inactivity. Inactivity shows zero, with a note that it is off, while automatic inactivity resolution is not deployed (section 12; REV-34).
- **Series**: opened and resolved per bin: an hour for periods of at most 25 hours, a local calendar day up to 45 days, and seven local days from the period start beyond that. Bin edges follow the viewer's IANA zone, so a daylight-saving day has 23 or 25 hours.
- **Breakdowns**: by severity, origin (manual or correlation), correlation rule of the incident's context, or assignee, one at a time in one panel. Each row shows opened, resolved, median first response, median time to resolve and reopened, with the definitions above applied within the group. Rule and assignee rows are capped at 50 plus Other. A row links to the Incidents list (section 14) filtered by that group and created time; its counts can differ, because the list filters by creation and current assignee.
- **Assignee of a cycle**: for a resolved cycle, the assignee left by the latest assignment or eligibility-loss activity at or before resolution, or Unassigned; for an open cycle, the current assignee with read-time eligibility masking (section 3).
- **Deleted rules**: a deleted rule shows its last name tagged Deleted while its final revision is retained, and "Deleted rule" otherwise.

`GET /reports/incidents` ([system completion 10](spec-system-completion.md#10-incident-routes-and-aggregate-contracts)) computes the report at read time from PostgreSQL (section 16) in one read-only repeatable-read transaction, under tenant row-level security plus explicit tenant predicates. It has no worker, timer, cache or stored counter ([worker scope](spec-worker-scope.md), REV-34) and records no activity. Migration 0058 indexes cycles by tenant and opened or resolved time and assignment and eligibility-loss activity by incident; the report is correct without them, only slower. When assignment history cannot be read within its time budget, the report returns everything else and marks first response and the assignee breakdown unavailable instead of failing. The page loads on open and when the period or comparison changes, and otherwise refreshes only when asked; live incident updates do not reload it. Its p99 response target is two seconds (N3; reliability operations 5).

### Verification scenarios

See [incident acceptance cases](../verification/verification-plan.md#incidents).
