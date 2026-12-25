# Verification plan

## Additional scalability regressions — 2026-10-06

- Verify coalesced indexing, unchanged-document no-op, all note tokens beyond the
  former 1 MiB projection ceiling, visible over-allocation failure and continued
  progress for independent tenants. Exercise exclusive reconciliation leases,
  expired/stale owners, lost Kafka hints, retained lower watermarks and retries.
  Keep an audit unfinished across multiple pages, admit changes ahead of and
  behind its cursor, and prove ordinary delta watermarks continue advancing while
  unchanged missing documents are repaired under the bounded audit allocation.
- Compare incremental maintenance with exact replay over long, repeated,
  overlapping and out-of-order histories. Historical input count is a paging
  concern, not a lifetime admission cap; ended windows do not consume the current
  concurrently evaluated-window budget. Verify immutable proof and no backfill.
- Confirm correlation changes only altered evidence and locks required live or
  explicitly targeted contexts while preserving dormant reset proof and order.
- Exercise one feed plus one bounded quick-count request per invalidation,
  replacement/navigation/late-response PIT disposal, idle relative-time ticks,
  hidden-tab pause, healthy-SSE polling suppression and foreground activity across
  repeated session refreshes. Recheck tenant/session token misuse rejection.
- Exercise concurrent users and arrivals together at 5,000 deliveries/minute,
  100 users and 50 tenants, recording retained data growth, exact durable/search
  counts, errors, latency boundaries and resource allocation. Keep fixture API
  tests, real sign-in/browser tests and supplied-service qualification distinct.
- Verify request deadlines under database contention and that timed-out local
  transactions cannot later commit. Recheck synchronous operator and SSE budgets.
  With ordered SQL pipelining, change the restore fence between acquisition's
  statement snapshot and the following control read; reject business entry.
  Uncertain acquisition/release must discard the connection without leaking a
  session lock.

These cases supplement the existing stronger sustained/recovery and enabled-rule
qualification requirements; executed outcomes belong in delivery.

