# Keep assistant

**User decisions — 2026-12-07 (REV-79).** Users ask Keep, in plain words, to find,
explain and change things in their current tenant. The assistant acts with the user's
own role, and nothing changes until the user approves a preview of every change.
Pressing Undo on an applied change is itself the approval (user decision, 2026-12-10;
section 7). The user approved the
[Keep assistant mock](https://claude.ai/artifact/PTpDDrjbQuLwjPvKhmEqkh)
(version 1796654534-fa34), and the built UI follows it. Assistant-selected details are
labelled in the [design register](../decisions/design-register.md#rev-79--keep-assistant-2026-12-07).
Other specifications keep their contracts; where this one differs, the affected section
carries a REV-79 banner.

**Later user decision — 2026-12-10 (REV-80).** The assistant sees the alerts the user
selected in a list, so "assign them to me" works on the selection. The user approved the
[selected alerts mock](https://claude.ai/artifact/C5EpE9m3gESSo8czUqXVmC) (version
1796905000-1c9a), and the built UI follows it. Sections 2 to 6 carry the rules;
assistant-selected details are in the
[design register](../decisions/design-register.md#rev-80--the-assistant-sees-the-selected-alerts-2026-12-10).

**Later user decision — 2026-12-11 (REV-81).** A change waiting for approval is cancelled
when the user sends a new message in its chat, so only the latest card can be approved.
Later the same decision (2026-12-12): a chat has at most one card waiting, so a new card,
from Prepare again for example, replaces the one that waited. Sections 5 and 6 carry the
rules; assistant-selected details are in the
[design register](../decisions/design-register.md#rev-81--a-new-message-cancels-the-waiting-change-2026-12-11).

## 1. Scope and roles (A4, A5; REV-79)

The assistant is a side panel in every tenant workspace, Global included. It answers
questions and prepares changes; it never changes anything by itself.

- **Who can use it:** every user who can open the tenant (view, edit or admin; every
  eligible user in Global). Questions need only view access.
- **Who can change things through it:** users whose role allows the change in
  [tenant access](spec-tenant-access.md) section 8. The role is checked when the
  proposal is prepared (viewers are offered no change tools) and again, for every item,
  when the user approves it. A role lost in between makes the item fail with
  `forbidden`.
- **It acts as the user.** The model never holds the user's session, CSRF token or
  command identities. keep-api runs every tool inside the user's own request with the
  user's authorization. Approved changes are the user's commands; history names the
  user as the actor and marks the entry "via assistant" (section 8).
- **It is off unless configured** (section 11). When off, the panel and its shortcut
  are absent and every assistant route except status answers 503
  `assistant_not_configured`.

**Never** (no tool exists for these, for any role): deleting anything (alerts,
incidents, notes, presets, dashboards, panels, windows, rules, images, chats);
operators and API keys; grants, teams and permissions; tenant creation, rename or
settings; integrations; removing dashboard panels; HTML, image, ServiceNow and Grafana
panels. Asked for any of them, the assistant says it can't and names where a person
can do it.

## 2. Panel and screen context (U1; REV-79)

- **Open and close:** the Assistant tile at the foot of the rail, above Admin, or
  Ctrl+/ (Cmd+/ on macOS). Ctrl+/ toggles the panel from anywhere in the workspace,
  including the composer. It is ignored while a dialog or menu is open. Opening moves
  focus to the composer; closing returns focus to the element that opened it. Escape
  inside the panel closes it.
- **Placement:** at viewport widths of 1,180px and above the panel docks on the right
  (392px) and the page narrows; the Feed then hides its Incident column. Below 1,180px
  it slides over the page as a floating layer with a shadow, and the page keeps its
  width.
- **Lifetime:** the panel stays open while the user moves between screens in the same
  tab and follows the current screen. Switching tenant closes the open chat and shows
  that tenant's chats. Losing access to a tenant hides its chats (tenant access 9).
  Nothing is kept in local storage; an unsent message is tab memory only.
- **Message history (2026-12-12):** in the composer, Up recalls the messages the user
  sent in the open chat, newest first, and Down walks back to the draft being typed. A
  key recalls when the caret is at the start (Up) or the end (Down), the box being
  empty included, or when the box shows a recalled message unedited; otherwise it moves
  the caret. Arrows with Shift, Alt, Ctrl or Cmd keep their usual meaning. A recalled
  message is a draft: Enter sends it, edited or not, as a new message. A new chat has
  no history.
- **Screen context:** each message carries what the user is looking at (section 5,
  `context`). keep-api reads the named objects with the user's access before it tells
  the model about them; objects the user can't read are dropped silently. The panel
  header shows "Sees your screen: <label>".
- **Selected alerts (REV-80):** in the Feed and in a preset's results, grouped or not,
  each message also carries the ticked alerts (at most 100). The header then shows
  "N selected" and leaves out the list's total; a long label is cut, the count never is.
  A new chat offers suggestions for the selection, and the sent message shows
  "N selected alerts", also after the chat is reopened. Users with view access send no
  selection, although preset results show them checkboxes.
- **What "them" means (REV-80):** "them", "these" or a request that names no alerts means
  the selected alerts; "the critical ones" means part of them. A request that describes
  other alerts ("all firing critical alerts") uses the description. With nothing selected
  and no alerts named in the chat, the assistant asks which alerts.

## 3. What it can do

Read operations need no approval. Change operations always produce a proposal
(section 6). Each change operation runs as the existing Keep command named in the
right-hand column, with that command's validation, revision check, idempotency,
history and live publishing.

**Questions (view access):**

| # | Operation | What it reads |
|---|---|---|
| Q1 | Find alerts | Feed search with CEL (≤ 20 rows to the model), counts |
| Q2 | Explain an alert | Alert detail, history, notes, occurrences, matching maintenance windows |
| Q3 | Summarise an incident | Incident detail, activity, notes, linked alerts |
| Q4 | Counts and reports | Alert counts, the incident period report |
| Q5 | Write a filter | CEL validation for the tenant's CEL profile (Global uses its v1 fields) |
| Q6 | Explain a rule or window | Correlation rule detail, history and diagnostics; maintenance windows and their test |
| Q7 | Read the selected alerts (REV-80) | A short row for each selected alert, in pages of at most 24 KiB; on request the latest 3 notes and 3 history entries of the first 30, with the number left out |

**Alert changes (edit):**

| Kind | Operation | Runs as |
|---|---|---|
| `alert.assign` | Assign to a person (an eligible assignee from the tenant's assignee list) | `POST /alerts/{id}/commands` `set_assignee` |
| `alert.unassign` | Remove the owner | same, value null |
| `alert.resolve` | Resolve | `set_status` resolved |
| `alert.reopen` | Reopen | `set_status` firing |
| `alert.dismiss` | Dismiss for a while (firing alerts, ≤ 30 days, reason) | `set_dismissal` |
| `alert.end_dismissal` | End a dismissal early | `set_dismissal` null |
| `alert.note_add` | Add a note | `POST /alerts/{id}/notes` |
| `alert.note_edit` | Edit a note the user wrote | `PATCH /alerts/{id}/notes/{note_id}` |

**Incident changes (edit):**

| Kind | Operation | Runs as |
|---|---|---|
| `incident.create` | Create (title, description, severity chosen explicitly, ≤ 100 alerts) | `POST /incidents` |
| `incident.edit` | Edit title and description | `PATCH /incidents/{id}` |
| `incident.assign` | Assign or unassign | `POST /incidents/{id}/assignment` |
| `incident.investigate` | Start investigating | `POST /incidents/{id}/status` |
| `incident.resolve` | Resolve | same |
| `incident.reopen` | Reopen | same |
| `incident.link_alerts` | Link alerts (alerts already in another incident are left out and named, with Move suggested) | `POST /incidents/{id}/alerts/link` |
| `incident.unlink_alerts` | Unlink alerts | `POST /incidents/{id}/alerts/unlink` |
| `incident.move_alerts` | Move alerts between incidents | `POST /incidents/move-alerts` |
| `incident.note_add` | Add a note | `POST /incidents/{id}/notes` |
| `incident.note_edit` | Edit a note the user wrote | `PATCH /incidents/{id}/notes/{note_id}` |
| `incident.ticket` | Link a ServiceNow ticket the user pasted (the assistant can't look tickets up) | `POST /incidents/{id}/ticket` |

**Configuration changes (edit):**

| Kind | Operation | Runs as |
|---|---|---|
| `maintenance.create` | Create a window (shows a test against current alerts) | `POST /maintenance` |
| `maintenance.edit` | Change name, reason, CEL, timezone or schedule | `PATCH /maintenance/{id}` |
| `maintenance.enable`, `maintenance.disable` | Turn on or off | `POST /maintenance/{id}/enable` / `disable` |
| `preset.create` | Create a preset | `POST /presets` |
| `preset.edit` | Change a preset (CEL, columns, sort, group by, noisy) | `PUT /presets/{id}` |
| `dashboard.create` | Create a dashboard with Count, Incident count or Alert table panels | `POST /dashboards` |
| `dashboard.add_panel` | Add a Count, Incident count or Alert table panel | `PUT /dashboards/{id}` |
| `dashboard.edit_panel` | Change a panel's title, preset, thresholds or size | `PUT /dashboards/{id}` |
| `rule.create` | Create a correlation rule (created turned off, with a test) | `POST /correlation-rules` |
| `rule.edit` | Change a rule (shows the evidence-reset or grouping warning, SC 9) | `PUT /correlation-rules/{id}` |
| `rule.enable`, `rule.disable` | Turn on or off | `POST /correlation-rules/{id}/enable` / `disable` |

A change to many objects is one proposal with one item per object, at most 100 items.
Alert items run one command each, not as an atomic bulk command (alert operations 27
carries the REV-79 banner): one item can fail while the others apply.

## 4. Turn protocol (REV-79)

A *turn* is one user message and the assistant's reply. It runs inside the user's
request; there is no background continuation (worker scope 3). If the client goes
away, the turn is cancelled and whatever finished is kept.

- Budget: 90 seconds per turn, at most 12 tool calls, each model call at most
  60 seconds. No database transaction is held across a model call; every database unit
  runs under its own 10-second budget.
- One running turn per user (409 `assistant_turn_running`); at most 8 concurrent turns
  per Product API process, waiting at most 3 seconds for a slot (429 `assistant_busy`,
  Retry-After 10).
- A message is 1–4,000 characters. Try again after a failed turn sends the same text
  as a new message with a new `command_id`; the failed turn stays in the chat. It sends
  the screen context the message was first sent with, selected alerts included, although
  the screen changed since (REV-80). The model sees the chat's last 20 messages, the
  screen context and the tool results of this turn.
- The selection is read once, when the message is stored (REV-80). A later change of the
  selection doesn't affect a running turn or its card. The model is told how many alerts
  are selected, never their IDs. For all of them it passes `alert_ids: ["selected"]` to a
  change tool, and keep-api puts the stored IDs in their place before it validates the
  call, so proposals hold real IDs. Without a selection that value is refused inside the
  turn.
- Alert, incident and other tenant text reaches the model only inside tool results,
  marked as data. The assistant never fetches URLs.
- Output is plain text. Keep never evaluates Markdown or HTML from the model (SC 21).
  Paragraphs are separated by blank lines; lines starting with "- " are list items.
  An object reference the model writes as `[[type:id|label]]` becomes a link only when
  a tool returned that object in this chat; otherwise only its label is shown.
- The reply is the last text the model writes in the turn. A model may write its
  answer next to a tool call and then end the turn with an empty reply; the answer is
  that text. A turn in which the model writes no text at all is a malformed answer
  (section 10).

## 5. HTTP contract (U5; REV-79)

All routes are under `/api/tenants/{tenant_id}/assistant`, same-origin JSON with the
`{data}` envelope and the shared error envelope (SC 5, 6). Every POST is a mutation:
session, same-origin `Origin` and `X-CSRF-Token` are required (identity 5), and the
body carries `command_id` (UUID). Receipts are scoped
`"{tenant}:{actor}:assistant-<operation>"`; an identical retry returns the stored
outcome, and a changed body with the same `command_id` is 409 `idempotency_conflict`
(SC 7). Responses are `private, no-store`.

| Method and path | Body | Answer |
|---|---|---|
| `GET /status` | — | `{enabled, provider, can_change}`. Always 200. `provider` is `openai`, `anthropic` or null; `can_change` is true for edit and admin. |
| `GET /chats` | — | The caller's chats in this tenant updated in the last 30 days, newest first, at most 50: `[{id, title, created_at, updated_at, applied_items, pending_proposals}]`. `applied_items` counts items applied through the chat; `pending_proposals` counts proposals still pending. |
| `POST /chats` | `{command_id}` | 201 `{id, title, created_at, updated_at}`; title is "New chat" until the first message names it. |
| `GET /chats/{chat_id}` | — | `{id, title, created_at, updated_at, messages: Message[], proposals: Proposal[]}`. 404 for another user's chat or one older than 30 days. |
| `POST /chats/{chat_id}/messages` | `{command_id, text, context}` | `text/event-stream` (below). Errors before the stream starts are JSON. |
| `POST /proposals/{id}/approve` | `{command_id, edits?: [{index, text?, severity?}], selected_alert_ids?}` | `Proposal` with item results. Route budget 60 s. `meta.alert_revisions` (REV-80) maps the alerts in `selected_alert_ids` and the alerts the card's items target to their current revisions, as far as the user can read them; it is left out when there are none. |
| `POST /proposals/{id}/cancel` | `{command_id}` | `Proposal` (`cancelled`). |
| `POST /proposals/{id}/prepare-again` | `{command_id}` | `{message, proposal, cancelled_proposal_ids?}`: a new assistant message holding a new pending proposal built from the same operations against current state. `cancelled_proposal_ids` (REV-81) names the waiting proposals it replaced (section 6), left out when there are none. |
| `POST /proposals/{id}/undo` | `{command_id}` | `{message, proposal}`: the inverse proposal (section 7), already `approving`. The panel runs it at once with `approve`. |

`context` is `{section, alert_id?, incident_id?, preset_id?, dashboard_id?, rule_id?,
window_id?, feed?: {cel, q, include_suppressed}, selected_alert_ids?}`. `section` is one
of `alerts`, `incidents`, `presets`, `dashboards`, `rules`, `maintenance`, `reports`,
`admin`, `other`.

`selected_alert_ids` (REV-80) holds at most 100 canonical UUIDs; more, or anything else,
is 422 and stores nothing. Repeated IDs count once. keep-api keeps the alerts of this
tenant that are not retired and drops the rest silently. An empty or missing list leaves
the command's fingerprint as it was before REV-80, so a retry that crosses the deployment
still replays. On approve the list is not part of the command: the revisions are read
from PostgreSQL after the items ran, and again for every replayed answer, and they are
stored neither in the receipt nor in the proposal.

**Stream events.** Each event is `event: <name>` with a JSON `data:` line; a comment
line `: ping` is sent every 15 seconds.

| Event | Data |
|---|---|
| `turn` | `{user_message: Message, cancelled_proposal_ids?: [id]}`, first, after the message is stored. `cancelled_proposal_ids` (REV-81) names the waiting proposals this message cancelled (section 6) and is left out when there are none; IDs only, so the event stays small whatever the cards' size. When even the IDs would take the event over 60 KiB, it carries `cancelled_proposals_truncated: true` instead and the client reads the chat after the turn. |
| `step` | `{id, state: "running" \| "done" \| "failed", label, detail?, detail_kind?: "cel" \| "text"}` |
| `message` | `{message: Message}`, the stored assistant message |
| `proposal` | `{proposal: Proposal, cancelled_proposal_ids?: [id]}`; when the event would exceed 60 KiB it is `{proposal_id, truncated: true, cancelled_proposal_ids?}` and the client reads the chat (`GET /chats/{chat_id}`). `cancelled_proposal_ids` (REV-81) names the waiting proposals this card replaced (section 6), left out when there are none; a replayed turn carries them too. |
| `error` | `{code, message}`; codes `assistant_model_unavailable`, `assistant_timeout`, `assistant_tool_limit`, `assistant_failed` |
| `done` | `{}`, last |

A retried message with the same `command_id` replays the stored turn as the same
events, without calling the model again; while the original still runs it is 409
`assistant_turn_running`.

**Message:** `{id, role: "user" | "assistant", created_at, text?, context_label?,
selected_alerts?, steps?: Step[], blocks?: Block[]}`. User messages carry `text`,
`context_label` and, when alerts were selected, their number in `selected_alerts`
(REV-80); assistant messages carry `steps` and `blocks`.

**Blocks** (assistant only; every value is built by keep-api from tool results, never
taken from model text, except paragraph text):

| Kind | Fields |
|---|---|
| `paragraph` | `segments: [{text, ref?: {type, id}}]` |
| `list` | `items: [segments]` |
| `results` | `type: "alert" \| "incident"`, `items: [{id, title, severity?, status?, at?}]` |
| `figures` | `items: [{label, value, delta?, tone?: "up" \| "down" \| "same"}]`, `period` |
| `cel` | `cel`, `context` (`feed`, `rule` or `correlation`: the CEL profile it was validated against), `valid`, `matches?` |
| `timeline` | `items: [{at, text}]` |
| `actions` | `items: [{kind: "show_in_feed", label, cel, include_suppressed?} \| {kind: "open", label, ref} \| {kind: "reply", label, text}]` |

`ref.type` is `alert`, `incident`, `preset`, `dashboard`, `rule` or `maintenance`.
"Show in Feed" applies the CEL to the Feed as a temporary view; it saves nothing and
does not put the CEL in the URL (SC 3).

**Proposal:** `{id, chat_id, message_id, state, title, icon, created_at, expires_at,
decided_at?, summary?: {label, fields: FieldRow[], note?}, items: Item[], footnote?,
actions?: Action[], undo_of?, can_undo, cancelled_by?}`. `cancelled_by` (REV-81) is
`message` on a proposal a later user message cancelled and `newer_change` on one a newer
waiting proposal replaced; it is left out otherwise, a card cancelled with its Cancel
button included.
`actions` uses the `actions` block's item
kinds; a `reply` sends its text as the user's next message (for example "Also resolve
the alert", "Change the time"), and `open` opens an object (for example "Open in
editor"). `state` is `pending`, `approving`, `applied`, `partial`,
`not_applied`, `cancelled` or `expired`. `icon` is `assign`, `resolve`, `reopen`,
`dismiss`, `note`, `incident`, `link`, `ticket`, `maintenance`, `preset`, `dashboard`,
`rule`, `power` or `undo`.

**Item:** `{index, kind, target: {type, id?, title, severity?}, fields: FieldRow[],
unchanged_fields?: string[], editable?: "text" | "severity", result?: {outcome:
"applied" | "not_applied", code?, reason?, now?: FieldRow[]}}`. `unchanged_fields`
names fields the edit leaves as they are, shown as one "Unchanged: …" line.

**FieldRow:** `{label, kind, old?, new?, unchanged?, text?, diff?}`. A row without
`old` is a new value (shown as label and value). A row with `unchanged: true` carries
only `new`, the current value, shown as "<value> · unchanged". Kinds and their values:

| Kind | Value of `old` / `new` |
|---|---|
| `status` | `firing`, `acknowledged` or `resolved` (alert status as displayed) |
| `incident_status` | `open`, `investigating` or `resolved` |
| `severity` | a severity name |
| `person` | `{id, name, is_you}` or null for Unassigned |
| `incident` | `{id, title}` or null for no incident |
| `text` | a short display string (times are already formatted in the object's timezone) |
| `text_diff`, `cel_diff` | none; `diff: [{op: "same" \| "del" \| "ins", text}]` word by word |
| `note` | none; `text` is the new note |
| `chips` | `{added: [], removed: [], kept: []}` in `new` |
| `layout` | `new: {columns: 12, panels: [{x, y, w, h, title, state: "new" \| "changed" \| "same"}]}` |
| `warning` | none; `text` (for example the correlation evidence reset) |
| `test` | none; `text` (for example "Matches 4 alerts now") |

## 6. Proposals and approval (A5, U5; REV-79)

- keep-api builds every proposal from typed arguments and current state; the model
  never writes field rows, command identities or revisions. The card shows exactly
  what will run. Items that would change nothing are left out and counted in the
  footnote.
- When the proposal is stored, every item gets its own `command_id` and the expected
  revision it was previewed from. A proposal expires 60 minutes after it is prepared.
- **Approve** moves the proposal to `approving`, then runs the items in order, each as
  its own command with its stored `command_id` and expected revision, under the user's
  authorization at that moment. Each item's result is stored as it finishes. The
  proposal ends `applied`, `partial` or `not_applied`.
- A failed item reports a code and a readable reason. A revision conflict re-reads the
  target and says who changed it and when, with the current values in `now`
  (for example "Omer Katz took it 20 seconds before you approved").
- A retried approve continues from the stored results: finished items replay from
  their receipts, failed items fail the same way. `approving` never expires. Approving
  a cancelled or expired proposal is 409 `proposal_not_pending`.
- `edits` may change the text of a proposed note (`editable: "text"`) or choose an
  incident's severity (`editable: "severity"`) before approval. Incident severity is
  never defaulted (incident operations 1).
- **Prepare again** builds a new proposal from the same operations against current
  state. The new proposal replaces any proposal still waiting in the chat, the one it was
  built from included (REV-81, below).
- **A new message cancels the waiting change (REV-81).** When the user sends a message
  in a chat, keep-api cancels that chat's `pending`, unexpired proposals in the same
  transaction that stores the message, sets their `decided_at` and marks them
  `cancelled_by: "message"`. This holds for any message, a card's `reply` action and a
  typed "yes" included: approval is the card's button. `approving` proposals (an approval
  or an Undo under way) and expired ones are left as they are, and so are other chats. An
  approve that arrives after the message is 409 `proposal_not_pending`; an approve that
  reached `approving` first finishes. A retried message replays its `turn` event and
  cancels nothing more. A proposal whose turn ends after a later message of the chat was
  stored (two tabs) is stored already cancelled by `message`.
- **One waiting card per chat (REV-81).** Storing a `pending` proposal, from a turn or
  from Prepare again, cancels the chat's other `pending`, unexpired proposals in the same
  transaction, with `decided_at` and `cancelled_by: "newer_change"`: the newest stored
  card wins, so Prepare again pressed while a turn runs is replaced by the turn's card.
  The same exceptions hold (`approving`, expired, other chats). The answer or event that
  carries the new proposal names the replaced ones in `cancelled_proposal_ids`; a retried
  Prepare again replays its answer and cancels nothing more. Undo cancels nothing: its
  proposal starts `approving`.
- **The cancelled card (REV-81).** A card with `cancelled_by` keeps its preview, like a
  card cancelled with its Cancel button: its icon, title, the Cancelled chip, summary and
  rows. It has no Approve, Cancel, Edit note or actions; its footer has a note and Prepare
  it again, so a change lost to a failed turn, or replaced, can be brought back. The note
  is "Cancelled because you wrote again · nothing changed." for `message` and "Replaced by
  a newer change · nothing changed." for `newer_change`. A card cancelled with its Cancel
  button has "Cancelled · nothing changed." below it and no Prepare it again. The panel keeps the IDs it was told are cancelled, so an answer or event arriving
  later never shows such a card as waiting again. The model sees these proposals as
  "cancelled when the user wrote again" or "replaced by a newer change"; when the user
  asks for a change cancelled by their message as it was ("yes, do it"), it prepares it
  again. A proposal stored by the first REV-81 build with `cancelled_by_message: true`
  reads as `message`.
- **The selection after an approval or an Undo (REV-80).** The selected alerts stay
  selected, so the user can go on with "now add a note to them". Alerts that no longer
  match the list's filter leave the selection; an alert whose row is only not loaded
  stays. The list takes the current revisions from the approve answer, so a bulk action
  pressed right after it doesn't meet a conflict with the assistant's own change. That
  includes an alert of the card ticked while the change ran or before the list rereads;
  an alert changed only through its incident must be selected when the user approves. It
  drops alerts only on an answer from a search that has caught up with the change; a
  failed, refused or late search drops nothing. The Feed and preset results read their
  rows again.
- **Rows show the approved values at once (REV-80, 2026-12-12).** Alert items run one
  after another and search trails each by about a second, so the last rows would still
  show their old values when the card says applied. Until search returns an alert at the
  revision the approve answer gave for it, or a newer one, its row in an alert list (the
  Feed, preset results and their groups) shows the status and owner its applied item set,
  with that revision; from then on the row is search's. An approval also counts as the
  user's own command for the live refresh, like the list's own commands, so the list
  rereads quickly once search catches up. Which rows match, their order, counts and
  dashboard panels still follow search.

## 7. Undo (REV-79)

Undo appears on an applied or partial proposal when at least one applied item has an
inverse. **Pressing Undo is the approval** (user decision, 2026-12-10): the change is
put back without asking again. Undo stores the inverse as a new proposal that is already
`approving`, and the panel runs it at once with the approve route, so roles, item
results, retries and "via assistant" work as in section 6. An undo that stops part-way
stays `approving`, and its card offers to finish it. History keeps both changes.

- **A later change is not replaced.** Nobody previews an undo, so an item runs only when
  its target still holds the values the assistant's change left. Otherwise it is not
  applied, with `revision_conflict` and who changed it and when ("Omer Katz took it 20
  seconds before you pressed Undo"). Only the values the undo would replace count: the
  owner for an assignment, the whole definition for a preset or a rule, the edited panel
  for a dashboard. New source events and changes to other values don't stop it.
- **Left-out items** (already back, or no longer possible) are named on the undone card.
- **Prepare again** on an undo builds an ordinary pending proposal with a preview; this
  is how a user replaces a later change on purpose.

Inverses: assign and unassign restore the previous owner; resolve and
reopen swap; dismiss is undone by ending the dismissal; edits restore the previous
values; link and unlink swap; move moves back; enable and disable swap; incident
status returns to the previous status. Creates, notes added, tickets and ended
dismissals have no Undo.

## 8. "Via assistant" in history (L5, I5; REV-79)

The actor of every change is the user. Every history entry an approved item writes
also records `via: "assistant"` and the `proposal_id`, in the same transaction:

| History | Where the marker is stored and returned |
|---|---|
| Alert activity | `alert_activity.evidence.context.via` and `.proposal_id` |
| Incident activity | `incident_activity.evidence.via` and `.proposal_id` |
| Presets and dashboards | `configuration_activity.via`, returned as `activity.via` |
| Maintenance windows | `maintenance_revisions.via` |
| Correlation rules | `correlation_rule_revisions.via` |

The marker is never put on Kafka events or in the search projection. Note revision
history is not marked; the note's change appears marked in the alert or incident
activity. Every history timeline shows "via assistant" beside the actor.

## 9. Chats and retention (R3; REV-79)

- Chats belong to one user in one tenant. Nobody else, including administrators, can
  list or read them through Keep.
- A chat older than 30 days (by its last activity) is hidden: it is not listed, not
  readable and not given to the model, even when it has not been deleted yet (SC 19).
- **Keep never deletes chats.** The operating team applies retention by deleting chats
  whose last activity is more than 30 days old, as a login granted the NOLOGIN role
  `keep_assistant_retention`, with the statement in the OpenShift runbook. Deleting a
  chat deletes its messages and proposals; it never touches the history its approved
  changes wrote.
- SC 19's retention matrix carries the assistant-chat row (REV-79 banner there).

## 10. Limits and failures (N3; REV-79)

| Situation | Behavior |
|---|---|
| Model endpoint refuses, times out or answers malformed, or the model writes no text in the whole turn | The stream ends with `error` `assistant_model_unavailable`; the user message is kept; the panel says the assistant can't reach its model and offers Try again. The rest of Keep is unaffected. |
| Turn over 90 seconds | `error` `assistant_timeout`; finished steps and the user message are kept. |
| More than 12 tool calls | `error` `assistant_tool_limit`. |
| Unknown or forbidden tool name from the model | Refused inside the turn; nothing is written. |
| Process busy | 429 `assistant_busy`, Retry-After 10. |
| A turn already running for the user | 409 `assistant_turn_running`. |
| Not configured | 503 `assistant_not_configured` (status still answers). |
| Database unavailable | The usual route-specific 503 (SC 6). |

## 11. Configuration (N2; REV-79)

The Product API alone reads these settings, supplied through its `CONFIG_SECRET`:

| Setting | Meaning |
|---|---|
| `KEEP_ASSISTANT_PROVIDER` | `openai` (OpenAI Python SDK, chat completions with tools; also any OpenAI-compatible endpoint) or `anthropic` (Anthropic Python SDK, messages with tools) |
| `KEEP_ASSISTANT_URL` | The model endpoint's base address, `https` (plain `http` only to loopback in development). Treated as a secret; never logged or shown. |
| `KEEP_ASSISTANT_MODEL` | The model name sent to the endpoint |
| `KEEP_ASSISTANT_API_KEY` | Optional key, a secret |
| `KEEP_ASSISTANT_CA_FILE` | Optional company CA, mounted through `BINDING_SECRET` |

Without provider, address and model, or with an unusable value, the assistant is off;
start-up logs one warning naming the setting, never its value, and never fails. SDK
retries are off, redirects are not followed, and HTTP client logs stay quiet. The
endpoint is inside the closed network; Keep sends it only what the user could read
through Keep in the current tenant.

## 12. Observability (N3; REV-79)

- **Logs:** events `assistant_turn` (chat and turn ids, outcome, step count, tool
  count, durations) and `assistant_approval` (proposal id, item counts by outcome).
  Never logged: message text, model text, tool arguments and results, CEL, names, the
  endpoint address and key (observability 4).
- **Metrics:** `keep_assistant_turns_total{outcome}`,
  `keep_assistant_model_seconds{provider}`, `keep_assistant_tool_calls_total{tool}`
  (closed tool set) and `keep_assistant_items_total{outcome}`.
- **Service level:** assistant routes have the class `assistant` and are left out of
  the read and command objectives (observability 8).
- **RUM:** the UI section `assistant` (observability 9).

## 13. Acceptance

See [Keep assistant (REV-79)](../verification/verification-plan.md#keep-assistant-rev-79)
in the verification plan.
