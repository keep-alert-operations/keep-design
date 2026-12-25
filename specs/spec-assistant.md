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

**Later user decision — 2026-12-15 (REV-82).** An always-running review service reads
finished chats and feeds two things: a list of what the assistant got wrong, for global
super admins (section 15), and what the assistant knows about each user (section 13),
which it learns without a remember button. The list says what was wrong and what needs
fixing, never the fix. The user approved the
[assistant learning mock](https://claude.ai/artifact/TigHqCzHM1fdDozGGX75nr) (version
1797345048-dfa7), and the built UI follows it. Sections 13 to 15 carry the rules;
assistant-selected details are in the
[design register](../decisions/design-register.md#rev-82--the-assistant-lists-its-problems-and-learns-each-user-2026-12-15).

**Later user decision — 2026-12-15 (REV-83).** The user can ask the assistant to remember
anything, not only the kinds of section 13's list: what fits no kind is kept as a note, in
the user's own words, only when they ask for it. What `remember` saves must come from the
user and not from an alert. Section 13 carries the rules; assistant-selected details are in
the
[design register](../decisions/design-register.md#rev-83--the-assistant-remembers-anything-the-user-asks-for-2026-12-15).

**Later user decision — 2026-12-16 (REV-84).** Users can rename their own chats and delete
them for good. Until then Keep never deleted a chat. The user approved the
[rename and delete mock](https://claude.ai/code/artifact/3c90e2bb-ef8b-4e95-a8ac-486154638dcc) (version
1797440179-0ecf), permanent delete included, and the built UI follows it. Sections 2, 5 and
9 carry the rules; assistant-selected details are in the
[design register](../decisions/design-register.md#rev-84--users-rename-and-delete-their-chats-2026-12-16).
Later the same decision (2026-12-17): the assistant names a new chat, instead of the chat
being called by its first message, and the open chat shows its name at the top.

**Later user decision — 2026-12-25 (REV-79).** Try again after a failed answer replaces the
failed message instead of adding the same message below it. Section 4 carries the rule;
assistant-selected details are at the end of REV-79 in the
[design register](../decisions/design-register.md#rev-79--keep-assistant-2026-12-07).

## 1. Scope and roles (A4, A5; REV-79)

The assistant is a side panel in every tenant workspace, Global included. It answers
questions and prepares changes; it never changes anything in Keep by itself. The one
thing it stores without an approval card is what the user explicitly asks it to remember,
change or forget about them (REV-82, section 13), which only affects its own answers to
that user.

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
- **Copy a message (2026-12-17):** every message the user sent has a "Copy message" button
  beside it, one that was not sent and one still running included. The button shows only
  while the pointer is on the message's row or the keyboard is on the button; on touch
  screens, which can't hover, it always shows. It copies what the user wrote, line breaks
  included, without the labels in the bubble ("N selected alerts", "Not sent"), then shows a
  tick and says "Copied" to screen readers. When the browser refuses, the panel says so
  under the message. Nothing is sent to Keep.
- **The chat's name (REV-84):** the open chat shows its name on one line under the panel's
  header, "New chat" until it has one. The name appears as soon as the assistant has given
  it (section 9), also while the answer is still being written. A long name is cut and
  stands whole in its tooltip. Lists of chats and of what is known show no such line.
- **Your chats (REV-84):** every chat in the list has a "⋯" button, "Actions for <title>",
  with Rename and Delete chat. Rename edits the name in its row: Enter or Save keeps it,
  Escape or Cancel leaves it as it was, and a failed save keeps what was typed. Delete asks
  first and says what goes and what stays (section 9). Deleting the open chat leaves a new,
  empty chat, and an answer still being written stops. Escape closes the menu or the edit
  before it closes the panel.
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

When a Q1 search matches more alerts than the rows it returns, the result also says how
many were left out and breaks every match down by alert name, from one exact count of the
same filter: the 8 most frequent names, each with its count, and the status, severity,
environment (REV-85), node, application and owner counts and the oldest and newest time of
its own alerts, with the rest counted rather than dropped. The breakdown is left out when
it could be wrong: a count list that may be incomplete, a count that fails, or a total that
differs from the search's; the rows are returned either way. The model is told to say what
holds for all the matches from this breakdown or a count, not from the rows (REV-79,
2026-12-18).

**Environment (REV-85).** The alert rows of Q1, Q2 and Q3 results and the Q7 rows carry a
v2 alert's `environment` (`production` when the sender left it out) and leave it out for a
v1 alert. The CEL fields the system prompt lists leave `environment` out, although
filters accept it: listed, it changed every turn's prompt and lowered a turn that looks
nothing up, so the model learns it from these results (REV-85, user decision 2026-12-20).
Previews of preset and rule changes label it Environment.

Keep records no test, demo or noise status for an alert; it records only a v2 alert's
environment (REV-85). When the alerts a Q1, Q2, Q3 or Q7 result returns, or Q1's
breakdown, have a node, application, component or site that holds a word such as test,
demo, qa, staging, uat or sandbox as a whole word, the result carries a note: a v2 alert's
environment is recorded in its `environment` field, which is where the model reads it, and
these names (quoted, at most three) only suggest more; the model says what they suggest as
its impression, not as a fact or a settled reason that the alerts matter less. keep-api
holds the note's exact words; before REV-85 it said that Keep doesn't record whether alerts
are test, demo or noise data. An alert's own name and object say what went wrong ("Ping
test failed", "/dev/sda1"), so they add no note. Other results are unchanged (REV-79,
2026-12-19). A result that fits its 24 KiB only without the note loses the note, not its
data; a Q7 page whose alerts have such names keeps room for it.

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
- A message is 1–4,000 characters. The model sees the chat's last 20 messages, the
  screen context and the tool results of this turn.
- **Try again replaces the failed attempt (2026-12-25).** Try again after a failed turn
  sends the same text with a new `command_id` and names the failed message
  (`replaces_message_id`, section 5). In the transaction that stores the new message,
  keep-api hides the failed one and the partial reply its turn kept: the chat, also when it
  is reopened, and the model hold the message once, at the end of the chat. It sends the
  screen context the message was first sent with, selected alerts included, although the
  screen changed since (REV-80). While the retry isn't stored, because the assistant is busy
  for example, the first attempt stays with the newest error, and Try again still replaces
  it. If the user stops the retry before it is stored, the first attempt stays without Try
  again, like any stopped message. Typing the same text again adds a message.
  - **Work is never hidden.** A turn that answered or prepared a change, one still marked
    running and a message of another chat stay, and the retry is added after them. A turn
    can finish on the server although the panel saw its connection break, and one is still
    marked running after the Product API restarted in the middle of it.
  - **Hidden, not deleted.** The hidden attempt goes with its chat. Until then only the
    review service reads it (section 14), because it shows what went wrong.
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
  (section 10), unless the turn remembered, changed or forgot something: then the
  receipt is the answer (REV-82).
- **What the model hears about the user (REV-82).** Nothing for a user with nothing
  remembered. Otherwise the system prompt carries, marked as data: the meaning of each
  known word that occurs in the message, the user's answer style, all their notes with the
  date each was said (REV-83), and only the names of
  the usual choices it can read with `use_habit` (section 13). A request to remember,
  change or forget adds at most one small model call to the turn, inside its budget.
- **Naming a new chat (REV-84).** The first message of a chat that its user hasn't named
  adds one small model call, made beside the answer and cut after 10 seconds. It sees that
  message, the screen's label and the number of selected alerts, marked as data, and
  nothing else of the user, the tenant or the chat. It never delays or fails the answer: the
  stream only ends once it is over. If the client goes away it is dropped with the turn.
- **Tool record (REV-82).** The turn stores a short record of its tool calls with the
  user message, so a failed turn keeps it too: for each call the tool, its arguments and
  the number of results or the error, at most 8 KiB in all; over that, arguments are left
  out first, from the last call back. Calls that remember or forget keep no arguments, and
  of a refusal only what names nothing that is known about the user. The
  record stays on the server: no route or event returns it, the chat's model never sees
  it, and it is deleted with the chat. The review service reads it (section 14), because
  the stored answer alone doesn't show why the answer was wrong.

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
| `POST /chats` | `{command_id}` | 201 `{id, title, created_at, updated_at}`; title is "New chat" until the first message names it (section 9). |
| `GET /chats/{chat_id}` | — | `{id, title, created_at, updated_at, messages: Message[], proposals: Proposal[]}`. 404 for another user's chat or one older than 30 days. |
| `POST /chats/{chat_id}/rename` (REV-84) | `{command_id, title}` | `{id, state: "renamed"}`. Control characters are removed and runs of spaces become one; a name that is then empty or longer than 60 characters is 422. |
| `POST /chats/{chat_id}/delete` (REV-84) | `{command_id}` | `{id, state: "deleted"}` (section 9). 409 `assistant_change_running` while a change of the chat is being applied. |
| `POST /chats/{chat_id}/messages` | `{command_id, text, context, replaces_message_id?}` | `text/event-stream` (below). Errors before the stream starts are JSON. `replaces_message_id` (2026-12-25) is the message Try again replaces (section 4); one that can't be replaced changes nothing. |
| `POST /proposals/{id}/approve` | `{command_id, edits?: [{index, text?, severity?}], selected_alert_ids?}` | `Proposal` with item results. Route budget 60 s. `meta.alert_revisions` (REV-80) maps the alerts in `selected_alert_ids` and the alerts the card's items target to their current revisions, as far as the user can read them; it is left out when there are none. |
| `POST /proposals/{id}/cancel` | `{command_id}` | `Proposal` (`cancelled`). |
| `POST /proposals/{id}/prepare-again` | `{command_id}` | `{message, proposal, cancelled_proposal_ids?}`: a new assistant message holding a new pending proposal built from the same operations against current state. `cancelled_proposal_ids` (REV-81) names the waiting proposals it replaced (section 6), left out when there are none. |
| `POST /proposals/{id}/undo` | `{command_id}` | `{message, proposal}`: the inverse proposal (section 7), already `approving`. The panel runs it at once with `approve`. |
| `GET /memory` (REV-82) | — | `{items: MemoryItem[]}`: what the assistant knows about the caller in this tenant, in the order of section 13's areas, learned items out of use left out. |
| `POST /memory/{item_id}/forget` (REV-82) | `{command_id}` | `{id, state: "forgotten"}`; 404 when the caller has no such item. |
| `POST /memory/clear` (REV-82) | `{command_id}` | `{state: "cleared"}`. |
| `POST /memory/undo` (REV-82) | `{command_id, message_id, change_id}` | `{message_id, change_id, state: "undone"}`; 409 `memory_changed` when the item changed later or everything was cleared since. |

Rename and delete (REV-84) need no more than access to the tenant, because they change
nothing but the caller's own chat. Both are 404 for another user's chat, one older than 30
days and one already deleted. Their receipts hold the chat's ID and the outcome, never the
name.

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

A missing or null `replaces_message_id` leaves the command's fingerprint as it was before
2026-12-25. An older keep-api answers 422 to the field, so it is deployed before the
frontend.

**Stream events.** Each event is `event: <name>` with a JSON `data:` line; a comment
line `: ping` is sent every 15 seconds.

| Event | Data |
|---|---|
| `turn` | `{user_message: Message, replaced_message_ids?: [id], cancelled_proposal_ids?: [id]}`, first, after the message is stored. `replaced_message_ids` (2026-12-25) names the hidden messages of the attempt this one replaced (section 4), left out when there are none; a replayed turn carries them too. `cancelled_proposal_ids` (REV-81) names the waiting proposals this message cancelled (section 6) and is left out when there are none; IDs only, so the event stays small whatever the cards' size. When even the IDs would take the event over 60 KiB, it carries `cancelled_proposals_truncated: true` instead and the client reads the chat after the turn. |
| `step` | `{id, state: "running" \| "done" \| "failed", label, detail?, detail_kind?: "cel" \| "text" \| "memory"}`. `memory` (REV-82) marks the "Used what I know" step; the panel shows its detail as a link to what the assistant knows. |
| `message` | `{message: Message}`, the stored assistant message |
| `proposal` | `{proposal: Proposal, cancelled_proposal_ids?: [id]}`; when the event would exceed 60 KiB it is `{proposal_id, truncated: true, cancelled_proposal_ids?}` and the client reads the chat (`GET /chats/{chat_id}`). `cancelled_proposal_ids` (REV-81) names the waiting proposals this card replaced (section 6), left out when there are none; a replayed turn carries them too. |
| `chat` (REV-84) | `{title}`: the name the assistant gave the new chat, once it is stored, at any point between `turn` and `done`. Left out when the chat keeps another name (section 9) and in a replayed turn; the client then reads the chat for it. |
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
| `memory` (REV-82) | `id` (the change), `action` (`remembered`, `changed`, `forgotten` or `not_saved`), `state?` (`saved`, `undone` or `cleared`), `name?`, `text?`: the receipt of one memory change; `text` follows `name`. `cleared` receipts carry neither. `not_saved` has no `state` and says in `text` why nothing was saved. |

**MemoryItem (REV-82, REV-83):** `{id, area: "words" | "usual" | "style" | "notes", name, text, full?,
source: "told" | "learned", chats, last_used_at, updated_at}`. `name` is shown bold and
`text` follows it; `full` carries the whole text when `text` shortens a long list.
`chats` is the number of chats a learned item was seen in.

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
- **Keep reviews chats automatically (REV-82, section 14)**, to list what the assistant
  should do better and to learn how each user works. The panel says so under the user's
  chats: "No other user can open your chats. Keep reviews them automatically, to list what
  the assistant should do better and to learn how you work. A chat is hidden 30 days after
  its last activity." What leaves a chat is bounded by sections 13 and 15.
- A chat older than 30 days (by its last activity) is hidden: it is not listed, not
  readable and not given to the model, even when it has not been deleted yet (SC 19).
- **The assistant names the chat, and the user can rename it (REV-84).** With its first
  message a chat is called by that message, cut to 60 characters, until the assistant has
  named it (section 4). What the model gives becomes one line without control characters,
  surrounding quotes and a final full stop, also cut to 60. When it gives no name, or too
  late, the chat keeps its first message as its name. Later messages never change a name.
- **The user's name wins (REV-84).** The user can change the name at any time, and Keep
  doesn't change it again, not even when the assistant's name arrives after it. Neither way
  of naming is activity: the chat keeps its place in the list, its 30 days and its turn for
  review. Chats from before 2026-12-17 keep their names.
- **Keep deletes a chat only when its user does (REV-84).** The user deletes their own chat
  in the panel, after a confirmation and for good. No other route, query or job of Keep
  deletes chats, and the assistant can't (section 1).
- **The operating team applies retention** by deleting chats
  whose last activity is more than 30 days old, as a login granted the NOLOGIN role
  `keep_assistant_retention`, with the statement in the OpenShift runbook.
- **What a delete removes.** Either way, deleting a
  chat deletes its messages and proposals; it never touches the history its approved
  changes wrote. It also deletes the chat's review mark (REV-82). Problems, their
  sightings and what the assistant knows about a user are not part of a chat and stay
  (sections 13 and 15). The command receipts of Approve, Cancel, Prepare again and Undo
  stay too. They hold the card as it was answered, with the titles of its targets and a
  proposed note, and none of the user's messages; no screen or route lists them (user
  decision, REV-84).
- **A delete during other work (REV-84).** While a proposal of the chat is `approving`, the
  delete is 409 `assistant_change_running` and removes nothing, because the approval still
  has to store its results; an interrupted one is finished from its card first. A waiting
  proposal goes with the chat and nothing is applied: an approve that arrives later is 404.
  A turn still running ends with `error`, and nothing of it is stored or remembered. A
  review under way stores nothing.
- SC 19's retention matrix carries the assistant-chat row (REV-79 and REV-84 notes there).

## 10. Limits and failures (N3; REV-79)

| Situation | Behavior |
|---|---|
| Model endpoint refuses, times out or answers malformed, or the model writes no text in the whole turn | The stream ends with `error` `assistant_model_unavailable`; the user message is kept; the panel says the assistant can't reach its model and offers Try again, which replaces the failed attempt (section 4). The rest of Keep is unaffected. |
| Turn over 90 seconds | `error` `assistant_timeout`; finished steps and the user message are kept. |
| More than 12 tool calls | `error` `assistant_tool_limit`. |
| Unknown or forbidden tool name from the model | Refused inside the turn; nothing is written. |
| Process busy | 429 `assistant_busy`, Retry-After 10. |
| The call that names a new chat fails or takes over 10 seconds (REV-84) | The answer is unaffected and the chat keeps its first message as its name; one warning is logged with the reason and no text. |
| A turn already running for the user | 409 `assistant_turn_running`. |
| Delete while a change of the chat is being applied (REV-84) | 409 `assistant_change_running`; nothing is deleted, and the panel says to delete the chat when the change has finished. |
| Not configured | 503 `assistant_not_configured` (status still answers). |
| Database unavailable | The usual route-specific 503 (SC 6). |

## 11. Configuration (N2; REV-79)

The Product API and the review service (REV-82, section 14) read these settings, supplied
through their `CONFIG_SECRET`; no other workload gets them:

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
through Keep in the current tenant. The review service also sends it the texts of the
problems already listed, which hold no names (section 15). Give both workloads the same
settings. With the assistant off the review service stays up, healthy and idle.

## 12. Observability (N3; REV-79)

- **Logs:** events `assistant_turn` (chat and turn ids, outcome, step count, tool
  count, durations) and `assistant_approval` (proposal id, item counts by outcome).
  Never logged: message text, model text, tool arguments and results, CEL, names, the
  endpoint address and key (observability 4). REV-82 adds `assistant_review` (one chat
  reviewed, failed or given up, with counts and duration), `assistant_problem` (each time
  a problem is seen and each status change: number, type and outcome) and
  `assistant_memory` (each change of what is known about a user: outcome and area). They
  never hold a problem's text or anything remembered.
- **Metrics:** `keep_assistant_turns_total{outcome}`,
  `keep_assistant_model_seconds{provider}`, `keep_assistant_tool_calls_total{tool}`
  (closed tool set) and `keep_assistant_items_total{outcome}`. REV-82 adds, from the
  review service, `keep_assistant_problems{state,kind}`, `keep_assistant_chats_waiting`,
  `keep_assistant_oldest_wait_seconds` and `keep_assistant_entries_refused_total`
  (entries dropped by the name check). Its events raise `keep_events_total` like every
  event, with the problem type or the memory area as `reason`; that is the trend over time
  for BI, next to the tables of section 15.
- **Service level:** assistant routes have the class `assistant` and are left out of
  the read and command objectives (observability 8).
- **RUM:** the UI section `assistant` (observability 9).

## 13. What the assistant knows about a user (REV-82)

Each user has their own memory in each tenant. Nobody else can read it, and it never
changes permissions, what needs approval or what a tool may do. It reaches the model only
as data.

| Area | Key | Value |
|---|---|---|
| `words`: what your words mean | the word or phrase, compared without case and extra spaces, at most 60 characters | a meaning of at most 300 characters, or at most 30 names of at most 100 characters and what they are (objects, applications, components, nodes, sites, people or names) |
| `usual`: what you usually look at | `period` | the last 1 to 720 hours |
| | `severities` | severity names |
| | `status` | firing, acknowledged or resolved |
| | `objects` | at most 30 names and what they are, as for words |
| | `order` | newest, oldest or most severe first |
| `style`: how you like answers | `length` | short, medium or long |
| | `detail` | at most 120 characters, such as "numbers first" |
| | `language` | a language name |
| `notes`: other things you asked me to remember (REV-83) | a random ID | the user's own words, at most 200 characters |

A note is for what fits no other kind, such as "call me Sam from now on", and for a choice
that the user wrote in an earlier message and now asks to keep. A user has at
most 50 items per tenant, at most 10 of them notes; the review service stops adding at 40,
so there is room for what the user says. A new item beyond a limit is refused, and the reply
carries a `not_saved` receipt with the reason, whatever the model writes. Undo of a forgotten note still works then, and new notes wait until fewer than 10
are left.

- **Told and learned.** An item is *told* when the user asked for it and *learned* when
  the review service found it (section 14). Told beats learned: the service never changes
  a told item, and a told item replaces a learned one with the same key.
- **How it is used.** keep-api matches the known words in the message itself, as whole
  words and behind Hebrew prefixes, but not inside a longer name ("prod" in "prod-us" or
  "api.prod.internal"), and gives the model their meanings. Of the saved words that the
  message doesn't hold, the model learns only how many there are, so that it doesn't tell
  the user that nothing else is saved. The usual choices are used
  when the message leaves something out: the model reads one with the `use_habit` tool.
  Both show the step "Used what I know" above the answer, with what was used. Answer style
  always applies and shows no step, because it would stand above every answer (user
  decision).
- **Notes (REV-83)** are always told: the review service never writes one, and the
  database refuses a learned one. All of a user's notes reach the model in every message,
  each with the date it was said, and like answer style they show no step. The current
  message wins over a note. A note that takes the place of another ("call me Max instead")
  changes it in one step, with one receipt that names the old one, and one Undo. The same
  words are kept once: saying them again gives the note a new date, two chats that save them
  at the same moment leave one, and Undo of a forgotten note is refused when it was said
  again since. Undo also brings back the date the words were said.
  A note can't make the assistant act later on its own, approve anything or hold a
  password or key. Asked for that, the assistant says that it saved nothing. Keep can't
  recognise a password in a text, so this last rule rests on the model.
- **On explicit request only.** `remember` (which also changes) and `forget` are offered
  in every turn, viewers included. They work only when both checks pass: the call quotes
  words of the current message that make the request, and a second, small model call that
  sees only that message and the user's notes agrees that it asks to remember, change or
  forget. The notes let it see that "stop calling me Sam" takes one back. If a check
  fails or can't run, nothing is saved and the model is told so. Text inside alerts, notes
  and results can't make such a request.
- **What is saved comes from the user (REV-83).** keep-api compares what `remember` would
  save with what the user wrote, and refuses the rest with the reason:
  - a word, its meaning, an answer detail and a note are copied from the user's own
    messages in the chat, whatever the case, the spaces and the quotes;
  - names stand in the user's messages or, when the current message points at something
    shown ("remember these"), in what an earlier reply of the chat showed: its text, its
    lists and the titles of its results. Names found while answering the same message are
    shown first, and the user then asks to remember them;
  - a period, severities, a status, an order, a length and a language equal what the small
    model call read in the current message;
  - names to which the message gives a name of their own ("remember these as my services")
    are kept as that word, not as what the user usually looks at;
  - a note holds nothing that asks the assistant to do or report something by itself later,
    as the small model call read it in the message;
  - a note, a meaning or an answer detail leaves nothing to an alert, an incident or a
    result, as the small model call read it in the message ("use the newest alert's
    severity as my usual severity"), and a note doesn't repeat the request for a choice
    that was refused because the message doesn't state it: such a value can only come
    from the user's own words, so the assistant says what it is now and asks the user to
    state it.

  Words, meanings, details and names must match as whole words, as known words do. A Hebrew
  word that starts with a letter Hebrew joins to the next word (ש, ו, ה, ב, ל, מ, כ) goes
  back to the model once before it is saved, because code can't tell that letter from one
  of the word's own: from "תזכור שפרוד זה payments-eu" the model saves פרוד, and from
  "תזכור שמונגו זה ledger-db" מונגו. A message
  sent with a suggested reply counts as the words on its button, because the user has read
  nothing else of it.

  **What remains:** a name that an earlier reply showed, or the label of a button, can come
  from an alert, and `forget` or a replacing note can pick another item than the user meant.
  The receipt shows each, and Undo takes it back. Text that the user pastes into their
  message counts as theirs.
- **Receipt and Undo.** The change and its receipt are stored with the reply in one
  transaction, so a turn that fails or is stopped saves nothing. The panel shows
  "Remembered", "Changed" or "Forgotten" with Undo. Undo puts the previous value back; it
  is refused with 409 `memory_changed` when the item changed later or everything was
  cleared since. The previous value is kept on the server with the message and goes away
  with the chat. Command receipts hold only IDs and the outcome.
- **Forget** keeps the area and the key and removes the value, so the service doesn't
  learn the item again. Being told it again, or Undo, brings it back.
- **Clear everything** removes every item and every forgotten key, blanks the receipts,
  the previous values and what "Used what I know" showed in the user's chats of that
  tenant, and records the time. From
  then on only messages sent after it are learned from. A turn or a review that was
  running checks that time before it saves; the turn then says in its receipt that nothing
  was saved. The user's chats stay.
- **Fading.** A learned item that was not used or seen for 60 days is no longer used or
  shown, and the review service deletes it. Told items stay until the user changes them.

## 14. Review service (REV-82)

One background process, `python -m keep.assistant.review`, runs from the Product API image
as its own deployment ([worker scope 7](spec-worker-scope.md#7-assistant-review-service)).
It signs in to PostgreSQL through the role `keep_assistant_review`, which reads the chats
of every tenant and can't change or delete them. The Product API's role never gets access
to another tenant's chats.

- **When a chat is reviewed.** 15 minutes after its last activity, deciding a card
  included, never while a turn or an approval runs or a card waits, and only within 30
  days of the last message. A chat
  is reviewed once; when the user continues it, only the new messages are reviewed.
- **What is never reviewed (user decision).** Messages sent before the service first
  started with a usable model endpoint. They were written when the panel said that only
  the user can see their chats. No model call of the service gets them, not even as
  context.
- **Two model calls per chat.** One lists problems, one looks for habits. Results come
  back as arguments of a closed tool, so both SDKs work, and keep-api validates them.
- **The problems call** gets the new messages, attempts that Try again replaced included
  (section 4), and up to 10 earlier ones for context: the
  user's text, the screen's name, the steps, the answer's text, result titles, changes
  with their outcome, and the tool record (section 4). It also gets up to 150 listed
  problems, open ones first. It reports at most 3 problems, each naming the new message
  that shows it and either a listed number or a new entry. An unknown number, or a message
  it was only given as context, is refused. When more problems are listed than it was
  given, each new entry is first compared with the others, fixed and dismissed ones first,
  whatever their type.
- **The habits call** gets only the user's own messages: from their last 10 chats in that
  tenant, within 30 days, sent after the service's first start and after the user's last
  Clear everything. It never gets answers, results or alert text. A message sent with a
  suggested reply counts as the words on its button, as in section 13, never as the text
  behind it. Only buttons offered before the message count: one offered later can't replace
  what the user typed. An item counts only when it cites messages of at least two chats, and
  for a word, messages that contain it. It can't report a note (REV-83).
- **One copy at a time per chat.** The service claims a chat with a 10-minute lease and
  renews it while the review runs. No transaction is open during a model call, which may
  take 120 seconds. Everything a review found is stored with the review mark in one
  transaction, which first checks that this copy still holds the lease and that the user
  hasn't cleared their memory meanwhile (if so, only the habits are dropped). Two copies
  during a rollout therefore store nothing twice for a chat. When they review two chats at
  the same moment, each may list the same new problem; one of the two can be dismissed.
- **Failures.** While the endpoint is unreachable, chats wait and the service tries again
  after a minute. A chat that keeps failing while others succeed, or whose answers are
  malformed, is given up after 3 tries and doesn't hold back the next one.
- **Signs of life.** A separate task keeps the health file, the lease and a heartbeat
  fresh, also during a long call. The heartbeat, the last review, the first failure since
  the last success and the number of waiting chats, the one under review included, are
  kept in one control row, which the Product API reads for the page of section 15.

## 15. Assistant problems (REV-82)

Global super admins see the list under Administration, Assistant. Nobody else can read or
change it, tenant admins included.

- **An entry** has a number, a type (misunderstood request, wrong answer, wrong change,
  missing ability or needless question), what was wrong and what needs fixing (160
  characters each) and an example (280); a longer text is cut after a whole sentence. It
  never proposes the fix.
- **Times and users.** Each user message in which the problem showed is one sighting.
  "Times" counts sightings, "users" the distinct people behind them. A sighting holds the
  message's ID, the person and the time, no text, and outlives the chat.
- **Status.** An entry is open, fixed or dismissed. A fixed entry returns to open, marked
  "Came back", when it shows in a message sent after it was marked fixed; a message sent
  before that changes no status. A dismissed entry stays dismissed. "Mark fixed" means
  that the fix runs in this installation; marked earlier, the entry comes back at once.
  Reopening an entry by hand clears the "Came back" mark. Every status change is kept with
  its time and the person, or the service.
- **No names.** The list is photographed for a coding agent outside the private network,
  so keep-api refuses an entry, whatever the prompt said, that contains a name from the
  chat's results, filters or tool arguments (a person, tenant, alert, incident, object,
  application or host) or two unusual words in a row of one; an identifier-like word from
  any of the chat's messages (one with a hyphen, dot, underscore, digit or inner capitals)
  or a capitalised word inside a sentence; a capitalised word inside a sentence of the
  entry itself that isn't an ordinary one, because the chat may spell the name in Hebrew;
  an address, a file path, an ID, a phone number or a long run of digits; or six words in a row from a user's message.
  Names made of ordinary words count too: one joined to a word like server, service or
  API ("web-server", "Order Service"), one with a number ("node-7"), the title of an alert
  or incident, and the value that a filter compares an application, component, object,
  node, site or operator with. Plain numbers, times, dates and durations, Keep's and
  product words and ordinary hyphenated words ("read-only", "server-side") are allowed.
  Examples use the made-up names Alex and Sam. The model gets one chance to rewrite a
  refused entry; after that it is dropped and counted. **The check has a limit:** a single
  ordinary word that stands as a name only in what the user or an answer wrote
  ("billing"), one word of a longer name ("kraken" of "kraken-api"), a name that the chat
  spells in another script and the entry writes in small letters or puts first in a
  sentence, or a secret made of plain words, can't be recognised. The prompt forbids them,
  and the runbook tells the admin to read the page before photographing it.
- **Picture view** shows the entries of the current filter on plain pages in large text,
  without scrolling, always in the light colours. Its header names the Keep API build
  (`KEEP_SERVICE_VERSION`, left out when it isn't set) and the model.
- **The service has stopped.** The page says that chats aren't being reviewed when the
  heartbeat is older than 5 minutes, or when chats wait and every model call has failed
  for 15 minutes, counted from the first failure since the last success. The list keeps
  working.

Routes, with the session, envelope and receipt rules of section 5 (scope
`"{actor}:assistant-problem"`); anyone but a global super admin gets 403 `forbidden`:

| Method and path | Body | Answer |
|---|---|---|
| `GET /api/admin/assistant/problems` | query `state` (`open`, `fixed`, `dismissed`), `came_back`, `limit` (1–100, 50), `cursor` | `Problem[]`, most frequent first, with `meta: {next_cursor, counts: {open, fixed, dismissed, came_back}, service: {state, last_review_at, chats_waiting}, build, model}`. `counts.came_back` is for the chosen state. `service.state` is `running`, `stopped`, or `off` when the assistant isn't configured. |
| `POST /api/admin/assistant/problems/{number}/state` | `{command_id, state, expected_revision}` | `Problem`; 409 `revision_conflict` when its status changed meanwhile. |

**Problem:** `{number, type, wrong, needs_fixing, example, state, times, users,
last_seen_at, came_back, fixed_at?, since_fix?, changed_at?, changed_by?, revision}`.
`type` is `misunderstood`, `wrong_answer`, `wrong_change`, `missing_ability` or
`needless_question`. `came_back` counts its returns, `since_fix` the sightings after
`fixed_at`, and `changed_by` names the person behind the last status change. New sightings
don't raise the revision; status changes do.

## 16. Acceptance

See [Keep assistant (REV-79)](../verification/verification-plan.md#keep-assistant-rev-79)
in the verification plan.