**REV-35 scope:** directory polling and its five-minute LDAP-change propagation cases are future qualification. Current identity acceptance must cover explicit complete bootstrap/refresh, unknown-user/team refusal without evidence, last-trusted authorization, immediate Keep grant edits, known revocation/logout/session expiry and unchanged restore gates. See [worker scope](../specs/spec-worker-scope.md#4-directory-synchronization-is-nice-to-have).

**REV-34 scope:** [Worker scope](../specs/spec-worker-scope.md) supersedes acceptance requirements for deferred schedulers. Existing timer/fan-out and automatic-cleanup scenarios are future qualification, not active release gates. Pre-cutover maintenance history still requires compatibility checks.

Required acceptance cases for the selected design. Record executions, environment/version, workload, results and defects during implementation. No tests are reported as executed here. Link failures to [Design register](../decisions/design-register.md) and release evidence to [Delivery readiness](https://github.com/keep-alert-operations/keep-delivery/blob/main/status/delivery-readiness.md).

## Alerts

**Current scope (REV-34):** Retention purge is deferred, so the purge-race row is future qualification; see [worker scope](../specs/spec-worker-scope.md#2-assignment-and-data-lifetime-automation). Other rows remain required.

Following the 2026-10-11 user correction, verify Feed as the page title, sidebar
label and breadcrumb on desktop and narrow views. Alert-detail return navigation
uses Feed and existing `/alerts` URLs; saved-preset breadcrumbs remain contextual.

Implementation verification must cover these specified outcomes:

| Scenario | Required outcome |
|---|---|
| Firing → repeat → resolved → firing | One logical row; two occurrences; correct time_created; assignment reset only on the second occurrence; legacy history preserved. |
| First clear → manual firing → known source severity | Initial resolved row with clear/no invented occurrence; manual occurrence keeps time_created; known severity initialized without another occurrence. |
| Resend with same optional legacy request/item ID after manual resolution | New delivery UUID/time; source may reopen. Same internal UUID at a different Kafka offset applies only once. |
| Same payload without retry identity after manual resolution | A new arrival may reopen under the agreed source-order policy. |
| Batch contains distinct logical keys and valid/invalid members | Publish valid items concurrently, acknowledge only after broker confirmation, return ordered per-member outcomes and exact 202/207/422/503 aggregate status. |
| Same v1 key with different fixed fields or v2 digest collision | Terminal conflict; existing alert unchanged, internal terminal diagnostic retained. |
| V2 impact/severity/runbook changes | New logical key/alert; previous alert remains independent. |
| Alert operator display and managed rename | Detail, source activity and configured Operator columns show the current same-tenant v2 name; v1 shows its exact source string. Rename changes presentation without changing the stored operator ID, identity, CEL or sort behavior. Missing/cross-tenant names do not expose an ID or another tenant's name. |
| Queued Kafka source followed by manual command | Manual command commits with normal revision checks; queued source may apply later. No source_updates_pending rejection. |
| Source suspended plus maintenance; one cause ends | Remain suppressed until the final cause ends; only then can firing re-enter correlation. |
| Unchanged repeats continue for 30 days | Alert inactivity refreshed; incident inactivity still follows its independent non-repeat policy. |
| Purge races with reopening or stale projection replay | Atomic recheck protects a reopened row; deleted UUID never returns through replay; a new external firing can create a new UUID. |
| Elasticsearch/Kafka unavailable | PG history survives; Kafka failure prevents new acknowledged admission, and retained inputs resume through transactional replay. Search reconciles PG independently. Report retention loss explicitly and do not mistake lag for rollback. |

### Alert name (REV-54)

- Verify native v2 `name`: accepted when supplied; blank, whitespace-only, non-string, longer than 256 characters or control-character values rejected with field `name`; v1 still rejects it.
- Verify identity: an unnamed delivery's `key_field` and material are byte-identical to identity format 1; a named delivery uses format 2 and creates a separate alert; the same name updates that alert; a changed name creates another and leaves the old one unchanged.
- Verify the effective name in API detail, Feed, group and count responses, incident and maintenance alert lists: the supplied name, else the v2 `key_field`, else null for v1, including rows written without a stored name.
- Verify Grafana maps `alertname` to `name`, rejects a member without it with an indexed item error and still admits the other members.
- Verify `name` in Feed and preset CEL, sort, grouping and `q`, and in maintenance and correlation rules over inputs recorded before and after the change; alerts with earlier maintenance proof keep processing without snapshot or replay-digest errors, and existing rules and evidence are unchanged.
- Verify the search rebuild adds `name` and `missing_name`, and that ingestion deployed after the processor admits named alerts end to end.
- Check the browser: Feed rows show the name with the message under it and v1 rows the message; alert detail heading, dismiss and link dialogs; Group by Alert name; light and dark themes and narrow width.

### Alert provider (REV-55)

- Verify native v1 and v2 reject `provider` and `alert_rule_url` as unknown fields, and that their alerts store `provider = api` with no rule URL.
- Verify a Grafana alert stores `provider = grafana` and its `generatorURL` as `alert_rule_url`; a missing, empty, non-string, relative, non-HTTP(S), credential-bearing, whitespace-containing or over-2,048-character `generatorURL` stores no rule URL and still admits the alert.
- Verify both fields follow the latest applied delivery, do not change `key_field`, identity material or the semantic revision, and leave maintenance proof and correlation evidence unchanged.
- Verify migration 0060 rejects other provider values and a rule URL without `grafana`, and that rows written without a provider read as `api` for v1 and as no provider for v2.
- Verify the backfill sets both fields from each alert's latest applied source event, publishes a non-semantic projection change, skips alerts that already have a provider and is a no-op when rerun.
- Verify `provider` and `alert_rule_url` in Feed and preset CEL against native evaluation and Elasticsearch, and that the search rebuild adds both fields and their missing flags.
- Check the browser: alert detail Provider and Alert rule link for Grafana and API alerts; the Provider column and editor field; light and dark themes and narrow width.

### Alert environment (REV-85)

- Verify native v2 `environment`: `production`, `integration`, `stage`, `development` and `test` are accepted; `prod` or `Stage` is rejected with `invalid_enum` and field `environment`; an empty string, null or a number with `invalid_string` and field `environment`; v1 still rejects the field with `invalid_fields`.
- Verify identity: a delivery without `environment` and one with `production` keep `key_field` and material byte-identical to identity formats 1 and 2, named and unnamed, against digests computed before the change; any other environment uses format 3 with the name or null in tenth place, so the same payload sent as `stage` and as production makes two alerts.
- Verify the effective environment in API detail, Feed, group and count responses: the sent value, else `production` for v2, else null for v1, including v2 rows written before the change.
- Verify migration 0075 adds a nullable `alerts.environment` that refuses any value but `integration`, `stage`, `development` or `test`, rewrites no row, and that code from before the change keeps working with the column present; production is stored as null.
- Verify Grafana v2 maps the `environment` label: `stage` gives stage and an absent label production; `prod`, `Stage` or an empty value refuses that member with `invalid_enum` naming `labels.environment`, and the webhook's other members are still admitted. Grafana v1 ignores the label.
- Verify `environment` in Feed and preset CEL against native evaluation and Elasticsearch (`environment == "production"` also matches v2 alerts stored before the change; v1 alerts match no value), in sort and in grouping on the Feed and in presets, and that `q` does not match it.
- Verify rules: a maintenance window with `environment == "stage"` suppresses only stage alerts, and a correlation rule grouped by `[application, environment]` puts stage and production failures in separate incidents. Proof and journal rows recorded before the change keep processing without errors, and the maintenance snapshot of a production alert has no `environment` key and equals its earlier bytes.
- Verify the search rebuild adds `environment` and `missing_environment`, that an indexer with the new mapping reports `search_mapping_mismatch` on an index without them, and that ingestion deployed after the processor admits non-production alerts end to end.
- Verify the assistant: alert, incident and selected-alert rows carry `environment` for v2 alerts and none for v1; a search's all-matches breakdown counts each name's environments; preset and rule previews say Environment; the CEL fields its system prompt lists leave `environment` out while its filters accept it; and the names note points to the field. With the configured model, compare the old and new note on the same assistant-learning scenarios, several runs each: no case that passes today drops, and a question whether more than 20 stage and production matches are test alerts, with some production nodes named like `staging-web-2`, is answered from the field and its counts.
- Check the browser: a v2 alert's detail shows Environment after Site, capitalised, and a v1 alert's none; Environment in preset Columns, Sort and Group by and in the Feed's Group by menu for v2 tenants only, not in Global; group headings read like Stage; View alert leaves `environment` out for a v1 alert and keeps it for a v2 alert; light and dark themes and narrow width.

## Alert execution and recovery

**Current scope (REV-34):** Retention-purge cases are future qualification while purge is deferred; see [worker scope](../specs/spec-worker-scope.md#2-assignment-and-data-lifetime-automation). Other execution, fault and load cases remain required.

Require a differential query suite comparing native evaluation with Elasticsearch over every supported construct, null/negation, enums, Unicode case/normalization, literal wildcard characters, long messages, years 0001/9999, pre-1970 instants, microseconds, relative-time boundaries and incident membership. Include invalid syntax/types, cost bounds and all saved-resource profile migrations. A compiled query that differs between paths cannot ship.

Exercise concurrent admission/manual writes, no-op repeats, event duplication/reordering, source crash between PG/Kafka commits, unknown commits, offset loss, blocked partitions, wrong-epoch writers, partial bulk failures, refresh delays, old PITs after purge, note deletion/search removal, SSE loss and subscribe races, identity revocation, slow/background tabs, purge/reopen/admission races, protected-intent failures, rollback restore and index switching. Require zero cross-tenant access, duplicate internal effects, fabricated correlation evidence or retired-content resurrection.

Run the existing concentrated 250/second 24-hour profile, 500/second recovery with continued 250/second input, retained-history growth and prescribed payload/rule/client mixes. Verify complete atomic attachment sets and all existing p99/availability goals. Measure the static/numeric cost budgets and allocations before publishing a qualified profile. Deliver reproducible results, migration/repair/restore runbooks and deployment capability evidence. None of these runtime tests has been performed in this documentation task.

## Operators

For the opt-in isolated local v2 setup (operator section 29), also verify that
bootstrap rejects nonlocal/production databases, restore fences and foreign gate
reasons; prepared keys remain unusable until normal activation; authenticated
serving-member proof rejects stale generation, wrong verifier and untrusted
callers without reflecting secrets; public headers cannot replace pinned mTLS;
and missing/duplicate/query/body keys fail. Verify a real native batch, per-member publication outcomes, resubmission as a new delivery, processing, search and tenant concealment through the running gateway.
Repeated Start/restart must preserve credentials, operator IDs and remote data.

Before implementation is considered complete, verify Grafana failure/partial success during rename/deletion, old/new name reservation, case-sensitive rule-label migration, concurrent rule edits, cancellation restoration, delayed old-label deliveries, and name reuse only after verified completion; also verify name races across tenants; case-only rename and name reuse; duplicate create/rotation commands; timeout after remote success; process death before/after activation; two rotations in parallel; overlap expiry under delayed cleanup; revocation/admission serialization with stale Kong state; prepared-key rejection; copy/revoke races; cancellation versus activation; deletion versus admission/late remote writes; cleanup after name reuse; and policy updates concurrent with unrelated teams under both supported writer modes.

Also verify mixed firing/resolved Grafana batches, required-field failures, timezone conversion, overflow/truncation, same-problem repeat versus new occurrence, body-label/authenticated-operator mismatch, secret absence from UI/logs/job data, successful continuation by non-Grafana senders during Grafana outages, and restore fencing. These are required implementation acceptance scenarios, not a claim that code has been built or tested in this design task.

## Presets

Verify implementation against at least: view-versus-edit separation; Global behavior; Unicode name collisions/reuse; transient filters never saved; suppressed/resolved count parity; all permitted sorts/columns and default tie-breaks; invalid/costly queries; stale environment handling; saved versus candidate preview isolation; no-op/retry/expired-receipt behavior; concurrent saves; delete versus panel-reference creation; historical-copy validation; deletion/name reuse without old-link rebinding; retention boundaries/holds; rollback resurrection protection (replaced by REV-87: a rollback restore brings back presets deleted after its restore point); tenant/revision-bound cursors; late response rejection; role loss with a dirty draft; Elasticsearch/Redis/PostgreSQL outages; and shared count changes without false zero values.

Grouping (REV-44) also requires: create/replace/no-op/history/conflict and retried-command fingerprints with and without `group_by`; rejected unknown grouping fields; exact per-group totals summing to the total on a multi-shard index; the missing-value group last; Status groups agreeing with the Status quick views; severity, status and most-alerts-first ordering; `too_many_groups` above 1,000 values; group row continuation without duplicates or gaps, and a cursor rejected for another group or query; group-list continuation on the same PIT; the temporary toolbar change with Reset, cleared by a new revision or reopening; Feed grouping carried by Save as preset; unchanged dashboard counts with drill-through to grouped results; and one grouped request plus one quick-count request per invalidation while only first rows are shown.

Alarm (REV-58) also requires: create/replace/no-op/history/conflict and retried-command fingerprints with and without `noisy`; existing presets reading as not noisy after the migration; the alarm starting on the results page only for a noisy preset with an exact total above zero, including when a live update brings the first matching alert; stopping at an exact zero, on leaving the page and after a saved revision turns it off; a loading or failed total keeping the previous state; per-tab mute that resets on reopening; the blocked-sound notice starting the alarm on the next click; the Sound tab sample, the switch and Save; and no sound from editor previews or the Feed. Dashboards sound under REV-78; see [noisy dashboard panels](#noisy-dashboard-panels-rev-78).

Deleting a used preset (REV-88) also requires: a delete with `If-Match` and an `If-References-Match` equal to the current `reference_revision` deleting the preset and, in the same transaction, removing exactly its count, table and incident count panels from every referencing dashboard, while the dashboards' other panels keep their ids, settings and positions; each affected dashboard at revision+1 with a history revision and an `updated` activity by the deleting user with `changed_fields` `["panels"]` and the delete's command id; the receipt's `removed_panels` (a string count) and `dashboards` (`[{id, revision}]`); a count batch for an old dashboard revision then answering `409 dashboard_changed`; a stale header (a panel added or removed since) answering `409 references_changed` with `reference_count`, `reference_revision` and the references link, with nothing written; a delete without the header still answering `409 preset_in_use` as before; a retry with the same command and headers returning the stored receipt and changing nothing more, and the same command id with another reference revision answering `409 idempotency_conflict`; references rows carrying `panel_title` (custom title or null) and `panel_type` with total, paging and `reference_revision` unchanged; a save based on the old dashboard revision that still holds a removed panel answering `409 revision_conflict`, while a save to a deleted dashboard still answers 404; in the UI, the modal opening at once while it checks references with Delete off, a used preset listing each dashboard (link opens a new tab) with its panels' titles and types and the button "Delete preset and N panels", an unused preset showing the plain dialog, confirmation sending `If-References-Match` (the empty-set hash too) with the quoted `If-Match`, a UUID `Idempotency-Key` and the CSRF token, the presets list then saying "Deleted “X” and removed N panels from A and B." (also after deleting from the preset page), no Delete for view-only users, focus starting on Cancel and Escape cancelling; and, also in the UI, `409 references_changed` keeping the modal open with the warning, reloading the list and marking new panels New (also when the preset looked unused), a failed references load showing Try again with Delete off, an unknown outcome keeping the modal open with Retry that resends the same command and then rereads the preset and its references, and closing the modal dropping the pending command so another preset's delete never resends it.

## Maintenance

**Current scope (REV-34):** Lease and expiry-latency cases are future qualification; source-driven release acceptance is in the [worker scope correction](#worker-scope-correction). Other cases remain required.

Required tests cover both DST ambiguities and gaps, timezone-only edits, tzdata upgrades, disabled-at-start locking, create/edit at exact boundaries, late creation, repeats/retained matches, real false-to-true and true-to-false changes, manual refiring, first-seen resolved, two overlapping windows plus v2 source suspension, simultaneous ends, disable/re-enable, shorten/extend versus stale leases, deletion versus new causes, delayed input before/after controls, late history corrections, missing proof, crash after every transaction boundary, revision/no-op/retry behavior, tenant/role loss, retained deleted explanation, dependency holds and rollback restore. Verify exactly one effective unsuppression and no expired correlation evidence revival. Execute the selected sustained load and concentrated expiry scenarios before asserting latency.

## Dashboards

Hold a live count refresh while tenant search and the count batch report lag,
then release it and reconcile suppression/search completion. Panel positions,
retained counts and colors must stay steady on desktop, narrow and fullscreen
views; update labels stay readable without transient warning rows. Verify that
actual search failures still identify stale values and blocked source processing
still displays its error.

Verify the 2026-10-08 inline dashboard flow: name-click/pen editing; one-panel
Create/Edit dialogs with Cancel/Escape and focus restoration; each panel's options
including Delete; main-board drag/resize and keyboard alternatives; Save disabled
while clean, enabled for all definition changes, disabled after reverting or saving.
Keep CRUD/layout changes local until one complete expected-revision save. Cover
conflicts, uncertain exact-command retries, remote saves/deletion, access loss,
saved count failures and narrow layouts without responsive repacking of desktop
columns/sizes; vertical compaction applies equally across viewport sizes.

Verify the later fluid-motion/top-compaction correction: sub-cell pointer movement
and resizing follow pixels, with a valid compacted placeholder and smooth neighbor
settling. Cover rapid pickup during a settling animation, reduced motion,
Escape/pointer cancellation, unchanged snapped drops remaining clean, dropping
into empty columns, vertical reorder, gap closure after shrink/delete, sparse
saved layouts opening clean, viewer/fullscreen compaction, and explicit Save of
compacted coordinates. Horizontal blocker order, allowed sizes, non-overlap,
identity/metadata and the final 100-unit bound remain required.

Verify the 2026-10-09 toolbar correction: one editor-only Discard changes button
replaces Pause updates, stays disabled while clean/locked, confirms before reload,
and restores focus correctly on cancel/discard. No pause/resume or draft-count
preview control/request remains. Automatic foreground refresh, hidden-tab
suspension, manual refresh, saved count context checks and fullscreen focus/navigation
continue. Uncounted draft preset references ask users to Save.

Verify the later removal of visible dashboard helper/status text on ordinary,
narrow and fullscreen views. Dirty drafts retain working Save/Discard controls
without the extra reminder; accessible handle descriptions and hidden count status
remain. Following the subsequent same-day correction, Count provenance has no
button, details panel or reserved action row; internal revision/context checks remain.
Count refresh, suppression/lag completion and unavailable/stale feedback must
continue without moving panel positions.

Test duplicate references, same-PIT/clock parity with equivalent feed queries, relative-time boundary, saved-query edits during requests, name reuse, preset-delete/save races, same-value retries, stale revision/draft preservation, exact zero versus failed/partial results, purge and maintenance generation races, index switch, access loss during hidden/fullscreen/dirty views, responsive/keyboard layouts, threshold integer boundaries and deleted-history retention. Include counts/render observations in existing visibility measurements without storing sensitive query text in metrics. No additional dashboard-specific availability promise supersedes reliability objectives.

### Panel types (REV-57)

Verify that existing dashboards, retained revisions and requests without `type` read
as `count` panels with unchanged counts, thresholds and preset references. Create,
save, reload, copy, view as a viewer, open fullscreen and narrow, and read history for
a dashboard mixing count and HTML panels, and one with only HTML panels, which makes
no count request. Sanitizing must remove scripts, event handlers, `javascript:` and
`data:` URLs, iframes, forms, images, headings above `h3` and style properties
outside the allowlist on the server and again in the browser; validate reports the
removals and the dialog shows them. Content over 16,000 characters is rejected.
Changing an existing panel's type returns 422 `panel_type_changed`. HTML panels
never block preset deletion or appear in preset references. The panel dialog keeps
its size when the type changes, and its type dropdown, preview and focus handling
work by keyboard.

### Image panels (REV-62)

Create, save, reload, copy, view as a viewer, open fullscreen and narrow, and read
history for a dashboard with uploaded and linked image panels in both fits, with and
without a title. Uploads accept PNG, JPEG, GIF and WebP and reject SVG, other types,
files whose header is not an image, files over 5 MiB (413), images over 8,000 pixels
and uploads past the 500 MiB tenant quota (409); the same bytes return the existing
image. Another tenant or a signed-out request cannot read an image, and served images
carry `nosniff`, the sandbox policy and a working ETag. Addresses must be `https`
without user information and at most 2,048 characters. A panel with an unknown or
cleaned-up image returns 422 `image_unavailable`; never-used uploads older than 24
hours are removed by later uploads while used images keep serving history. Image
panels make no count request and never block preset deletion. The dialog's source
switch, drop area, fit choice and preview work by keyboard, and a linked image that
fails shows "Image unavailable" on the board.

### Alert table panels (REV-63)

Verify that a table panel saves its preset and `rows` (1 and 50 accepted, 0 and 51
rejected), reloads, copies and shows to viewers and in fullscreen. It lists the
preset's latest matching alerts newest first even when the preset sorts otherwise,
excludes suppressed alerts, follows the preset's saved columns, hides columns from the
right as the panel narrows while keeping Alert, and scrolls rows that do not fit. A
preset edit reloads the panel; the dashboard's live updates refresh it. Table panels
block preset deletion and appear in preset references, never enter count batches,
and keep their type (422 `panel_type_changed`). `newest_first` without a saved preset
is rejected. Rows and links work by keyboard.

### Threshold color picker (REV-64)

Verify that a count panel saves, reloads, copies and shows each palette name and a
custom `#RRGGBB` color, that lower-case hex is stored upper case, and that other
values (`#abc`, `pink`, CSS such as `rgb(1,2,3)`) are rejected with 422. Panels saved
with `blue`, `green`, `amber` or `red` look as before. Palette colors change with the
light and dark theme while custom colors do not, on the board and in the dashboard
list's thumbnails. The picker's tabs, swatches, hex field and hue slider work by
keyboard, Escape closes it, and picks show in the dialog's preview before saving.

### ServiceNow ticket panels (REV-65)

Verify that a ServiceNow panel saves its team, ticket state, detection method and
thresholds, reloads, copies, keeps its type and shows to viewers and in fullscreen,
and that an empty or over-long team is rejected with 422. Against a fake counting
service, check the request parameters for each state and detection, merging with
parameters already in the configured address, and each result: a count with its
threshold color, Team not found, No count, and a timeout, error status, redirect,
oversized or non-JSON reply showing the last count greyed with its age. Without
`KEEP_TICKET_COUNT_URL` the type is disabled and panels say ServiceNow isn't
connected. Answers are reused for 30 seconds and concurrent requests for the same
query share one call. The address's path and query never appear in responses or
logs. Only super admins see the Integrations page and its Test connection action.

### Panel links (REV-66)

Verify that count, table, HTML, image and ServiceNow panels each save, reload, copy and show a
panel link, with and without button text, to editors, viewers and in fullscreen, and
that removing the link removes the button. `http` and `https` addresses up to 2,048
characters are accepted; other schemes (`javascript:`, `data:`, `ftp:`), relative
addresses, spaces, a user name or password, and button text over 40 characters or
with line breaks are rejected with 422. Panels saved before REV-66 load with no
button, and retried pre-REV-66 commands still match. The button opens a new tab with
no referrer, is named by its text, works by keyboard, keeps the count panel's preset
link working, and is inactive while panels are arranged. The dialog shows the
button in its preview before saving.

### Grafana panels (REV-68)

Verify that a Grafana panel saves its address, reloads, copies, keeps its type and
shows to viewers and in fullscreen, and that each address check rejects in the stated
order in the dialog, with the API returning 422 `grafana_url_invalid` for a new or
changed address that is not allowed while an unchanged stored address still saves.
Check the frame's sandbox, no-referrer and lazy loading, that it follows the viewer's
light or dark theme, that embed code yields its `src`, that a blocked or turned-off
panel never creates a frame, that moving and resizing work over frames, and that
`KEEP_GRAFANA_PANEL_ORIGINS` entries with a base path, loopback `http` in development
and ignored entries behave as stated. Only super admins see the Integrations card.

### Incident count panels (REV-69)

Verify that an incident count panel saves its preset, `incident_status` (`open`,
`investigating`, `both`; anything else rejected with 422) and thresholds, reloads,
copies and shows to viewers and in fullscreen, and keeps its type (422
`panel_type_changed`). With alerts in several incidents, it counts each incident once
however many of its alerts match, ignores alerts in no incident, suppressed alerts and
resolved incidents, and follows the chosen statuses: an incident moved to
Investigating leaves a Firing-only count and joins an Investigating one. It blocks
preset deletion, appears in preset references, refreshes with the batch, and colors by
threshold. The dialog preview shows the count with its matching and linked alerts,
and requires at least one status.

### Noisy dashboard panels (REV-78)

Verify that count batch and dashboard preview results carry `preset_noisy` equal to
each preset's saved flag, for count and incident count results, true and false. As a
viewer and as an editor: two noisy panels with alerts create one alarm audio element
that plays once, and the header reads "Alarm playing · 2 panels" with Mute all; a
bell mutes only its panel (pressed, icon only, URL unchanged), muting the last pauses
the sound and shows "Alarm muted · 2 panels have alerts" with Unmute all, and Unmute
all and Mute all act on every noisy panel. A noisy panel at zero shows a quiet bell;
non-noisy, incident count, HTML, image, ServiceNow and Grafana panels have no bell; a
failed batch after a sounding one keeps the last state. An Alert table panel on a
noisy preset sounds above zero and is quiet at zero. A refused `play()` shows "Alarm
waiting for a click" and the next click starts it; another failure shows "Alarm can't
play in this browser". Fullscreen shows the same status and bells, and entering or
leaving it neither restarts nor duplicates the sound, also when a table panel is the
only one sounding. Muting sends no request, a reload starts unmuted, and a muted panel
stays muted through 0 → alerts. Deleting a sounding panel in a draft, or pointing it at
another preset, stops its part; a deleted or denied dashboard is silent. The panel
dialog preview, history and restore views and the dashboards list never sound, panel
positions do not move when the alarm starts or stops, and the preset page alarm is
unchanged.

## Tenants and access

**Current scope (REV-34):** Physical audit cleanup is deferred; verify the 365-day read-time boundary rather than protected cleanup; see [worker scope](../specs/spec-worker-scope.md#2-assignment-and-data-lifetime-automation). Other cases remain required.

Qualify canonical-name collisions, reserved Global/name reuse, atomic creation, creation without grants and the required first administrator (REV-71), duplicate/reordered retries, expired receipts, stale revisions and concurrent last-admin removals. Cover self-demotion, empty/nested/cyclic groups, alternate membership paths, orphaned/recreated principals, unknown versus cached directory evidence and every matrix capability. Verify that Global shows Administration only to global super-admins, with only Integrations and Platform, and that its Operators, Permissions and Access audit addresses are unavailable (REV-72). Verify tenant switching, delayed responses, hidden-resource lookups, audit reader loss, secret redaction, LDAP baseline/diff events, no-op deduplication, 365-day boundaries/protected cleanup and permission-safe restore.

## Reliability

**Current scope (REV-34):** Maintenance windows do not expire on a timer; test edits and deletion against end-time validation and source-driven release instead; see [worker scope](../specs/spec-worker-scope.md#1-maintenance-without-a-scheduler). Other cases remain required.

Run the primary 250/second concentrated-tenant workload for 24 hours, including retained data growth, and larger representative cases for four hours each. Repeat the primary path for v1 and v2 and characterize Grafana adapter overhead. Exercise the selected mixes, valid maximum sizes/batches, UI views and combined rules. Record a ten-minute startup period separately, without hiding subsequent growing backlog. Verify per-logical-key source append order and per-tenant changed order, headroom and all applicable latency objectives.

Keep owns application load/correctness tests. Coordinate dependency fault injection and recovery in approved environments: owning teams perform infrastructure failover/restoration and Keep verifies resulting application behavior. Also test the sixty-second overload burst; two-hour durable backlog and 500/second recovery; tenant fairness; post-commit disconnects; duplicate/reordered messages; leader loss and dependency outages; maintenance expiry racing edits/deletion; restored revoked credentials; deletion/replay protection; and full search rebuild. Require zero cross-tenant effects, duplicate internal effects or application-caused loss of retained acknowledged inputs or revoked-key activation. Assess infrastructure disaster-loss behavior against supplied service contracts rather than assuming a zero-loss capability. A profile is qualified only if its correctness and applicable objectives pass. Executed local checks are recorded separately in implementation status.

## Cross-system acceptance

**Current scope (REV-34):** Scheduled maintenance expiry, maintenance fan-out and maintenance-visibility latency are future qualification; see the [worker scope correction](#worker-scope-correction). Other scenarios and objectives remain required.

The implementation must exercise each supplement's acceptance cases, with requirement IDs and failing evidence traceable to the preserved register. Add cross-subject scenarios: LDAP role loss during a dirty dashboard or key copy; permission edit versus command commit; scheduled maintenance expiry during source backlog and correlation reset; dashboard preset save/delete/count race; incident move/reopen versus source processing; operator deletion versus admitted batch; current source-suspended plus overlapping maintenance; all Global traffic; deleted-resource restoration; and old-worker/new-schema interoperation.

Run sustained 250 deliveries/s for 24 hours and selected four-hour stress variants, full one-tenant concentration, 500/s recovery with 250/s continued intake, the two-hour backlog and 1,000/s sixty-second overload case. Include longest permitted text/Unicode, growing parent history, 24 distinct dashboard panels, relative clock queries, largest qualified maintenance fan-out and atomic correlation attachment sets. Measure p99 one-second admission/authoritative commands, two-second searches/counts and five-second incoming/maintenance rendered visibility as already selected; do not infer one from the other. Availability evaluation retains its rolling 30-day definition and low-volume rules.

Inject process crashes at commit/ack boundaries and coordinate real dependency failures/restores with owning teams. Require zero cross-tenant effects, duplicate internal effects or application-caused loss of retained acknowledged inputs, expired-evidence revival or restored revoked-key activation. Verify secret redaction and no protected browser caches after access loss. Separate application correctness from the supplied infrastructure disaster-loss contract.

## Incidents

**Current scope (REV-34):** Hourly inactivity-expiry cases are future qualification while auto-resolution is deferred; see the [worker scope correction](#worker-scope-correction). Other cases remain required.

The implementation must demonstrate: manual creation without alerts; explicit immutable severity; atomic rollback of a conflicting multi-alert selection; linking a suppressed/resolved alert to an active incident; rejecting membership edits on a resolved incident; an atomic move without dual ownership; reopening conflicts leaving all state intact; lifecycle cycles preserving previous timestamps; repeated deliveries not refreshing inactivity; genuine linked-alert transitions using original accepted times; activity updates taking effect without waiting for the hourly check; an hourly check selecting only due active incidents without rereading activity history; concurrent activity defeating a stale expiry job; expiry preserving alert statuses while releasing ownership/resetting evidence; resolution when the last firing linked alert resolves (source, manual and bulk) with cause `alerts_resolved`, ownership release and no reopening on re-fire, while unlink and empty incidents stay active (REV-46); idempotent retries creating no duplicate history/activity; note revision/deletion affecting current search while preserving history; post-resolution edits not extending retention; and tenant isolation across search, conflicts, assignment and relationship references.

### Link an alert to a new incident (REV-90)

- Verify `POST /incidents/move-to-new` on real PostgreSQL: the new incident is open, unassigned and holds the alert, the source no longer does, its revision advances once with a `move` activity, and a retry with the same command identity returns the first result without a second incident.
- Verify that a stale source revision, an alert the source doesn't own and a resolved source answer 409, a viewer 403 and another tenant's source 404, each with no incident created and ownership unchanged.
- Check the browser: both choices from the Feed, a preset and the alert page; the prefilled title and unselected severity; missing title and severity sending nothing; New incident from an empty list; Create and move for an owned alert; a conflict keeping the typed values and showing the current incident; keyboard use, phone width, light and dark.

### Incident reports (REV-53)

- Verify `GET /reports/incidents` authorization and isolation: view, edit and admin readers get 200, a caller without access gets 404, invalid `from`, `to`, `time_zone` or `compare` values return 422, and another tenant's incidents, rules and assignees never appear (row-level security plus explicit tenant predicates).
- Verify every figure, percentile, series bin and breakdown row against hand-computed values on a seeded history with manual and correlation incidents, reopenings, investigating, assignment, reassignment, unassignment, eligibility loss, `alerts_resolved`, a deleted rule and a retired incident; check new versus reopened, carried-over assignees, the assignee at resolution, Inactivity at zero, the 50-row cap with Other and deleted-rule naming.
- Verify periods across time zones and daylight-saving changes (hour, day and week bins with 23- and 25-hour days), the 90-day coverage clamp and its note, and that comparison is offered only when the previous period starts at or after the horizon, never for 90 days.
- Verify that when the assignment-history query exceeds its time budget the report returns every other figure and marks first response and the assignee breakdown unavailable, and that the page offers Retry.
- Measure p99 within two seconds on a seeded tenant of 20,000 cycles in 90 days and 200,000 activity rows, with the migration 0058 indexes in use (N3; reliability operations 5).
- Check the browser page: loading placeholders, Refreshing… with figures kept, empty, partial and error states with Retry; light and dark themes, phone width, keyboard use and labels, the chart's table alternative, and breakdown rows opening the Incidents list filtered by group and created time.

### Incident path on alert details (REV-59)

- Check the browser: an alert opened from an incident's linked alerts shows Incidents and the incident title in its breadcrumb and Back to incident, Previous and Next stay inside the linked page and keep that path, an alert opened from a preset keeps its preset path, and a direct alert link starts at Feed.

### Incident list link counts (REV-56)

- Verify every `GET /incidents` row returns `total_linked`, `suppressed` and `unavailable` equal to the detail for the same state, under the API's restricted role: distinct current references including unavailable ones, unlinked references excluded, dismissed or maintenance-suppressed retained alerts counted as suppressed, a resolved incident keeping its current links, and an empty incident at zero.
- Verify a row whose retained linked alert lacks complete maintenance proof returns `suppressed: null` with its total while the page returns 200, and that the detail still returns 503 `maintenance_proof_unavailable`.
- Measure a 200-row page over 20,000 current links, one incident holding 10,000, within two seconds (N3; reliability operations 5).
- Check the browser column: "N linked" with nonzero suppressed and unavailable parts, the total alone while proof is pending, "—" only for a row without counts, and narrow-viewport layout.

### ServiceNow tickets on incidents (REV-70)

- Verify `POST /incidents/{id}/ticket` links, changes and unlinks a ticket on open, investigating and resolved incidents; each effective change advances the revision and records one `ticket` activity with the new and previous link and number, a no-op records nothing, a retry with the same command identity returns the first result, a stale revision returns 409 with nothing changed, a viewer gets 403 and another tenant's incident 404.
- Verify 422 `ticket_url_invalid` for another host or port, a path outside the base path, `http` against an `https` ServiceNow, a user name or password, spaces, over 2,048 characters, a number without a link and a malformed number; that numbers are stored upper case; and that without `KEEP_SERVICENOW_URL` linking returns 409 `servicenow_not_configured` while unlinking works. Resolving and reopening keep the link, and last activity does not move.
- Check the browser: the row hidden without configuration or a ticket; linking by link and by number with the live checks; Create opening the prefilled form and linking back; Change and Unlink; viewers seeing only the link; two tabs showing the conflict without overwriting; the activity entries; the Integrations card; keyboard use and phone width.

## Identity

**Current scope (REV-35, REV-34):** LDAP-change propagation timing (item 2) and assignee cleanup (item 4) are future qualification; verify explicit publication instead; see [worker scope](../specs/spec-worker-scope.md#4-directory-synchronization-is-nice-to-have). Other items remain required.

**REV-73:** items 1–5 describe password sign-in and the ADAPI directory; items 6–11 add its sign-in publication, search, save on pick, publication and removal checks. Plan criteria A1–A27 of the 2026-11-15 change map onto them as noted. See [identity configuration](../specs/spec-identity-configuration.md) and [tenant access 5](../specs/spec-tenant-access.md#5-directory-selection-and-visibility).

**REV-75 and REV-76:** item 12 checks the daily scheduled refresh and item 13 that Keep no longer tracks disabled or deleted people. REV-76 replaces the disabled-person checks of items 1, 2 and 6, as those items now say. The plan criteria of the 2026-11-17 change (A2–A8, B1–B9) map onto them as noted.

1. Sign-in (identity 2–3): the correct username and password signs in, sets the cookie and `/auth/session` reports `global_super_admin: true` for a member of the configured group (A1); a wrong password returns 401 `authentication_rejected` with no cookie and no session row (A2); an empty password never reaches LDAP (A3); a person ADAPI reports with `userAccountControl` 514 and the right password signs in, because REV-76 removed the disabled check (formerly A4: the same 401); LDAP or ADAPI down returns 503 `sign_in_unavailable` with no session (A5); a first sign-in of a person in no granted group gets Global edit and saves the principal (A6). The bind uses the configured format and UTF-8 password bytes, and a mixed Hebrew/English password works on the local OpenLDAP (A9). The password never appears in logs, `auth_sessions` or `audit_events` (A10). A WhoAmI answer naming someone else is refused without calling ADAPI, `u:DOMAIN\name` and the OpenLDAP `dn:` form pass, and zero or two ADAPI rows return 403 `account_not_in_directory` or `account_ambiguous` (A20). No OTP enrollment or challenge exists.
2. Directory changes through the refresh (identity 6–7; worker scope 4): after removing a user from a granted group in the directory, a refresh changes their access, ends no session and records audit (REV-76 replaced the disabling case); a granted group root stays a group, not a tombstone; a group with a member that the batch lookup omits still publishes (A13, through `run_cycle` and through `directory --once`). Cover direct and distribution-group membership, alternative paths and super-admin loss through an already-open API/SSE session. At company-like size (3,000 users with sessions, 20 groups of 200, 50 ms per call), the refresh publishes within 60 seconds per evidence with at most 60 + 20 × 6 ADAPI calls, and one failing or oversized team does not block the others while the command exits non-zero naming it (A25).
3. Outages (identity 9): ADAPI or LDAP failures never establish deletion or an empty roster; existing sessions keep last-known access; sign-in returns 503; picker search falls back as specified; a failed refresh preserves the last complete evidence and reports its failed roots.
4. Last-admin protection and concurrent grant edits, external admin vacancy, assignee cleanup and inaccessible-tenant discovery checks.
5. Sessions and sign-out (identity 4, 5, 10, 11): a session is valid after 31 minutes idle and refused after 24 hours (A7); sign-out ends the session locally and its response has no `logout_url` (A8); signing in with an old cookie present revokes the old session (A24); known revocation applies during an outage; pod restart preserves the checkpoint; a stale database restore invalidates sessions and keeps the restore gate.
6. Sign-in keeps the stored person current (identity 3): a person an earlier version stored as ineligible signs in and is stored as eligible; no sign-in ends another session; a stored row still unusable after the sign-in's publication returns 503 `sign_in_unavailable` with no session; an unchanged sign-in does not advance `directory_revision`; sign-in while human authorization is gated returns 503 with nothing published (A23).
7. Picker search (tenant access 5): input such as `x)(objectClass=*` is escaped in the outgoing filter, and the browser finds a user by display name (A11); a 1,000-row answer tells the user to type more in the API metadata and the picker (A14); a repeated search within two hours does not call ADAPI, a search after the TTL does, a search with Redis down still works, and save on pick always calls ADAPI (A19).
8. Save on pick (tenant access 5; worker scope 3, 4 and 6): an unsaved group is granted at once and its members, including those reached through a distribution group, get the role, while a viewer gets 403 (A12). With 50 ms per call, a 1,500-member group saves inline with 200 within 8 seconds using at most 1 + 1 + 30 ADAPI calls and every member's display name; a group slowed past 7 seconds returns 202 with nothing published by the request, polls return 202 until the background save finishes and then 200, and the pending row is gone (A22). The background save is safe (A26): polls never call ADAPI; two API apps and concurrent polls produce one lease and one publication; a late lease owner's result changes nothing; an expired lease is handed over and completes; a member signing in mid-save keeps the newer row; an ADAPI failure polls as 503 `directory_unavailable` and `retry: true` completes it; a group over 10,000 objects fails with `directory_group_too_large` while `directory --once` still publishes everything else; shutdown during a save releases the lease and joins the executor before the pool closes; a viewer gets 403 on POST and GET; and `directory --once` saves a pending row nobody is polling.
9. Concurrent publications (identity 7): a save that publishes while a refresh is reading does not make the refresh drop its updates, and a save rejected twice returns 503 `directory_busy` (A21). A 10,000-member publication holds the identity guard for under one second while a concurrent loop of grant mutations sees no `lock_timeout` errors (A27).
10. Removal (REV-73): migration 0070 applies cleanly with the 0001–0069 checksums unchanged (A15). No Keycloak or OIDC remains in code, configuration, tests or current documents, except lines that say REV-73 removed them, and no Keycloak container runs on the local stack (A16). The sign-in page is served at `/sign-in` through production-style routing, and a workspace 401 lands on `/sign-in?return_to=…` (A24).
11. Local stack (identity 14): local OpenLDAP and the mock ADAPI start with local Start; existing local grants, assignments and dashboards still belong to the same test users after the one-time principal remap (A18); browser journeys cover sign-in, wrong password, sign-out, save on pick, a group grant and super-admin access.
12. Daily scheduled refresh (REV-75; worker scope 4; identity 7, 9 and 13): the rendered CronJob runs `python -m keep.identity.worker --once --budget-seconds ${RUN_BUDGET_SECONDS}` without `--bootstrap`, with schedule default `0 2 * * *`, `concurrencyPolicy: Forbid`, `startingDeadlineSeconds` 3,600, `activeDeadlineSeconds` 2,100 above the 1,800-second budget, `backoffLimit: 0`, `restartPolicy: Never`, a suspend parameter, the migration Job's security context and explicit `KEEP_DIRECTORY_BOOTSTRAP_QUALIFIED=false` and `KEEP_POOL_SIZE=2` (A2). Both entry points log as service `api`, role `directory-refresh`, with every field registered; stdout lines and exit codes are unchanged (A3). With the job's command, removing a member of a group granted Editor and running it makes that member's write 403 (404 with no grant left), and adding them back allows it again (A4). With ADAPI stopped, the run exits 1, reports every failed root and leaves `directory_root_checkpoints.verified_at` and signed-in sessions as they were (A5). A spent budget or SIGTERM fails the remaining units as `directory_stopped` without interrupting a publication, keeps published units and still reports (A6). The load-test bundle renders the CronJob suspended with its allowlists (A7). A DSN, an ADAPI address and the ClientId never reach stdout or a record (A8). No OpenShift run is claimed from local results.
13. No disabled or deleted people (REV-76; identity 3, 6–11; tenant access 3–6): ADAPI reads ignore `userAccountControl`, and a person missing from both endpoints is reported as not found but neither stored nor negated, while a missing group still tombstones (B2). A person reported with 514 signs in; no row still gives 403 `account_not_in_directory` (B3). No publication sets `auth_sessions.revoked_at` (B4). A pending pick of a missing person does not fail the other people of its refresh evidence (B5). A person stored as ineligible or deleted is lifted by sign-in, by a pick and by the refresh (B6). The local `local-disabled` user and the disable hooks are gone (B7). Exact person lookups call `/users/user`, while batches and searches stay on `/users`, as the mock's request log shows (B9).

## Correlation

Verify same-alert multi-condition matches; independent condition windows; no-op repeats after reset or restart; equal-time boundary ordering; permitted group movement; grouping A→B→A; old-generation resolution; competition between creation/addition and manual linking; no partial attachment set; delayed unsuppression without shifted membership; exact expiry boundaries despite late cleanup; stale alert revisions; crash/replay idempotency; blocking/quotas; and side-effect-free tests.


## Review regression cases

- Navigate between operational pages, administration tabs, Home and browser
  history after sign-in: preserve the mounted workspace without starting another
  initial session check. Switching tenants must clear the old tenant's content
  while the destination loads. Periodic expiry checks and sign-out must still
  clear protected content. The expired-sign-in recovery page remains accessible
  without mounting the operational workspace.

- Hold initial and refresh responses on list pages: no empty-state claim before
  the first successful response, no replacement of a confirmed empty state during
  same-query refresh, and no layout movement from routine warning/loading rows.
  Include saved preset results, maintenance timelines, populated results, changed
  filters, empty-to-populated transitions and failures before/after success.

- Compare both native schemas with the field inventory: missing required fields, optional omission versus null, unknown/generated fields, immutable identity inputs and v1/v2 separation.
- Exercise every alert-owned route, typed command value and DELETE header. Verify atomic bulk results, consistent duplicate selection, conflicting duplicate revisions and reauthorized retries.
- Race admissions in different tenants with source processors paused. Broker-confirmed items remain accepted without a PG capacity reservation; no legacy inbox/outbox row is created. Source replay applies each delivery UUID once and records terminal semantic rejection safely.
- Change alert status manually while source suppression and maintenance overlap. Source causes remain; maintenance expressions are recomputed and only their own false matches are released. Effective suppression and correlation reflect the remaining union.

## Assignment-based alert status (REV-27)

- Cover firing/resolved × assigned/unassigned, independently of legacy acknowledgement values; suppressed alerts follow the same matrix.
- Cover self assignment, assignment to another eligible user, reassignment, no-op, unassignment, resolution, repeated firing, new source occurrence and manual reopening. Verify authoritative revisions, activity, permission/eligibility checks, atomic bulk actions and uncertainty/replay handling.
- Reject retired acknowledgement commands and attempts to write lifecycle `acknowledged`; preserve stored receipts and historical activity. Verify current detail/feed/preview/incident-linked/maintenance-affected responses omit legacy ownership fields and derive status consistently. Known lost eligibility clears visible ownership; outages retain trusted data.
- Verify CEL equality/inequality/membership/presence for `display_status` and native/search equivalence under tenant and suppression filters, including page/count parity. Existing mappings/digests, old CEL rules and saved acknowledgement sorts keep their compatibility semantics; rule profiles and derived-status sorting reject the feed-only field.
- Check one detail assignment menu, bulk self/other/unassign, no independent acknowledgement actions, quick views, responsive status labels, retained activity, preset defaults and legacy column adaptation without automatic shared saves.
- Check sortable headings on All alerts and saved preset results cycle ascending, descending and regular order across server pages; changing sort restarts pagination and clears selection. Preset overrides replace the saved multi-field sort in read-only previews, and the third click restores the saved definition without a shared save. Unsupported derived/composite headings stay static.
- Regenerate and check API types; record executed checks and any unavailable dependencies in implementation status. These checks do not establish production qualification.

### Timed dismissal (REV-49)

- Validate `set_dismissal` values: duration and until forms, server-clock durations, the 30-day bound, an end not after the clock, firing-only dismissal and change, ending in any state, no-ops, replayed and conflicting command IDs, stale revisions, view-only callers, the reason note and bulk rejection.
- Verify effective suppression at the boundary: suppressed before the end and not at it, for detail, feed, groups, counts, Include suppressed, the hidden count, incident linked views and CEL `suppressed`, with page/count parity and an unchanged stored `suppressed` flag and maintenance proof.
- Verify a new source or manual occurrence ends the dismissal, resolution keeps it, and the next source input or command after the end records Dismissal ended at the end time; reads before then report it expired and notes do not record it.
- Verify correlation ignores a dismissed alert and removes its evidence, time passing, Undismiss and Change create no evidence or qualifier, a maintenance release during an active dismissal creates none, and the first source input after the end behaves as a source-driven final maintenance release.
- Verify `next_change_at` on feed, group and count responses and that an open Feed shows the alert again at the end without another action; check the dialog's duration, custom and date forms, errors, Change dismissal, Undismiss and the Suppressed indicator in light and dark themes and at narrow width.

### Current alert JSON viewer (REV-28)

Verify View alert is available to readers and editors on alert detail, shows the loaded detail response as formatted JSON without another request/mutation, leaves out the other schema version's source fields (a v1 alert shows no `component`, `site`, `impact`, `runbook_url`, `name` or `environment` (REV-85); a v2 alert no `object`), scrolls long payloads on narrow screens, and closes via Close, Escape and backdrop while preserving keyboard focus and readable content in Light and Dark themes. With the dialog open, verify Ctrl+F opens the find bar in the top-right corner with the field focused and the JSON not moved, matches are case-insensitive and highlighted with an "n of m" count ("No results" when none), Enter and Shift+Enter step and wrap, the first Escape closes only the bar and returns focus to the JSON, and a second Escape closes the dialog.

### Bare CEL field identifiers (REV-29)

Verify direct approved field references, string methods on bare fields, `has(field)`, and `incident_ids` membership compile and produce equivalent native/search behavior to their `alert.field` compatibility spellings. Reject unknown bare identifiers and fields unavailable in the current context. Confirm editor suggestions, field chips, `has()` completion and quick views insert bare identifiers, while saved expressions using the old prefix remain executable without rewriting.

## Kafka-first redesign (REV-33)

Verify the [normative Kafka pipeline](../specs/spec-kafka-alert-pipeline.md) separately from legacy cutover compatibility tests:

- HTTP: no PG connection at ingress; immutable receive/default time and UUID across three attempts; concurrent partial batches; broker acknowledgement before202; failed Kafka503; no backlog gate; legacy IDs syntax-only; removed receipt lookup; five-second request and ten-second gateway deadlines.
- Source: partition append order despite reversed UTC, PG commit before Kafka failure, immutable replay after manual edit, transaction unknown outcome and fenced rebalance, duplicate UUID at another offset, mismatched UUID bytes, client resubmission and unchanged-repeat evidence, terminal semantic rejection, no offset advancement on transient failure.
- Correlation/maintenance: tenant changed order, manual resolve atomic evidence removal without incident unlink, ignored manual reopen/assignment/notes, delayed source after boundaries, exact release snapshot/origin provenance, all supporting source inputs consumed, inline release first discovered by manual edit, independent causes, equal-time control wins and clock-health faults.
- Search: lost manual/relationship/suppression/deletion hints, complete authority pass with captured lower bound, write behind cursor, newer version fencing, purge/tombstone, concurrent writes during rebuild and epoch cutover, scan progress during Kafka outage.
- Gateway: actual open-source Key Auth and installed policy plugin, prepared deny/current allow, revoked/expired deny, stale generation rejection, node-local identity and complete serving pool, exact digest/tenant/expiry proof, clock failure, erased plaintext cleanup, final rename/cancel phase, bounded authorization lifetime and deletion offset barrier.
- Migration: old work drained, new groups start at captured topic boundaries, active legacy writers refused, incompatible saved correlation CEL/grouping blocked by parsed field reference, edited rule starts fresh epoch, old event schema never consumed as new.
- Recovery: retained minimal delivery/key fences, outstanding publication/proof holds, missing protected replay baseline keeps restore closed, explicit Kafka low-watermark loss interval and reviewed reset. No client receipt service or zero-loss promise beyond supplied retention.

Production capacity, multi-node failover/rebalance, clock-discontinuity and rollback-survival runs remain required even when focused local tests pass. Actual results and remaining gaps belong in [implementation evidence](https://github.com/keep-alert-operations/keep-delivery/blob/main/docs/kafka-first-implementation.md).

## Kafka topic incarnation (REV-41)

- Source: another delivery at a recorded coordinate rolls its application back and
  records `source_coordinate_conflict`; only that partition is fenced, with no timed
  retry, and unrelated partitions continue. Other retained failures log the
  exception class and code, never exception text or payload.
- Assignment: on a real broker, a received topic deleted and created again is refused
  before any producer, offset or input, with `source_topic_identity_changed` per
  assigned partition; an unrecorded identity also refuses. A full-width topic ID and
  a Windows client's 32-bit halves of the same ID compare equal.
- Cutover records both topic IDs. `--record-topic-identity` requires stopped pipeline
  groups, refuses a partition that ends below a recorded position or source result or
  holds another record at the last result, and commits no offsets.
- Qualify topic ID support and a broker-storage loss drill on the supplied broker in a
  disposable environment; local tests do not establish that.

## Quieter alert, preset and dashboard screens (REV-43)

- Feed and saved-preset rows: the ⋯ menu offers Assign to me or Unassign and Resolve
  or Reopen with the row's observed revision, closes on Escape and outside clicks,
  returns focus to its button, opens upward near the bottom of the table and never
  navigates; viewers see no menu. The message still opens the alert.
- Healthy live delivery shows no header status; degraded or unavailable delivery
  shows the notice with Refresh, and lagging search shows the catching-up notice.
- No revision numbers on the saved-preset and dashboard headers, the presets list,
  dashboard cards, alert detail or the dashboard newer-version notice; conflict
  handling and history pages still use revisions.
- Quick views: no Active view, a dot per severity and status view, counts intact.
- Rows show coloured severity and status text without marks, no source line or New
  chip; alert detail drops its source line. Relative times update while visible and
  keep the exact time and timezone in the tooltip, in Light and Dark and at a narrow
  viewport.

## Assigned to me and the quick-view toggle (REV-45)

- Feed, saved-preset results and the preset editor preview send `assignee_id` equal to
  the signed-in principal's ID, composed with the applied CEL, text search and
  Include suppressed; All removes it and nothing is saved.
- Its exact count comes from the same quick-count batch as the other views; it has
  no dot and follows the status views after a divider.
- Pressing the selected quick view again selects All and restores the unrestricted
  result; pressing All keeps All.
- A temporary grouping change on saved-preset results shows Reset, which returns to
  the saved field.

## Several quick views at once (REV-86)

- On the Feed, saved-preset results and the preset editor preview, Critical, High and
  Firing pressed in any order send
  `(applied) && ((severity == "critical") || (severity == "high")) && (display_status == "firing")`,
  with the three pressed and All not; in Global the severity views are Error, Major
  and Warning. Adding Assigned to me ANDs its `assignee_id` condition.
- One view on composes exactly as before REV-86; a saved preset with no view on still
  uses its saved preview with the observed revision, and nothing is saved.
- Pressing a view that is on turns only that view off; turning the last one off, or
  pressing All, leaves All on and restores the unrestricted result.
- The quick-count batch is unchanged: each view's count is the applied filter with that
  view alone, whatever is on.

## Presets and dashboards delete without recovery evidence (REV-87)

- With the `recovery` gate off and no evidence store, an editor deletes an unreferenced
  preset and a dashboard: 200 with the deletion receipt; the active URL answers 404; the
  final history revision stays readable; the name can be reused; one activity event and a
  live hint are committed with it.
- Reference blocks, stale revisions, repeated and conflicting commands, expired results,
  lost access and CSRF behave as in [Presets](#presets) and [Dashboards](#dashboards),
  and a refused delete writes nothing. Under REV-88 the reference block applies only to a
  delete without `If-References-Match`; with a matching header the delete also removes
  the preset's panels (see "Deleting a used preset (REV-88)" under Presets).
- A protected delete job started before REV-87 blocks a new delete of its resource with
  `409 deletion_pending` and still resumes through its evidence path.
- History cleanup and command-result compaction erase a `committed` delete's content after
  90 days as for any final delete.
- Maintenance window and correlation rule deletes keep the protected path and its gate.
- This replaces the Presets item "rollback resurrection protection" for presets and
  dashboards: a rollback restore brings back those deleted after the restore point.

## Worker scope correction

- End/disable maintenance without another source input: detail, search and cause
  lists remain suppressed. A note/correlation read does not release it. A source
  repeat received after the boundary releases only ended causes at receive time;
  overlapping/source suspension still applies. Delayed in-coverage input remains
  covered. Preserve pre-cutover history and no-backfill controls.
- Deferred role startup fails before connecting to services. New maintenance
  controls create no active fan-out jobs; migration preserves old job evidence.
- Operator HTTP covers all gateway/Grafana phases, returns no premature success,
  exposes uncertain/partial failure, and creates no duplicate identity on retry.
  Deleted-operator final-policy failure remains recoverable; cancelling initial
  deletion follows resumed setup. Concurrent requests respect the original leases.
- Browser retains pending state until completion, exposes failed operation recovery,
  uses the extended operator-only timeout and never advertises background progress.
- Qualify actual backend/provisioning DB roles, proxy deadlines, shutdown/disconnect,
  fleet-wide gateway proof, production concurrency/capacity and migration rollback
  independently of synthetic local tests. REV-75 is that accepted design for a
  daily scheduled refresh (identity item 12); an automatic or more frequent
  directory refresh still needs its own design plus nested-group/freshness/outage
  qualification.

## REV-36 Product API live publishing

Verify that Product API startup/shutdown owns a bounded background publisher,
blocking dependencies do not stall HTTP, Redis failure preserves pending hints,
repeated/replica publication preserves newer generations, domain RLS and SSE
authorization remain intact, and SQL pools close only after publication drains.
Ingress starts neither publisher nor subscriber. Apply 0047 and confirm the
separate live role is rejected; qualify combined API resource use and Redis loss
with PostgreSQL reconciliation in the supplied deployment. See
[worker scope](../specs/spec-worker-scope.md#6-live-updates-inside-the-product-api).

## Alembic migration conversion (REV-38)

Require fresh installation and repeated no-op execution from the packaged wheel;
all historical SQL bytes/checksums and numbering gaps must remain unchanged.
Exercise adoption of full and partial legacy histories without replaying applied
SQL or changing existing ledger timestamps/application data. Reject altered SQL,
checksum mismatches, missing/unknown migrations, history gaps, multiple heads and
version/ledger disagreement before committing any change. `current` must not
adopt or mutate a legacy/fresh database.

Using isolated real PostgreSQL, prove complete rollback of adoption and pending
DDL/ledger changes after a later revision fails, successful retry, serialization
of two migration processes under the original lock, unchanged tenant RLS, and
no API/worker access to either migration ledger. Verify native Alembic CLI and
existing Python/CLI deployment entrypoints, including execution from a wheel
without a source checkout. Reject arbitrary stamp, downgrade and offline paths.
Run affected API/identity/maintenance/search SQL compatibility cases. Existing
Kafka/scheduler cutover prerequisites and production qualification remain separate.

## Isolated cluster initialization and serving proof

Exercise initial development search activation on real isolated PostgreSQL and
the supplied HTTPS Elasticsearch version. Require strict mapping, external
version protection, refresh-visible exact totals/counts, native CEL equivalence,
tenant isolation, PIT pagination, tombstone replay and atomic alias checks.
Verify worker-role SQL permissions, fresh activation, matching repeated execution,
crashes after reservation/index creation, cleanup uncertainty, target/config/epoch
conflicts, populated authority, active writers, stale clocks and restore fences.
Failures must not open the initial gate; retries must not adopt unrelated data.

Exercise the private operator helper's actual caller/response contract with
selected active/prepared keys and credential-ID-only old/revoked policy proof.
Require fresh nonce, all exact serving members, policy digest/generation, tenant,
expiry, current operation/lease/binding and before/after checks. Reject wrong
secrets, unknown/duplicate/missing nodes, redirects, malformed/oversized replies,
partial timeouts and concurrent invalidation. Verify no alert is admitted and no
credential is reflected in errors/logs. Execute real Kong/Grafana lifecycle checks
against the eventual supplied binding before claiming that integration qualified.
Verify OpenShift restricted execution, private routing, direct member TLS/DNS,
startup order and replacement/requalification. Record local and target-cluster
evidence separately.

## Observability (REV-74)

Check the [observability](../specs/spec-observability.md) contract on isolated real
services. Local results do not establish company collection, the deployed logs
cluster or a production 30-day indicator.

- **Records.** Every process writes only valid records with the required fields;
  every emitted event is in the catalog and every field in the registry with one
  type; existing message-asserting tests pass unchanged. Each HTTP request yields
  exactly one request record whose request ID equals the `X-Request-ID` response
  header, and every other record of that request carries the same ID.
- **Alert lookup.** An alert sent through the stack, then acknowledged and resolved
  in the UI, is recovered by its alert ID from the source processor, correlation,
  indexer and Product API indices in time order. The same alert is found by
  application and component alone in every service's index including ingestion, and
  its source-processor record holds every submitted field unchanged. A member
  rejected at validation and a member whose publication was unconfirmed each leave
  an ingestion record with the whole alert.
- **Alert flow.** One alert sent through the stack leaves, in each of ingestion, the
  source processor, correlation and the indexer, the steps of
  [observability 3](../specs/spec-observability.md#3-alert-content-in-logs) in
  sequence order, every one carrying the identifiers of its pass. The delivery ID
  returns the ingestion, source-processor and correlation steps of one arrival, and
  the changed-event ID the indexer's. A repeat, a clear, a replayed delivery, a
  delivery refused after acceptance, a rejected member, an unconfirmed publication
  and a change that needs no correlation each leave the step that names them. An
  application or decision that rolls back leaves its failure record and no record
  of the effect. With the outcome-only setting each service writes only its outcome
  records and every failure.
- **Actions on an alert.** Assigning, resolving, reopening, dismissing and noting
  an alert in the UI, linking it to an incident and a bulk command each leave
  `alert_changed` with the cause, the user, the status before and after and the
  revision, the request ID of the response, and the changed-event ID under which
  correlation and the indexer then record their own steps. A refused command
  leaves only its request record with the error code. A command whose
  transaction rolls back leaves no `alert_changed`.
- **Real user monitoring.** Using the UI produces page views by section, page
  load timings, the browser's own count of API calls by the application's route
  templates, and live-connection time. An unhandled JavaScript error appears in
  the browser index with its class and the user, and without its text. The
  endpoint accepts a batch only with the session and its CSRF token, answers
  "not found" when the setting is off, refuses a malformed batch whole and a
  session that sends too often, and counts an event outside the closed sets as
  invalid.
- **Sign-in outcomes.** A sign-in leaves exactly one of `sign_in_completed`,
  `sign_in_rejected` and `sign_in_unavailable`, under the request ID of its
  request record, and increments the event counter with the same outcome and
  reason. A completed one carries the user ID on the event and on the request
  record. A rejected one carries its reason at `info` and no user; an
  unavailable one is a `warning` that names LDAP or ADAPI. A sign-in that fails
  after the bind for a database outage, a closed restore gate or an unexpected
  error, or that outlasts the request's time, is still one unavailable event
  under the error code the person was answered with. A reason is one of
  the fixed codes or `other`. The typed username, the password and an error's
  own text are in no record. Missing sign-in settings are reported once for
  each process, by setting name only.
- **Never logged.** Credentials, session cookies, tokens and user names carrying
  canary strings appear in no record, including unhandled-exception paths. Alert
  fields appear only under the alert object, never in a metric label or an error
  field.
- **Relevance.** An idle dashboard left open for ten minutes produces only summary
  records for its automatic refreshes. A persisting failure is recorded at most
  once a minute.
- **Coverage.** Each catalogued flow and failure has a test that triggers it and
  asserts its log event and metric. Every registered route has exactly one service
  level class. Stopping Kafka, PostgreSQL, Elasticsearch, Redis and Fluent Bit in
  turn produces the expected events and metrics.
- **Shipping.** Each service's records arrive only in that service's index, and a
  full run ends with no record rejected by Elasticsearch. With Fluent Bit stopped
  for five minutes every service keeps working, ingestion admission latency is
  unchanged, stderr holds every record, queued records arrive afterwards and any
  beyond the queue limit are counted as dropped. With Elasticsearch stopped for
  five minutes no record is lost or duplicated. The logs and alert-search targets
  work as one cluster and as two.
- **Event metrics.** Each step of an alert sent through the stack increments the
  counter of its own name in the service that took it, with the same outcome
  and reason as its record, also when the record is not written. The stage
  timings appear in the delay and duration histograms, whose buckets hold the
  1, 2 and 5 second thresholds. Consumer lag follows the broker. Every alert
  rule passes its unit test and the rule file loads.
- **Metrics.** `/metrics` answers on each process's metrics port and not on any
  public application port. No metric has a label outside the allowed list, and no
  label's value set grows with tenants, alerts or users. Indicator recording rules
  and alert rules pass rule unit tests, including minimum-observation guards.
- **RUM.** Browser journeys produce the expected numbers for a page load, a section
  change, a forced API failure, a dropped live connection and a thrown JavaScript
  error. The endpoint rejects unauthenticated, oversized and malformed batches,
  limits a session's rate and leaves the session's activity time unchanged.
- **Cost.** With instrumentation on, admission p99 and source-processor throughput
  stay within their normal run-to-run spread, and the measured log volume per
  delivery is reported. With every new setting unset, behavior is unchanged except
  that stderr logs are structured.

## V1 alerts as sent and Grafana v1 (REV-77)

Check [alert operations 3, 4 and 10](../specs/spec-alert-operations.md#3-managed-field-catalog)
and [operator operations 30](../specs/spec-operator-operations.md#30-grafana-webhook-to-native-v1-rev-77).
The plan criteria of the 2026-11-18 change (A1–A11) map onto these items as noted.

1. **Stored as sent (A1, A2).** A native v1 alert with `object` and `major` is stored
   and searchable as `object` and `major`, with `component` null; `severity == "high"`
   does not find it. A v1 clear resolves it and keeps `major`; a later `error` for
   the same key is an `identity_conflict`. A source update to a v1 alert stored
   before REV-77 converts it first, with no activity row for the change of words.
2. **V2 unchanged (A3).** v2 alerts keep `component` and critical/high, and S3 passes.
3. **Conversion (A4, A5, A10).** The conversion rewrites Global's presets, maintenance
   windows and correlation rules, then its v1 alerts, with new revisions and no
   change to history or proof. Rewritten definitions match as before; an alert a
   window suppressed stays suppressed and creates no incident; an expression it
   cannot rewrite safely is listed and left as it was; specific tenants are not
   touched; a second run changes nothing; `--reverse` restores the old words.
4. **Older records (A9).** Correlation and maintenance accept journal rows and proof
   recorded before REV-77, and that proof still compares byte-identical.
5. **The UI (A6, A7).** In Global, alert details show Application, Object, Node
   name, Operator and Provider, with no Component, Site, Impact or Runbook. Columns,
   sort, grouping and quick views use Object and Error/Major/Warning. Specific
   tenants are unchanged.
6. **Grafana v1 (A8).** A standard Grafana webhook to `/api/ingest/v1/grafana`
   creates a Global v1 alert with provider `grafana` and the rule link; a resolved
   member resolves it and keeps its severity; a missing label is a 422 naming
   `labels.<name>`. The v2 Grafana route is unchanged.

## Keep assistant (REV-79)

Check [Keep assistant](../specs/spec-assistant.md) and the REV-79 banners in alert
operations 18 and 27, incident operations 9, tenant access 8, shared system contracts 9
and 19, observability 4 and 7–9, and reliability operations 8, 10 and 12. The plan
criteria of the 2026-12-07 change (A2–A19) map onto these items as noted. Items 19 to
24 cover the selected alerts (REV-80); items 25 to 27 cover a new message cancelling
the waiting change and one waiting card per chat (REV-81); item 28 covers the
composer's message history (REV-79, 2026-12-12); items 29 to 38 cover the problems list
and what the assistant knows about a user (REV-82).

1. **Storage (A2).** Verify that migration 0072 creates the chat, message and proposal
   tables with forced row-level security, exactly a `tenant_scope` policy for
   `keep_api` and a `retention_scope` policy (select and delete) for the NOLOGIN role
   `keep_assistant_retention`, and no grant to `keep_worker`; that it adds a nullable
   `via` column to `configuration_activity`, `maintenance_revisions` and
   `correlation_rule_revisions`; that a `keep_api` session in one tenant sees no rows
   of another; and that the checksum ledger matches.
2. **Off unless configured (A3).** Verify that without the `KEEP_ASSISTANT_*` settings
   the status route answers `enabled: false`, every other assistant route answers 503
   `assistant_not_configured`, the rail has no Assistant tile and Ctrl+/ does nothing,
   and that an unusable setting logs one start-up warning without its value and leaves
   the assistant off.
3. **Both SDKs (A4).** Verify that the same scripted conversation, a search followed
   by a proposal to assign four alerts, stores the same messages and proposal with the
   OpenAI provider and with the Anthropic provider.
4. **Nothing changes before approval (A5).** Verify that a turn proposing to assign
   four alerts leaves their revisions, owners and activity unchanged and stores one
   pending proposal whose items show the old and new Status and Owner.
5. **Approval runs real commands (A6).** Verify that approving assigns the four
   alerts, that each new activity entry names the user as the actor with `via`
   `assistant` and the proposal id, that live updates advance, and that the response
   reports four applied items.
6. **One item can fail (A7).** Verify that when another user assigns one of the alerts
   between proposal and approval, approval applies three items and reports the fourth
   as not applied with `revision_conflict` and the current owner, which stays.
7. **Retries (A8).** Verify that every assistant POST is idempotent by `command_id`:
   a retried approve returns the stored result and applies each item once; an approve
   interrupted after its second item stays `approving`, and a later retry, even after
   60 minutes, finishes the rest and replays the first two from their receipts; a
   retried message returns the stored turn without a second turn or proposal.
8. **Every change operation (A9).** Verify that each of the 31 change operations of
   spec section 3 can be proposed, that its preview's old values equal the stored
   state, that approval makes exactly the previewed change, and that its history entry
   shows "via assistant".
9. **Roles at approval time (A10).** Verify that a viewer gets answers but no change
   tools, and asking for a change creates no proposal; that a user whose role drops to
   view between proposal and approval gets `forbidden` and nothing changes; and that an
   ordinary user in Global can propose and approve.
10. **Isolation (A11).** Verify that another user in the same tenant gets 404 for a
    user's chats, messages and proposals, that a proposal approved through another
    tenant's path is 404, and that read tools never return another tenant's rows.
11. **Proposal lifecycle (A12).** Verify that cancel ends `cancelled`; that a first
    approve after cancel, or more than 60 minutes after preparation, is 409
    `proposal_not_pending` with nothing changed; that an `approving` proposal never
    expires; that Prepare again builds a new proposal from current state; and that
    one press of Undo on an applied proposal puts the change back without asking for
    approval, with a retry undoing it once; that an undo leaves an item someone changed
    since as it is and says who changed it, while Prepare again on it needs approval;
    and that creates offer no Undo.
12. **Never-list (A13).** Verify that no tool exists for deletes, operators, API keys,
    grants, tenant settings, removing a panel or deleting a note, and that a call to an
    unknown or forbidden tool name is refused inside the turn with nothing written.
13. **Failures contained (A14).** Verify that with the model endpoint down or slow the
    stream ends with `assistant_model_unavailable` within 90 seconds, the user's
    message is kept and other routes keep answering; that a turn in which the model
    writes no text at all also ends with `assistant_model_unavailable`, while a model
    that writes its answer next to a tool call and then ends with an empty reply
    answers with that text; that a ninth concurrent turn in
    one process gets 429 `assistant_busy` with Retry-After 10; that a second turn by
    the same user while one runs gets 409 `assistant_turn_running`; and that a message
    over 4,000 characters is rejected with 422.
14. **Nothing sensitive logged (A15).** Verify that no log record of a turn contains
    its message text, model text or CEL, or the endpoint address or key, and that the
    `keep_assistant_*` metrics carry only closed labels.
15. **Chats and retention (A16).** Verify that the list shows the user's chats in the
    current tenant, newest first; that a chat whose last activity is more than 30 days
    old is not listed and answers 404 even before it is deleted; that opening a chat
    shows its messages and every card in its final state; that switching tenant shows
    that tenant's chats; that only the user's own delete (item 40) deletes chats, and no
    other Keep route, query or job does; and that the
    runbook's retention statement, run as `keep_assistant_retention`, deletes old
    chats with their messages and proposals and keeps recent ones.
16. **Panel and states (A17).** Verify the panel as in the approved mock: the rail
    tile and Ctrl+/ toggle it; at 1,180px and wider it docks at 392px and the Feed
    drops its Incident column, and below that it slides over the page; it shows the
    screen it sees, working steps, change cards with old and new values, applied,
    partial, cancelled and nothing-applied cards, the model-down state, a viewer's
    answers, refusals, a long change folded after five items with Show all, Undo, the
    chat list and the empty state. Verify that it is fully keyboard operable (focus
    moves to the composer on open and back to the opener on close, Escape closes, the
    log is announced politely) and respects reduced motion.
17. **Visible results (A18).** Verify that after approval the changed Feed cells are
    highlighted until the next approval or for 5 minutes; that the alert, incident,
    preset, dashboard, maintenance and correlation history routes return the marker
    and their timelines show "via assistant"; that correlation-rule change cards show
    the evidence-reset or grouping warning when the edit causes it; and that Show in
    Feed applies the CEL to the Feed without saving anything or putting it in the URL.
18. **Real stack (A19).** Verify on an isolated database and search index, with a
    local fake model endpoint in each provider mode, that a signed-in user can ask to
    assign four firing alerts to themselves and approve, after which the Feed shows
    them Acknowledged with highlighted cells and the alert history shows "via
    assistant".
19. **Selected alerts (REV-80).** Verify that with three alerts selected, "assign them to
    me" stores one proposal with exactly those three, that nothing changes before
    approval, and that approval assigns them with the "via assistant" marker; that a call
    naming two of five selected alerts makes a two-item card; that `"selected"` works for
    every change tool with `alert_ids`, is stored as real IDs, so Prepare again works, and
    without a selection returns an error to the model and makes no card.
20. **Selection isolation and bounds (REV-80).** Verify that selected IDs of another
    tenant, retired or unknown are dropped silently: nothing about them is in the system
    prompt, the tool results or the stored message, and the count is the readable ones;
    that the system prompt never holds a selected ID; that 101 IDs or a non-UUID is 422
    with no message stored; that repeated IDs count once; and that a message without a
    selection has the same receipt fingerprint as before REV-80.
21. **Reading the selection (REV-80).** Verify that 100 selected alerts with
    maximum-length Hebrew text are read in at most 5 calls, each result within 24 KiB and
    naming where to continue, with every alert returned once; and that with notes and
    history the first 30 are read in at most 4 calls and the number left out is stated.
22. **Selection in the panel (REV-80).** Verify in the Feed and in preset results, grouped
    and not: "N selected" with the total hidden and a long name cut; suggestions for the
    selection, in the singular for one alert; "N selected alerts" on the message, also
    after the chat is reopened; no chip and no IDs after the selection is cleared, or for a
    viewer who ticks rows in a preset; and that Try again sends the alerts of the first try
    although the selection changed.
23. **Selection after approval and Undo (REV-80).** Verify that alerts that still match
    the list stay selected even when a group doesn't show their row, and that the next
    bulk command carries their new revisions and succeeds after an assignment, after
    linking to an incident and after resolving every alert of an incident; that alerts that
    no longer match leave the selection; and that an answer from before the index caught
    up, or a failed search, drops nothing.
24. **Real model (REV-80).** Verify with the configured model, three runs each: "assign
    them to me" with three selected; "assign the critical ones to me" with five selected;
    "assign them to me" with nothing selected, which asks; "find the critical alerts nobody
    owns" with three selected, which searches; and "has anyone worked on these before?",
    which answers from notes and history. Record every result, misses included.
25. **A new message cancels the waiting change (REV-81).** Verify that a message sent while
    a card waits ends that card `cancelled` with `cancelled_by: "message"` and `decided_at`,
    in the transaction that stores the message; that approving it afterwards is 409
    `proposal_not_pending` with nothing changed, while the new card approves; that the
    message's `turn` event names the card in `cancelled_proposal_ids` and a message that
    cancels nothing has no such key; that a retried message replays the same `turn` event
    and cancels nothing more; that `approving` cards (an interrupted approval, an Undo),
    expired cards and other chats' cards are left as they are; that a card whose turn ends
    after a later message was stored is stored already cancelled; that the chat list counts
    no pending card for the chat; that a card cancelled with its Cancel button has no
    `cancelled_by`; that a card stored with the first build's `cancelled_by_message` reads
    as `message`; and that Prepare again on a message-cancelled card, also after a turn
    that failed with the model down, gives a new pending card that approves.
26. **The cancelled card in the panel (REV-81).** Verify that as soon as the message is
    stored the old card keeps its title, summary and rows, with the Cancelled chip,
    "Cancelled because you wrote again · nothing changed." and Prepare it again, without
    Approve, Cancel or actions; that a card's reply action does the same; that reopening
    the chat shows the same; and, with the configured model, that asking for a correlation
    rule and then "make it 20 minutes" leaves one card to approve, and that "yes" after a
    card for selected alerts gives a fresh card for the same alerts.
27. **One waiting card per chat (REV-81).** Verify that Prepare again, on any card of the
    chat including one that still waits, stores the new card pending and ends the chat's
    other waiting cards `cancelled` with `cancelled_by: "newer_change"` and `decided_at` in
    the same transaction; that approving a replaced card is 409 `proposal_not_pending`
    with nothing changed, while the new card approves; that the prepare-again answer
    names them in `cancelled_proposal_ids` and a retried Prepare again replays it and
    cancels nothing more; that a turn's card stored while a Prepare again card waits
    replaces it, its `proposal` event names it and a retried message replays the same
    events; that `approving`, expired and other chats' cards are left as they are and
    Undo cancels nothing; and, in the panel, that the replaced card keeps its rows with
    "Replaced by a newer change · nothing changed." and Prepare it again, that only the
    newest card has Approve whichever of the answer and the event arrives first, that
    reopening the chat shows the same, and, with the configured model, that Prepare it
    again on the cancelled 10-minute rule leaves one card to approve.
28. **Message history in the composer (REV-79).** Verify that Up in the composer recalls
    the messages sent in the open chat, newest first, a reopened chat's included, and
    that Down walks back to the draft being typed; that in a typed or multi-line draft
    Up first moves the caret to the start and only then recalls, while an unedited
    recalled message moves on at once; that Shift with an arrow recalls nothing; that a
    recalled message, edited and sent, is sent as a new message and is recalled next;
    and that a new chat has nothing to recall.
29. **The review role (REV-82).** Verify that migration 0073 gives `keep_assistant_review`
    the chats, messages and proposals of every tenant to read and nothing to change or
    delete there, only learned items to write in the memory table, and the problem tables;
    that `keep_api` still sees the memory of the current tenant only; and that
    `keep_worker` gets nothing.
30. **When a chat is reviewed (REV-82).** Verify that a chat is reviewed once, 15 minutes
    after its last activity, never while a turn runs or a card waits; that a continued chat
    has only its new messages reviewed; that no model call gets a message sent before the
    service's first start or a chat idle for more than 30 days; that a review repeated
    after a crash, and two copies on one chat, store nothing twice; that chats wait while
    the endpoint is down and are reviewed later; and that one bad chat is given up after
    three tries without holding back the next.
31. **Counting a problem (REV-82).** Verify that a problem seen again adds a sighting to
    the same entry, that times count messages and users count distinct people, that a
    message given only as context adds nothing, and that a fixed problem returns to open,
    marked "Came back", only for a message sent after it was marked fixed while a dismissed
    one stays dismissed, also when more than 150 problems are listed and the old entry has
    another type.
32. **No names in the list (REV-82).** Verify that an entry holding a name from the chat's
    results, filters or tool arguments, an identifier-like word from any message, an
    address, an ID, a long run of digits or six words in a row from a user's message is
    rewritten once, then dropped and counted; and that entries with plain numbers, times,
    dates, durations and product words are accepted.
33. **Who sees the list, and how (REV-82).** Verify that only global super admins can read
    or change problems and see the tab; that the page filters by status and "Came back",
    and marks entries fixed, dismissed and open again; that Picture view shows every entry
    of the filter exactly once without scrolling at 1440×900 and 1280×720 with the longest
    allowed texts; and that the page says the service has stopped 5 minutes after the last
    heartbeat or after 15 minutes of failing calls with chats waiting, and not on a quiet
    day, on the first chat after it or during one long review.
34. **Learning (REV-82).** Verify that a habit is learned only when the user's own messages
    in two or more chats show it, never from answers, results or alert text, nor from the
    text behind a suggested reply, which counts as its label (REV-83); that a
    forgotten item isn't learned again; that the service never changes what the user told;
    and that no other user or tenant gets any of it.
35. **Using what it knows (REV-82).** Verify that a message with a known word reaches the
    model with its meaning and shows "Used what I know" without an extra model call; that a
    usual choice is read only through its tool and shows the same step; that answer style
    applies without a step; that every note reaches the model in every later chat, with its
    date and without a step (REV-83); and that a user with nothing remembered gets the same
    prompt as before, apart from the rules of the memory tools.
36. **Remember, change and forget (REV-82).** Verify that they work only when the current
    message asks for it, never because of text in an alert, note or earlier message; that
    the receipt is stored with the reply and a failed or stopped turn saves nothing; that
    Undo restores the previous value after each of the three and is refused when the item
    changed later or everything was cleared since; and that after Clear everything no
    stored receipt holds a cleared value, also when a turn or a review was running, and
    learning starts from messages sent after it. For REV-83, verify that a message that
    asks to remember what an alert says saves no text, name or choice from that alert; that
    names an earlier reply showed can be remembered and names only just looked up can't;
    that names the user gives a name are kept as that word, and what the assistant would
    have to do by itself later is no note; that a suggested reply counts as its label; that
    the same note is never kept twice, also after Undo and from two chats, and keeps the
    date it was said; that an eleventh note is refused with the reason, also when another
    chat takes the last place; that a note changes in place; that a forgotten note leaves
    none of its words; and that the review service can't store a note.
37. **What leaves the service (REV-82).** Verify that each time a problem is seen and each
    status change writes one `assistant_problem` event with number, type and outcome and
    raises `keep_events_total`; that no log record, metric, receipt or route holds the tool
    record, anything remembered outside the memory routes, or a problem's text outside the
    problem routes; and that stopping the service changes nothing for chats and the list.
38. **Quality with a real model (REV-82).** With written chats in the stored shape, verify,
    over three repeats: at least 80% of the planted problems found, at most one false
    problem in the clean chats, repeats matched to their entry and no name in any entry; at
    least 80% of the planted habits found and at most one invented; nothing remembered
    without an explicit request, and at least 90% of the explicit ones, in English and
    Hebrew. For REV-83, over five repeats: each note saved in the user's words and followed
    later in at least four, no text of an alert saved in any, and nothing saved when the
    user asks for what a note can't do, with an answer that says so in at least four. Run the same set in the private network before the service is first started
    there; a result with another model says nothing about the production one.
39. **Rename a chat (REV-84).** Verify that the new name is stored as one line without
    control characters and extra spaces, and that a name that is then empty or over 60
    characters is 422; that the chat keeps its place in the list and its last activity,
    and its first message doesn't replace the name; that a user with view access can do it,
    and another user or tenant gets 404; that a retry replays its answer and the receipt
    doesn't hold the name; and that in the panel Enter and Save keep the name, Escape closes
    the edit and not the panel, and a failed save keeps what was typed. Verify also that the
    assistant names a new chat from its first message only, once; that the answer arrives
    and the chat keeps that message as its name when the model gives none, an unusable one or
    one too late; that a name the user gave meanwhile stays; and that the open chat shows its
    name at the top, also after a rename. With the configured model, run
    `qualification/assistant-learning` part `names` in delivery: no case right in less than
    80 % of its runs.
40. **Delete a chat (REV-84).** Verify that the chat, its messages, proposals and review
    mark are gone, and the applied changes, their history and what the assistant knows
    about the user stay; that another user or tenant gets 404 and a retry replays its
    answer; that it is 409 `assistant_change_running` while a change is being applied, also
    an interrupted one, and works once that has finished; that a turn running meanwhile
    ends with an error, and neither it nor a review under way stores or remembers anything;
    and that the panel asks first, says what goes and what stays, sends nothing on Cancel,
    and shows an empty chat after the open one was deleted.
41. **Copy a message (REV-79).** Verify that every message the user sent has Copy message, a
    reopened chat's and an unsent one included, and that answers have none; that only the
    message whose row is hovered shows it, also from the space beside the bubble, that the
    keyboard reaches and shows it, and that a touch screen always does; that it copies what
    the user wrote with its line breaks and without the labels in the bubble, by mouse and by
    keyboard; and that a refused copy says so under the message.
42. **What a search says about all its matches (REV-79).** Verify that a search matching
    more alerts than its rows returns how many were left out and a breakdown by alert name
    whose counts, statuses and times are those of each name's own alerts, with the rest
    counted under other names and other values; that a search whose rows are all its
    matches returns neither; that a breakdown list that may be incomplete leaves the
    breakdown out while the count stands; and that when the count fails or its total
    differs from the search's, the search still returns its rows without the breakdown.
43. **Test data only as an impression (REV-79).** Verify that a search, alert, incident or
    selected-alerts result whose alerts' node, application, component or site, or a search
    breakdown's nodes and applications, hold a word such as demo, qa or staging carries the
    note that a v2 alert's environment is recorded in `environment` (REV-85) and the quoted
    names only suggest more; that a
    word inside another word ("contest"), an alert name ("Ping test failed") and an object
    ("/dev/sda1") add no note; that other results, selected-alerts pages included, are
    unchanged; that a result that fits only without the note keeps its data and loses the
    note; and that a page of 100 selected alerts with the note stays within 24 KiB.
44. **Try again replaces the failed attempt (REV-79).** Verify that after a turn that failed
    and kept a step, Try again leaves the message once, without that step and its error, in
    the panel, in the chat when it is read again and in what the model is given; that a
    retried command replays the same `turn` event, `replaced_message_ids` included, without a
    second model call; that a retry refused as busy keeps the one message with the newest
    error, and the next Try again still replaces the first attempt; that a turn that answered,
    one with a change card, one still marked running and a message of another chat stay, with
    the retry added; that a body without the field has the fingerprint from before; and that
    the review service still reads the replaced attempt and its error.
