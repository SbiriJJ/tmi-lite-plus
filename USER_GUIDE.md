# TMI Lite+ for AI agents — User Guide

Version 2.11  
Stable build: 2.11.9862.32917 — 1 January 2027
2.x Rolling build: 2.7.9832.23393 — 2 December 2026  
Codex CLI used for development: 0.180.0

TMI Lite+ is a lightweight independent Windows client for Codex CLI. It does
not provide an AI model, account or subscription. It is hobby-developed and
free of charge; lawful personal or professional use is allowed entirely at
the user's discretion and risk. Read the supplied EULA and notices.

## 1. Install and start

Extract the complete Win64 package into a writable directory. Keep
`TMILitePlus.exe`, `TMIHost.exe`, `TMIDesktop.exe`,
`TMIMaintenance.exe`, documentation and viewer assets together.
All four executables must be from the same bundle. Version 2.11 uses local IPC
protocol 18; update the runtime executables together, not one binary at a time.
Start `TMILitePlus.exe`; it starts/connects to the resident host as needed.
Accept the versioned EULA when requested. Acceptance stores its version and
SHA-256 fingerprint; a changed EULA version or text asks for acceptance again.

Codex CLI and its authentication are separate. If it is missing, the host opens
CLI Setup before enabling Codex connections. Use the displayed install/update
commands or run them manually. When ChatGPT authentication is required, the host
starts Codex's native browser login; finish it in the browser. TMI does not store
an OpenAI password or token of its own. Other Codex-supported authentication
continues to be handled by Codex. A failed/uncertain prompt is not resent after
login automatically; review it and send it explicitly.

For **1.x to 2.x**, upgrade manually: finish work, close old frontend instances,
exit any running host, back up settings/Codex data and extract the full 2.x ZIP.
The old single-executable updater is not a four-binary 2.x installer. Do not
overwrite an executable while it is running.

You may also start `TMIHost.exe` directly. It stays in the tray without requiring
a frontend and can open Maintenance for initial CLI setup. A disconnected
frontend waits for host availability and cannot submit prompts.

## 2. Projects, threads and working directories

The **Show Threads** toggle switches the grouped browser over the left sidebar;
its crossed-out state shows the current thread's agents and changed files.
**New**, **Sessions** and the search-icon button remain visible in the same
command row. Click a project to expand/collapse it and a thread to open it. Project,
thread title and working directory are shown separately. Project assignment
does not move files or change a thread's working directory.

The browser order is **Pinned**, projects in their normal recent-activity
order, then **Unassigned**, **Documents** and **Archived**.

- **Pinned** opens automatically once per frontend startup. A pinned thread
  remains under its normal project too; both rows open the same thread, not
  another writer. Manual expansion/collapse survives refreshes.
  With CLI 0.167, section notifications also refresh Pinned
  membership and ordering through TMI Host, without reloading the conversation.
  They do not provide a cross-process database watcher for the ChatGPT desktop app.
- **Unassigned** contains active threads without a project, except those
  presented in Documents.
- **Documents** groups unassigned threads working in the current user's Windows
  Documents folder or a subfolder, including redirected paths. An assigned
  thread appears under its project even when it works in Documents. Reopening
  a project or special group refreshes its contents, except for an already
  loaded Pinned group.
- **Archived** is always available at the bottom. Expand it to load archived
  metadata. Selecting an archived row shows information without resuming it;
  its context menu offers **Unarchive** and **Delete**, with confirmation.

When Codex supplies read state, a **blue dot** marks a thread with an unread
result. Bring its conversation to the foreground and scroll to the first unread
response. TMI reports it read only when the relevant text is in view. Loading
the list, keeping the window minimized or covering the conversation with the
Queue panel does not mark the result read. If the result is outside the loaded
history, load more history to reach it. TMI does not fetch extra messages or
change the history limit just to clear a dot.

The search icon opens a modeless **Search** window. Enter a query and press Enter
or Search: title matches arrive first, followed by single-line message excerpts.
All projects and Unassigned are searched; Include archived also searches archives.
Title matching is case-insensitive. Stop keeps results already received.
There is one excerpt per matching thread. Click a title to open its thread; click
an excerpt to open that thread and a separate historical view at the match.
Only the selected historical turn is fetched. If the original text is unavailable
or ambiguous, the exact server excerpt is shown with an explicit context note.
Full Load remains available and unchanged. Thread rows show titles without pin/date
prefixes; last-activity date and time are in their tooltip, formatted by Windows.

Right-click actions apply to the row actually clicked. **New** offers an optional
working directory, title and project, then waits for the first prompt before
creating a thread. Leave the title blank for Codex to name the thread. When the
directory is blank, an existing project supplies its first root in project order;
without a project, TMI uses the current user's Windows Documents directory.
Both are sent explicitly, never inherited from another conversation or the TMI
executable. If the project has no roots, or you create a new named project,
choose a directory explicitly. An unavailable root is reported, not replaced
silently. Choose an existing project, explicitly create a named
project, or leave it unassigned. Global/special-group New starts without a project;
New in a real project preselects that project. Choosing a directory does not
create a project. The first prompt keeps the model and reasoning selected for it.
If Codex confirms different permissions for a new thread, TMI retains the
unsent prompt and explains the difference in Activity. Check the effective
settings before sending again.
**Duplicate (fork)** retains the source project independently of the chosen
working directory and requires an initial prompt. Rename and project assignment
are server-backed operations. Named project creation is explicit.

If a new project's directory already belongs to one or more known projects,
choose one of those projects or **Create another project**. The directory
you chose stays the same. An ID suffix distinguishes projects that share
a name. TMI checks Codex's confirmation before continuing; if a new thread's
project cannot be confirmed, the first prompt is retained.

**Open in ChatGPT desktop** opens the selected conversation using the
registered Codex link. It does not import projects into the desktop app
or change the working directory. Close the thread in TMI before working
on the same project in another app.

List commands keep the ID of the row right-clicked, including while a menu or
dialog is open and the list is reordered. Pin, Rename and Assign to project are
not blocked by unrelated work in the current frontend. Requests already pending
for that operation and unavailable destinations still prevent submission.
Archive/Delete check the resident work affected by the target; they do not stop
another conversation automatically. New/Open/Duplicate still respect actual
frontend selection transitions. Catalog changes refresh the affected groups in
other frontends without reloading their open conversation or adding polling.

**Project Roots**, opened with the working-directory **Project Roots** button, lists roots
and refreshes them from project threads. Add a root using the edit/folder dialog,
remove unused roots, or assign the selected root to the current thread.
A used root cannot be removed. Changing cwd does not invent a replacement
project or change the thread's project ID.

### Project notes

The **Notes** button to the right of the project name opens a right-hand panel.
It starts at the thread sidebar's preset width. Drag its splitter to resize it;
closing and reopening preserves that width in the current frontend only. The
width is not written to the INI and resets on the next frontend startup.

Notes are local TMI files, not Codex messages or server project metadata. The
project view combines its roots with the working directories of all its active
and archived threads, deduplicates the paths, loads their notes and sorts them
**oldest first**. Loading this directory metadata does not load conversation
history or change roots, project assignments or working directories. A selected
note shows its text and originating directory. Completed and Priority do not
change chronological order.

The same Memo is used to read and write notes. It starts as **New** when the
frontend opens, the project changes or the notes list is rebuilt. Above it, an
information line describes its state and a path line shows the note's directory
or the target directory for a new note. A leading `*` on that path means there
are unsaved changes.

- **<Prompt** appends the Memo text to any existing prompt, separated by a blank
  line. It does not send the prompt.
- **New** starts an empty note in the **currently selected working directory**,
  not the first project root or the directory of a previously selected note.
- Selecting an existing note makes the Memo readonly. **Edit** enables changes
  to its original file, including notes from another working directory, and
  places the cursor at the end. Editing remains enabled after a save or a
  change of focus; it does not require another Edit click for each change.

Changes are saved automatically when leaving the Memo and before leaving the
current note or closing the frontend. A successful save clears the `*` and
updates only the affected list entry. A new note containing only spaces or
other non-graphic characters is not saved. Clearing an existing note asks for
confirmation to delete it; declining restores its saved text.

If saving fails, including when another frontend or editor changed the file,
TMI does not silently overwrite it. The Memo becomes readonly with its unsaved
text preserved, the information line reports the error in red, and **Edit**
becomes a yellow **Save** button for retrying. **New** remains available and asks
for confirmation before discarding that text. The original file is unchanged
when a conflict or write failure prevents saving.

Local notes also work while disconnected, using the project directories
already known to the frontend and the selected CWD. Use **Refresh** to reread
notes and, when connected, refresh the project's directory metadata. There is
no background polling or automatic filesystem monitoring.

Right-click any listed note to mark **Completed/pending**, switch
**Priority/Normal**, or **Delete** it. These actions operate on that note's
original file, even when its directory differs from the currently selected CWD.
Delete asks for confirmation showing the note and its file path; it permanently
deletes the file. Missing/inaccessible directories, invalid files and concurrent
changes are reported rather than silently replaced or overwritten.

Each working directory stores one UTF-8 Markdown file per note directly inside
`.tmi-notes`. Files have four frontmatter fields (`id`, `created`, `completed`,
`priority`) followed by the note text. You can edit the text with an external
editor; preserve the frontmatter and use Refresh afterwards. Concurrent edits
are detected before saving rather than merged. Moving the working
directory together with `.tmi-notes` carries its notes with it. Notes are not
automatically included in thread-transfer ZIPs, synchronized between computers,
or inserted into an AI prompt without choosing **<Prompt**.

### Agents and project assignment

**Spawn agents** shows saved descendants of the open thread, including nested
agents, with nickname and role when supplied by Codex. It is independent of the
browser's selected row. **Subagents** shows live activity. Each agent stays
visible while active, even if the parent turn ends or another one starts.
An empty live list does not mean there are no saved agent threads. Agent
metadata discovery is scoped to the open thread.

Double-click an agent in either list to open its conversation in a separate
read-only window with text search. TMI reads it through the parent's Codex
process; it does not resume the agent, detach the parent or switch the writer.
For an active agent with paginated history, the reader refreshes its latest
saved turn (up to 100 items) every three seconds while open. Inactive agents
show static history; ephemeral and legacy agents do not offer live history.
Stop or close the reader without interrupting either agent.

Only after an explicit expansion of a real project returns zero active threads
does TMI scan unassigned threads for automatic assignment, at most once per
frontend startup. It assigns unique existing-root matches only, excluding
Documents and descendants; it never creates or deletes projects. Ordinary
refreshes, automatic expansion and display filtering do not trigger the scan.
The separate manual **Assign unassigned threads to projects...** command shows
the complete proposal before accepting/cancelling it. Only acceptance permits
the proposed new projects; shared paths reuse the same project.

## 3. Send, steer, queue and settings

Write in the prompt editor. **Ctrl+Enter** uses its normal send/steer action
there; Enter in another editor does not send a prompt. Append queues ordinary
follow-up input; Steer sends input into the current work. Stop interrupts the
turn. TMI does not expose/override Codex's experimental `instant_interrupt`.
In CLI 0.163.0 that feature is enabled by default but remains experimental;
Code Mode interruption is stable and enabled. Effectiveness is determined by
Codex and its current operation, not by an extra TMI interrupt command.
During automatic compaction of an active turn you can still try **Steer**.
Codex decides whether it can accept the input. To request a separate turn
instead, use **Enqueue**.
Steer keeps the prompt and attachments visible and locks editing until Codex
acknowledges the request. If the turn ends first or the request fails, TMI
unlocks and retains the draft.

**Sleeping** means Codex has paused the current turn, not completed it.
You can still use **Steer**. The host preserves this state when you reattach
and excludes the sleeping interval from local Worktime.

In the prompt editor, **Alt+Backspace** undoes one edit and
**Alt+Shift+Backspace** redoes it. A paste or deletion of a selection counts
as one edit. Ctrl+Z keeps its native behavior.

**Enqueue** and **Queue (n)** use the persistent server-owned prompt queue.
Its panel reads, edits, removes, reorders or starts queued prompts. The next
prompt has a compact preview. The native queue has no pause control; local
Schedules, described below, are separate. At 100 queued prompts the Enqueue
button turns red. This warns that Codex may reject the next entry; it does
not prevent submission. A rejected prompt stays in the editor.

Attachments may be selected with Files or dropped on the prompt.
If opening a work fails after **New**, the first prompt stays in the editor for
an explicit retry; TMI does not silently discard or resend it.

**Goal** submits the text currently in the prompt editor as a new active Goal;
it does not change Append, Steer or Ctrl+Enter into a Goal command. Those actions
always send ordinary prompts. Goal is available when idle if there is no
unresolved Goal. Above 4,000 characters, the button turns red and its hint
warns that Codex may reject the objective. The warning does not block submission.
TMI starts the turn after confirmation and retains the draft on failure.

The Goal row shows its native state and provides edit, pause/resume and delete
actions independently of the new-Goal button. Its background is green while
active, yellow while paused, blue when complete, red when blocked, and orange
when usage- or budget-limited. Changing the objective of a completed Goal
reactivates it through Codex; accepting the identical text does nothing and does
not reset its usage. Goal management is also available during a running turn
when the server and the requested operation are ready.

Agent follow-up links paste text only after confirming any draft overwrite;
they never send it automatically. Question links open the Questions window.

Model/reasoning and confirmed settings come from native thread metadata.
Manual changes send only their relevant settings, preserving unrelated
permissions. Rejected changes restore confirmed values. An acknowledgement is
not a promise that a model/reasoning change has affected an already-running step.
If a saved thread model is unavailable, TMI uses a valid configured default.
If that default is also unavailable, it selects the newest numeric model version
advertised by the server, retaining catalog order for equal versions. This does
not modify `config.toml`. A supported manual model/reasoning selection can also
retry an interrupted model-resolution step and reopen the same existing thread.
Buttons become available after the server has actually opened the thread; TMI
does not bypass that connection requirement.

**Web search** shows the thread's preferred search mode. Set the shared default
in **Configuration > Global Codex defaults**; with no configuration entry it is
**Cached**. The thread selector marks that choice with **(default)**. Choosing
it removes the thread override. Codex decides what search mode it can use each
turn from the preference, sandbox, provider and policy; changing sandbox does
not write a different preference into TMI.

**Output detail** is a per-thread control: **Model default**, **Low**, **Medium**
or **High**. Two threads using the same model can use different detail levels.
Selecting **Model default** removes the TMI override and leaves the choice to
Codex. TMI does not edit a shared verbosity setting or erase one set outside TMI.

For a new conversation, the two choices apply when its thread is created.
For an idle loaded thread, changing either choice closes and reopens only that
thread's Codex session. It keeps the same thread ID, project, working directory,
model, reasoning and permissions, and does not send a prompt. The frontend stays
connected to Host; other threads are unaffected. The controls are unavailable
during work, compaction, pending requests or connection transitions. A failed
change remains visible and is not saved as a confirmed choice.

**Reasoning summary** starts at **None** for both new and existing threads unless
you have chosen a different value for that thread in TMI. A manual change uses
Codex's native settings and does not reopen the thread; the choice applies to
subsequent turns and is retained for the next time you open the same thread.
Readable summaries sent by Codex appear temporarily next to Activity, not in
the conversation history.

**Sandbox** lists the three traditional modes and the custom permission profiles
that Codex allows for the current working directory. Profile choices use their
native IDs and are not converted into simplified sandbox rules. **Approvals** and
**Auto-review** remain separate. **Network access** is not editable for a custom
profile: its network rules belong to that profile. Changing model or reasoning
does not replace the permission profile. **CLI Setup → Sandbox Profiles**
edits only the selected global profile while disconnected. It does not change
Codex defaults or edit project profile files. Windows backend limitations
still apply; the legacy elevated backend requires effective root read access.

Fast, Ultrafast, Auto-review, Network access, Auto switch and Poll use compact toggle buttons.
On uses the active color; Off uses the normal background with a thin diagonal
red slash and readable text. Poll is idle limit polling; its hint shows the
configured interval. Fast and Ultrafast reflect Codex's available service tiers, not a
guarantee of speed or model availability.
They are mutually exclusive and independent of reasoning effort. If the
catalog does not offer a speed for the selected model and account, its button
stays disabled. Click the selected speed again to return to Standard.

**Auto switch**, below the thread settings, is host-owned and changes all frontends
until the host restarts. After an accepted prompt it activates an already-open,
non-minimized frontend, prioritizing input requests, permissions, then idle
threads; ties use most recent activity. It focuses the prompt without changing
its draft. Threads with errors, detached threads and unavailable windows are
not selected. If another frontend is working but none is ready, a modal **Close**
dialog marks deferred switching. Closing it or leaving the frontend cancels the
wait. No periodic check or new frontend is started.

For a thread with a frontend, task completion, input/permission requests
and new errors use native Windows taskbar flashing, including minimized
windows. This attention signal is independent of Auto switch and never
restores a minimized window or adds a Windows notification.

**Schedules**, beside Goal, manages local scheduled prompts owned by TMI Host.
It turns green when at least one schedule is active. It opens the schedules
panel in the left-hand thread-list area, or opens **New schedule** directly
when no schedules exist. The panel lists upcoming activations separately for
repeating schedules. **Enable/Disable** and **Delete** on a row affect the
entire schedule, not only that occurrence; deleting asks for confirmation.
Disabling a schedule also prevents its already queued jobs from being dispatched.
Disabling prevents future activations; it does not withdraw a prompt already
claimed for delivery or accepted by Codex.

Choose **New...** or double-click a row to edit its name, prompt, start date/time,
recurrence and delivery mode. A schedule normally targets the current thread;
choose another known thread or enter a thread ID to target it explicitly.
Alternatively, choose a new thread at each activation, its project and working
directory. Delivery is **append** by default (queue), **steer** (guide current
work), or **absolute** (stop current work and send). Local time and UTC are
available. The simple repeat selector supports minutes, hours, days and weeks;
the recurrence-rule field also supports multiple times and weekdays.
Supported rules use SECONDLY, MINUTELY, HOURLY, DAILY or WEEKLY; monthly/yearly
rules are not supported. Unsupported rule fields are reported rather than ignored.

Host must be running for local schedules to execute, but no frontend has to stay
open. After startup or CLI Maintenance, scheduled delivery waits for CLI readiness
and initial connection/loading requests to finish, then for 20 seconds of quiet.
Definitions remain available during this wait; occurrences due during the wait
are retained. **Send missed now** reports that startup is still settling if used
before delivery is enabled. Ordinary work after this startup gate opens does not
restart the delay. Its tray menu pauses/resumes all scheduling. One-shot deadlines missed
while unavailable or because delivery failed remain marked **missed**. Open
their editor to **Send missed now**, or choose a future start and Save to
reschedule. Missed recurring occurrences appear only in that schedule's
execution log; future activations continue normally. This local scheduler is
separate from Codex's persistent prompt queue and from cloud automations.
Definitions and logs are stored per Windows user in
`%LOCALAPPDATA%\TMILitePlus\schedules.json`. Interrupted unconfirmed deliveries
are marked missed after restart, never replayed automatically. Save failures
stop scheduling and are reported in the schedules panel.

Prompts cannot be submitted while disconnected. Drafts are not discarded merely
because a native connection is unavailable.

## 4. Resident work, Sessions and tray

The resident `TMIHost.exe` owns one independent Codex app-server process per work.
Switching a thread or closing its frontend detaches it; work and pending native
requests may continue. Closing a frontend does not exit the host.

On startup/reconnect, a frontend can reattach to an available resident work,
preferring the last-used thread. It does not take over a work attached elsewhere
and does not create a second native resume/writer. Threads attached to another
TMI frontend cannot be opened for conflicting work. Selecting one activates its
existing TMI window instead, restoring it if minimized and preserving the
current frontend's conversation and draft. If Codex reports that another
application owns the writer, TMI explains that the thread is unavailable and
asks you to close it there before trying again.

The frontend **Connect / Disconnect** button affects only its selected
conversation. Disconnect closes its resident work and releases the Codex writer,
while retaining the selected thread, displayed conversation, project and working
directory. **Connect** reopens that same thread without searching the list.
An idle work closes directly; a running task requires
confirmation because closing interrupts it. The frontend stays connected to the
host: projects, search and Sessions remain available. The unsent prompt and its
attachments are preserved. The closed conversation can be archived or deleted;
selecting it again also opens a new resident work. If the connection fails before
closure is confirmed, TMI reports the uncertainty and enables Connect to reattach;
it does not assume that the host released the writer. Switching threads or closing a
frontend still only detaches its view and leaves resident work running.
The button does not restart the host or other works; while the host is in
maintenance the frontend waits for its authoritative ready state.

**Sessions** shows resident title, project, cwd, state, ownership and pending
requests. Closing Sessions does not stop work. Explicit **Close work** closes
a detached resident work and requires confirmation. For an attached work, use
**Disconnect** in its owning frontend.

Projects containing resident works expand automatically. Idle, working,
waiting and error states use soft colors and text. Pinned is not expanded or
collapsed by this work-state logic. Taskbar text identifies the active thread;
idle omits the former `[I]` prefix.

A tray left-click opens/raises a frontend or reattaches a detached work needing
attention. The tray **Open TMI Lite+** command always opens a new unselected
frontend. Pending-request menu entries and notifications open their exact
owning thread. TMI Host sends Windows notifications only for detached works:
new questions, permissions, and successful work completion when no follow-on
prompt is queued. Working, error and pending-request indicators are unchanged,
even when a frontend is in the foreground.

### Response status

The host tray icon combines independent indicators, so one condition does not
hide another:

- **Green, bottom right:** at least one resident task is Working without a
  response blockage.
- **Red, bottom left:** Codex has reported a response blockage or retry condition.
- **Yellow, top right:** a question, approval or other pending Codex request needs
  user intervention.
- **Red outline:** a local TMI work/process/communication failure, distinct from
  a Codex response problem.

The indicators are drawn on the existing tray icon when its state or DPI
changes. They do not add icons or animations. Different works can keep the
Working, response-warning and pending-request indicators visible together; a
local error does not suppress the other indicators either.

Each frontend's taskbar icon shows the same indicators for its own thread
only. A frontend with an idle thread and no issue or pending request shows the
plain TMI icon. Taskbar flashing and host tray notifications are unchanged.

Taskbar prefixes distinguish **[Model busy]**, **[Capacity unavailable]**,
**[Retrying]**, **[Server blocked]** and **[Codex blocked]** from **[E]** for a local
work failure. An unclassified
Codex response error is not automatically described as a remote-server outage.
Activity and work hints retain the full reported reason, including available
Codex error details; the short caption is only a summary.

Response warnings survive reattaching a frontend through the host's resident
snapshot. They clear when Codex reports a new turn or actual response progress,
not after a guessed delay. TMI does not add a retry loop, disconnect the work or
change Working-time accounting merely because Codex reports such a warning.
While a thread is **Closing**, TMI does not reopen it or retry its resume request
automatically. A dead Codex process or failed output reader is reported as a
local failure; reconnect explicitly after addressing it. Pending requests from
that process are invalidated, and prompts are not replayed.

Use **Exit TMI host** to stop the backend and its Codex processes. Idle exit
does not require confirmation; active work may require it. Shutdown has a
shared five-second deadline. Applications merely observed/controlled by TMI
are not closed. Windows shutdown has been tested.

## 5. Approvals and Questions

Thread approval/question forms belong to the owning frontend, not the host.
If no frontend is attached, a pending native request stays pending; it is not
silently accepted. Tray selection opens the appropriate frontend.

When no sandbox preference has been saved, TMI initializes **Read-only** in both
frontend and Host. An explicitly saved Workspace-write value is not overwritten
by an upgrade. Select valid approval and sandbox choices before sending; a
server-confirmed policy mismatch blocks the prompt rather than changing access
silently. The unsent draft remains available.

Yellow buttons identify approval decisions. Activity distinguishes command,
network, file-change and sandbox permission requests. The thread reviewer
is the setting reported by Codex, not a guarantee of automatic approval.
Check the working directory and requested access. In particular, assigning
a project to a thread started in Documents does not change its working directory.

**Retry outside sandbox** means Codex explicitly reported that a command
failed in the sandbox and is asking to try it again outside that boundary.
Review the command and working directory before deciding. The label does
not grant extra permissions or change your saved settings.

For MCP tool approvals, **Accept** applies once. Depending on the choices
Codex offers, **For session** remembers the approval for this session,
**For this chat** applies to this conversation and **Always allow** saves
a persistent approval. TMI shows a reviewer if supplied by the request.
Empty MCP forms do not need
hand-written JSON. Suggested answers and free text are readable/selectable.
Closing a frontend does not make a decision. Only one correlated response can
be sent; uncertain submissions are not resent automatically.

Conversation Questions can be answered from their window or dismissed when
already answered by an ordinary prompt. Dismissal is session-local. When all
answers have been submitted, the Questions window closes. A question does not
always mean the agent is waiting or that the task must be interrupted.
The frontend's taskbar icon shows the yellow dot whenever **Questions** has
pending items, even if the agent is still working and the green dot is also on.
Press Ctrl+Enter in the Questions window to send the selected or written reply.
The shortcut does not insert a newline; ordinary Enter keeps its normal behavior.

Proposed answers on newly received Questions are also clickable directly in
the conversation. Live answer links begin with **Quick reply ->** to make their
immediate action explicit; that prefix is not included in the submitted answer.
Clicking an answer sends it
immediately; it does not paste over or clear text in the prompt. While sending,
or after the question is answered or dismissed, another click cannot send a
duplicate. **Question** still opens the form for managing several questions or
writing a different reply. An already-open form reflects the inline choice.
Reloading history displays old options as text rather than reactivating replies.
If the message body exactly repeats its structured question titles or formatted
question block, TMI displays that content once. Additional explanatory prose is
preserved. Live completion and historical loading use the same composition.

### Required human approvals (Codex CLI 0.167+)

A managed command policy can require a fresh human decision even when Auto-review
is enabled. A prominent **Your approval is required** header identifies the
request. The exact server-provided command has its own copyable monospace area,
with the supplied working directory shown separately. **Details**, initially
closed, contains request identifiers and the original policy reason. Opening
details does not submit a decision. TMI never unescapes or reinterprets the
command preview for display.

Choose **Accept**, **Decline** or **Cancel**. Accept is not a default Enter action;
there is no session or permanent choice. Closing this request window cancels the request;
closing/detaching the whole frontend does not authorize it.

The host retains pending requests for frontend reattachment. A response remains
**Submitting** until the host accepts its delivery or Codex resolves the request.
Rejected valid pending requests become available again with the reason shown.
If delivery is uncertain, TMI offers no retry: close/reopen the thread to reconcile
the current pending state. Decisions and commands are never automatically resent.

This support is negotiated only with compatible selected CLI versions. It does
not create managed rules or change your saved approval/sandbox choices. These
checkpoints are separate from safety findings and cannot unlock a chat that the
server has terminated.

MCP approval summaries also show the tool name and any available declared
read-only, destructive, idempotent and open-world hints. Yes and No refer to the
tool's declarations, not verified guarantees; missing declarations are omitted.
They do not authorize the tool or change approval persistence.

### Safety findings

When Codex stops a conversation for safety review, **Review findings** appears
in the conversation header. Read both the server's explanation and its proposed
continuation request. Check the acknowledgement and click **Acknowledge and
continue** only if you have checked that the task can safely proceed. TMI sends
the exact server-provided request and does not change permissions or your draft.

If Codex provides no findings or no valid continuation, the command shows a
**Safety notice** and does not allow continuing. A terminated chat is not locally
unblocked. Switching threads, replaced findings, disconnects or a submission
invalidate acknowledgement. There are no automatic retries. Findings are retained
by the resident host work for frontend reopen, not restored as actionable consent
from historical messages.

## 6. Computer Use and permissions

TMI's local `tmi_desktop` MCP tools are independent of the ChatGPT desktop app's
private Computer Use service. They discover windows, read bounded text or PNG
images, launch applications and interact with controls.

Read and control consent are separate. Grant access only to applications/data
you are authorized to use. Permanent grants are scoped to executable paths and
revocable in Computer Use. Codex approval/auto-review settings do not grant
desktop permissions. The explicit global-read switch is off by default,
persists until revoked and grants reads/captures, not input or launch.
TMI windows can be read for debugging but are not agent control targets.

A visible warning precedes authorized content reads/captures and control.
Each monitor gets a click-through pulsing border, 1% of its width and 50%
opacity: **blue for passive reads, red for control**. Red remains priority
through later reads in that control session. The opaque matching banner says
**Codex is using your computer (ESC to interrupt)**. It does not blink, take
focus or appear in the taskbar; it moves away from the pointer and remains
visible for at least two seconds. There is no idle screen capture/animation.

**Physical ESC interrupts the current Computer Use operation**, releases held
synthetic input and returns `user_interrupted` to the agent. It does not
permanently disable Computer Use; a new request is possible. Do not repeat the
interrupted action automatically. Agent-sent Escape to a target is different.
Revoking permissions is separate and does not undo completed actions.

For debugging/minor operations, native mode reads Win32 controls and uses
direct window messages for supported clicks, scroll and text replacement.
TMI does not activate the window or move the physical pointer. Covered controls
can be targeted; minimized/disabled/stale controls remain constrained by Windows.
The target application itself may change focus in its handler.

For application workflows, semantic mode uses UIA elements and actions.
UIA mutations require compatible foreground. Physical mouse/typing/keys/drag
are explicit last alternatives and require a usable foreground. There is no
silent mode fallback, implicit activation or retry after uncertain delivery.
Activation is a separate explicit tool action.

Ask for a relevant window/control rather than a full tree or full desktop.
Discovery can filter title/application; reads can target a named control,
focused element or subtree. Text/output limits and cropped/resized images
bound returned data. Truncation is explicit. Fresh observations identify
targets; the tools do not return native handles. Unsupported actions/capture and
cancelled calls return explicit outcomes.

Password values are excluded from accessible reads, but screenshots may show
confidential data. Text/images returned to Codex may be sent to its AI service
and retained in history. Use these tools only with informed consent. No
hidden-access mode is offered, and warnings are not protection against modified
executables or other software.

`TMIHost.exe --mcp-stdio` instances are adapters, not duplicate tray hosts.
Temporary TMIDesktop workers isolate UIA/capture; they do not own target apps.

### Pick a local window or attach a screen area (Rolling 2.6)

The window icon lets you identify a local window without clicking through to
the application. Press it, then click the target; TMI temporarily hides and
returns with the window reference appended to the prompt draft. When available,
the reference includes the window title, executable, HWND, PID, process start
value, class and screen bounds. `screenPoint` is in physical desktop pixels;
`windowPoint` is relative to the visible window's upper-left corner and is
omitted for a point outside those bounds. Esc cancels. For Desktop tools the
agent still obtains the current `windowId` with `list_windows`; the reference
does not grant permission to operate the window.

Press the adjacent camera icon to capture part of the desktop. Drag the
rectangle over the dimmed preview. A new drag replaces the previous rectangle.
Confirm with the secondary mouse button or press Esc to cancel. The PNG is
kept under `TMI` in the Windows Pictures folder and added to the draft as an
attachment. No prompt is sent and the clipboard is not changed. Review the
selection for confidential information before sending the draft.

### TMI Remote (trusted LAN)

TMI Remote lets the agent read and operate another Windows computer by **IPv4**.
The TMI Host computer still runs the normal x64 application and authenticated
Codex. On each target, only a console EXE and its matching INI are needed; no
Codex, ChatGPT desktop app, OpenAI login, tray app or service is installed there.

**Use only on an operator-controlled trusted LAN.** Remote64 and Remote86
use TLS with mutual authentication after pairing. RemoteXP uses plaintext
without authenticated pairing and requires a directly connected, isolated
IPv4 LAN. Do not expose the Host port to the Internet.

#### Deploy and connect

1. Download the separate **TMI Remote Windows ZIP** from the same stable or
   `rolling-2` release as your Host
   and verify it using its own published SHA-256 file. The normal Win64 bundle
   and its automatic updater do not deploy Remote to another computer.
2. Copy one matching EXE/INI pair to the target: **TMIRemote64** for modern
   x64 Windows, **TMIRemote86** for modern 32-bit Windows, or **TMIRemoteXP**
   for Windows XP. **Upgrading from 2.8 on XP?** The legacy executable changed
   name. Use the XP pair, not the new Remote86. Update Host and Remote together.
3. In the target's INI, replace the loopback default with the actual IPv4 address
   of the computer running **TMI Host**, and select the initial consent scope:

   ```ini
   [Remote]
   HostIP=192.168.1.10
   HostPort=47931
   Permission=RO
   RetryDelayMs=1000
   ```

   This IP is only an example. Remote connects out to this one Host; the agent
   addresses Remote by the **target computer's** IP. Restart Remote after INI
   changes. If required, manually allow inbound TCP port 47931 on the Host;
   TMI never changes firewall rules or router forwarding automatically.
4. Start the Remote console and check for **Configuration load OK**. All four
   settings above are required. Use blank lines or comments beginning with
   `;` in column one. Unknown entries, duplicates or invalid values prevent
   connection; correct the errors listed in the console and restart Remote.
   On XP keep CRLF line endings and no BOM.
5. Ask the agent to use `remote_connect` with the
   target's IPv4 and `RO` or `RW`. The first Remote tool starts the Host listener;
   ordinary local Computer Use does not start a network listener.
6. On the first Remote64/86 connection, compare the code on the Remote
   console with **Pair Remote** in the Host tray's pending requests. Approve
   on both computers only if the codes match. Pairing is separate from
   permission to control the desktop. Peer fingerprints are stored under
   `[RemotePeers]` in the respective INIs. Keep each INI local and writable.
7. At the target, verify the displayed Host IP and scope. Press **Y** to allow
   or **N** to deny. No Enter is required and the key is not echoed. The console
   prints the outcome; a question left in the console history is not proof that
   it is still pending. Each question requires a fresh key press.

`Permission=RO` asks initially for reading. A later `remote_connect` requesting
RW asks for **additional operator consent** on the same task connection; until
accepted no writes are allowed. Refusing preserves working RO access.
`Permission=RW` asks for both modes at the first confirmation, even if the task
starts in RO. Configuration never authorizes access without operator consent.

#### Active scope, release and ESC

During the entire task connection, each Remote monitor has a fixed **azure RO /
red RW** border. Red may also warn of a pending RW request; it is not proof that
the upgrade has already been approved. The border stays on through network
interruptions and does not take focus or add a taskbar button.

The Remote package also shows **Codex is using your computer
(ESC to disconnect)** at the top of every monitor for the same connection
lifetime and with the same azure/red scope. The notice is click-through,
does not activate and disappears with the border when access is released.
It is native WinAPI/GDI, with no graphical framework or runtime library added.
For subsequent updates keep the machine's own settings and pairing information.
Never copy a paired INI to another computer.

**While the border is visible, ESC from any window on the Remote computer
interrupts the current operation, ends the task connection and revokes remembered
authorization.** A subsequent task must ask again. This is different from local
Computer Use's operation-only interruption.

The agent uses `remote_call` with the desktop method/arguments, `remote_status`
to inspect capability/state or retrieve a late result, and `remote_release` to
end the task connection. Task completion also releases it. Normal release hides
the border but retains approved scope **in Remote memory until ESC or restart**;
a later task can reuse that scope without asking again.

After normal release, global ESC is removed so it does not affect other programs.
To revoke the remembered grant while idle, focus the Remote console and press
ESC there. Restarting Remote also clears it. Revocation does not remove a
TLS pairing, undo completed actions or delete earlier observations.

#### Desktop and file operations

The agent can target a native control, set an entire field and request Enter.
Remote verifies the text before queuing Enter once. Queued input is not proof
that the program acted on it. A click can ask Remote to check for a dialog or
menu. If the result is uncertain, check the current state before repeating an
action. Some older programs need focus, or expose only their rendered pixels.

All editions can report directory policy with `file_access`; this does not
grant Windows rights. In this release **RemoteXP** also offers direct directory
listing, UTF-8 text reads and writes, directory creation, and individual file
copy/move. These are not shell commands. For unlisted subdirectories, writes
require an RW grant and explicit user instructions naming the directory and
operation. The optional `[FileAccess]` section supports `DENY`, `RO` (or `R`)
and `RW`. A denied tree stays blocked. Unlisted drive roots are read-only;
the system drive root, Windows tree and system/read-only files stay protected
from writes. These rules apply to the direct file tools, not to programs
operated through the desktop. See the Remote ZIP's README for examples.

#### Window monitor

Use matching Host and Remote builds. On an authorized RO or RW connection,
find the window with `remote_call` / `list_windows` and start `remote_monitor`
with the target IP and returned `windowId`. Select `request`, `interval`, or
`change` mode. Interval and change modes sample at `intervalMs` (1000 by default;
250–60000 supported) while a local reader is connected. In change mode, an
unchanged sample sends nothing. Each frame that is sent is a complete PNG.

The monitor can capture the full client area or a fixed rectangle given by
`cropX`, `cropY`, `cropWidth` and `cropHeight`, all in client pixels. The selected
area must be visible and unobstructed; use a crop above 4 million pixels or when
part of the window is off-screen. The monitor never substitutes a desktop image.

Automatic captures do not take focus. A specific `capture` request may use
`activate: true` to ask Windows to bring the target forward and allow 200 ms for
repaint. This is permitted on an already approved RO lease and does not enable
other input actions. It can fail if Windows refuses foreground activation.

Connect one TCP reader to the loopback address/port returned by `start` within
60 seconds and authenticate with the supplied token. The reader receives PNGs
instead of the frames being included in MCP responses. The Remote ZIP's README
describes the length-prefixed protocol and includes a reader example. `stop`
ends only the monitor. Disconnecting the reader, ending/revoking the Remote
lease or losing the control connection also closes the stream.

#### Recovery, capabilities and limits

Remote retries a lost connection while preserving the task and its visible
indicator. There is no silent session-expiration timer. Stable request IDs and
retained results prevent replaying an action whose reply was lost. After a
timeout, the agent must use `remote_status`, not blindly repeat a click/write.

Optional Host settings in its normal INI are:

```ini
[Remote]
ListenPort=47931
ResponseTimeoutSeconds=30
```

The response deadline controls the agent's wait, not grant lifetime. Normal Host
shutdown tries to release connections within a bounded budget. After a crash or
unreachable Host, the border can remain on intentionally: use ESC on Remote.

Win64 offers native window messages, semantic UIA and PNG capture, subject to
the same Windows/provider limits as local tools. Native operations do not
implicitly activate the target; UIA/physical actions retain their own constraints.
Remote86 and RemoteXP use native controls and GDI capture without UI Automation.
They support explicit window activation and key combinations such as Shift+F6
when the window is in the foreground and the intended control has focus.
Check `remote_status` for supported operations. Remote does not bypass locked
desktops or Windows permissions.

XP VM operator tests passed for RO/RW consent, denied upgrades, grant reuse,
native Unicode writing, full-window PNG, initial azure border and active/idle
ESC behavior. The 2.6 Win32 monitor also delivered two live cropped PNGs of
Quindos-Graphics in RO mode without changing focus. The full area
was refused because part was off-screen. **Physical-LAN outage tests, multiple Remote peers, actual
Remote64 deployment and Windows 2000 execution remain unverified.** Linux is
not included. See the README in the Remote ZIP for deployment details.

## 7. History, files, tokens and Usage

Normal opening loads a bounded recent history, not months of tool output/diffs.
The rolling conversation limit and resume-turn count are configurable. A valid
optional cache does not replace server readiness. The full-history **Full Load**
window is retained, including search, speaker/timestamp data and partial output
when its loading is stopped.
With Codex CLI 0.166, Activity and Full Load use the optional item start/completion
timestamps supplied by the server. Native tool durations take precedence over
elapsed-time calculations. Live Activity can retain observed event times when
server timestamps are absent; missing historical timing remains unknown. TMI
does not invent historical timestamps or per-tool token costs.

With **Use conversation history cache** disabled, persisted history is requested
from Codex, without reading or writing the frontend history cache. The Host's
in-memory live replay is separate and still restores the running turn on reattach.
Reload date/token-baseline lines wait until restoration finishes and are omitted
when the turn is still active; normal completed-task summaries are unchanged.

The live conversation follows new output until manual scrolling/navigation
disables autoscroll. Its red down-arrow, near the lower-right corner, returns
to the end and re-enables it. Down on the final line also resumes following.
Opening/reloading a conversation starts with autoscroll enabled.

**Memory**, next to Full Load, opens a nonmodal, read-only view of the native
Codex memory summary selected by the loaded thread. This is shared, versioned
memory, not the conversation transcript or the context-compaction summary.
Relevant thread events refresh the open view without polling. Lock freezes
automatic updates; Refresh still requests a manual read. Search supports Enter
and previous/next buttons; right-click copies selected text immediately.
If Codex returns no summary, memory use may be disabled or its selected summary
file may be missing, unreadable or blank. Refresh does not generate memory,
and TMI does not enable memory generation or use automatically.
The CLI version displayed beside **Memory** belongs to the executable actually
running the selected work, not the latest installed or available release. An
unknown version is not replaced with a guessed value.

In **Configuration**, **Save images to** chooses the destination for images
generated by Codex in new sessions. Select **Codex home** or **Workspace**.
Workspace uses `generated_images` in the working directory. If write access is
denied, the image is not saved.

In **Configuration > Memories**, **Enable Memories** controls the native feature.
The **Use memories** selector permits or prevents shared-memory use in new Codex
sessions; **Generate memories** is a separate checkbox permitting automatic
background generation from eligible conversations, not a "generate now" command.
**Allow memories from tool-assisted chats** permits conversations that used MCP,
web search or other external context to contribute to memory generation. It does
not enable those tools or change whether existing memories can be used.
Disabling the feature disables these inputs without erasing their selections
or deleting the stored memories. Changes are saved with **Save** to Codex's user
or selected-profile configuration, not TMI's INI. Existing sessions are unchanged.
The current global values are read whenever Configuration opens. If another
frontend or application changes the same config file before Save, TMI reports
the conflict rather than overwriting it: close and reopen Configuration to retry.
These native controls are unavailable while Codex is disconnected; local
preferences and application-update commands remain available.

### Temporary Sample responses (Codex CLI 0.164+)

**Sample** asks a temporary question using the loaded conversation context.
When Codex streams the answer, a temporary preview appears as text arrives.
It requires an idle, persistent main thread with at least one finished,
failed or interrupted turn, and no attachments. The prompt remains editable
while Sample runs, but Append and its keyboard shortcut cannot send it.
On success, only the unchanged submitted prompt is cleared; errors and
cancellation retain it. Activity shows preparation, generation and completion, with an
independent elapsed time. While pending, the green **Cancel Sample** button
cancels only that temporary request. The question, answer and available Sample
token counts appear in the normal conversation view, with its usual copying,
links and local rendering. An unavailable token count is shown as a dash.

The counter below Attach shows the prompt's **UTF-8 bytes, not tokens**.
Codex CLI 0.172.0 or newer does not apply the fixed Sample limit of 4,000 bytes.
With earlier CLI versions, going over 4,000 bytes disables Sample only.
Accented characters and emoji can occupy more than one byte.

The server allows **30 seconds** for a Sample. No tools are executed: an attempted
tool call may yield no text. Sampling still consumes model tokens. Results are
temporary and disappear when the conversation reloads. They are not added to
Codex history, its local history cache, Full Load or the existing conversation/
task counters. Resizing the view preserves them. Cancel addresses only
the Sample, never the main task. A changed source turn or connection invalidates
the result; TMI does not automatically retry it or pause scheduled prompts.

### Native Codex diagnostic ZIP (Codex CLI 0.164+)

Open **Configuration → Export Codex diagnostics…** while connected to Codex.
Explicitly choose whether to include logs and/or the current conversation;
both options start off. These files may contain private information. Choose
a new ZIP file name: an existing file is never overwritten. Codex constructs
the diagnostic archive locally; **nothing is uploaded**. It is not a Thread
Transfer backup. TMI reports the server-returned saved path or the actual error.
If the connection ends before the reply, check the chosen destination before
exporting again: Codex may already have written it.

MCP tools that send progress messages update the current Activity status in
place, without adding a log row for each message. **Retrying** means Codex
reported a recoverable error and intends to retry. A displayed retry count is
not a guarantee that Codex has finished recovering. Response warnings retain
their reason in Activity/status without interrupting a streaming message; see
the response-status indicators above for their distinction from local failures.
TMI does not add its own retry loop.

In MCP, **Details** reads the selected server. Use **All servers** to load
the full catalog for diagnostics. In Activity, a failed Delphi build is
distinct from an error reported by the Bridge or a failed MCP connection.

**Changed Files** remains enabled without sending a prompt, including while
disconnected. When Codex provides edit metadata for loaded turns, the list
can also show historical paths, renames and net line counts. An unknown
count is not zero. Choose **Diff** to request the available edit details for
that file. A file name alone does not guarantee a patch is still available.

Its context menu starts with Diff, then Open; double-click opens
the file normally. Changed Files and compact Activity diff markers open the
same nonmodal diff viewer, scoped to the conversation and ordered by
task/session/day. Opening it selects the latest edit automatically, including
all edits with the same timestamp to the second. Select several diffs with
Ctrl/Shift to view them together. File links support default open, Show in
Explorer and Download; Download remembers its chosen location.
Local PDF links with a page number, such as `manual.pdf#page=42`, open
in the default web browser. Page navigation depends on its PDF viewer.
Ordinary PDF links use the normal Windows file association.
**Preview** opens local `.txt` and `.md` files as selectable, copyable text in TMI.
**Turn Diff**, at the right of Activity, shows the available changes for a
completed turn. It can include both native Codex edits and Delphi IDE Bridge
changes. Historical details load on demand. Blue headers separate the files.
While a download runs, its context-menu command becomes **Cancel download**.
Closing the frontend cancels the transfer within its bounded shutdown; failed
or cancelled transfers preserve an existing destination and remove temporary files.

Relative file links use the environment supplied with the message, including
in history. TMI does not open a non-local environment's file as a local path.
A reference such as `path/to/file.pas:120:8` keeps its line and
optional column separate from the filename. **Referenced file editor** in
Configuration chooses **Windows default (no line jump)**, **Visual Studio Code**,
**BowPad** or **Notepad++**. For a named editor, leave its executable blank to
find an installed copy, or specify the executable manually. This does not
change Windows file associations. Show in Explorer and Download use the real
file path without the position suffix; **Copy link** preserves the reference.

Pascal units (`.pas`, not `.dpr`) take priority in a running Delphi IDE via
the separately installed IDE Bridge. Update the Bridge CLI and IDE package
together to a version that supports `editor.openPascalSource`. TMI does not
start Delphi or change the active project or its membership. If no IDE is
running, normal editor opening applies. An ambiguous IDE or Bridge error is
reported without guessing a target.

Right-click a reply for **Copy reply**. If any conversation text is selected,
right-click copies and clears the selection immediately instead, even if the
click is outside it. Left-clicking the conversation or a link keeps its normal
behavior. Right-clicking does not move the conversation to the text caret.

The optional **Delphi IDE Bridge** reports edits to Changed Files and adds
`[diff]` links in Activity. Large batches can use a separate change manifest.
Unknown line counts remain `?`. Bridge counts sum individual edits, not the
net difference between the first and last revision. Saving a file without
changing it updates its saved/dirty state without counting another edit.

When you reconnect or reopen a thread, TMI can restore Bridge change metadata
independently of the conversation history cache. Select a patch to read it
from the Bridge's own cache. TMI verifies its size and SHA-256 and explains
when it is missing, changed or unavailable. It never reconstructs an old edit
from today's file, repeats a write or sends the patch to the agent for display.

### Reset credits

Context and account limits are native readings. Limits+ keeps additional
buckets in the hint. Reset-credit count/earliest expiry appear only when supplied;
**Token** is visible whenever a usable reset credit is available. It uses the
normal background unless expiry or exhausted limits warrant a warning color.
Click it to confirm manual use, including before the limit is exhausted.
In the last hour the button shows minutes remaining, for example **-54m**.
**In the last minute TMI may spend the credit automatically, without
a confirmation prompt.** A connected frontend rechecks its expiry first.
The host allows one attempt across frontends in that imminent-expiry window.
It rearms after a reported expiry more than an hour away or after a host
restart. No automatic redemption is guaranteed if TMI is offline or Codex
cannot confirm the credit. Automatic outcomes appear in Activity.

### Token counts and context

Turn-end summaries distinguish consumed tokens
from input/output and conversation totals. When reattaching to a running
turn, TMI restores the known starting count independently of the chat
replay. If no valid starting count is available, TMI does not estimate the
task total.

Click a populated **Ctx** bar to see used and remaining tokens and set the
orange and red thresholds by percentage for that usable context capacity.
Blank uses the default (orange at 80%, red disabled); 100% disables that color.

TMI does not enable experimental background compaction. Manual Compact remains
available; no compaction test switch or automatic activation is added here.
The blue unread marker in the thread list is independent of conversation
retention. Acknowledging a result neither removes nor reloads messages.
Normal history and Full Load keep the fast summary view for turns with a final
answer. When a loaded turn has no final answer, TMI additionally pages that
turn's persisted messages, including commentary and partial answers. It keeps
their order and does not retain historical tool/diff payloads from this recovery.
Normal line/turn limits and Full Load's Stop/memory limit remain in effect.
A complete live replay replaces the same turn during reattachment, without
duplicating its messages. Old summary-only caches are invalidated. Text never
persisted before an abrupt process loss cannot be reconstructed by this feature.
**Reload Detail** also reloads recent commentary and available Activity/diffs
within the visible history budget, with separate shades for commentary and
final answers.

**Usage** is an on-demand statistics window, separate from live context/limits:
7-day and 30-day bars, weekday min/mean/max comparisons, and an extended
Monday-first calendar heatmap. Missing days count as zero in weekday averages.
The source date range, selectable start date, navigation arrows and hover
token values support visual analysis. Statistics are not proof of model quality
or exact billing cost.

**Worktime last (1%) / current**, above Refresh and Usage beside Poll, is a local
approximate statistic calculated by the host. Working time is summed across all
resident threads, including detached threads; approval/input waits do not count.
Two threads working for one minute therefore contribute two minutes. Each whole
percentage decrease of the shared main subscription limit records a time sample.
Only native Limits updates received during a local turn or while its subagents
are still active feed this statistic. Idle Polling and explicit account-limit reads update the
Limits indicator only; they do not select a Worktime baseline, create samples
or start quota-reset cycles. The most recently started turn selects the tracked
subscription group; concurrent threads sharing that group still contribute.
A multi-point decrease remains one sample; its time is divided by the number
of percentage points, so every displayed value is an average per 1%. This is not a token
price or billing estimate and does not measure use on other computers or online.

Click the Worktime text to open a nonmodal graph, created only on request.
Current, Past and All select the retained quota-reset cycles. The last 200
observed decreases are retained across cycles, one row per sample, newest first.
Measured zero time remains a real observation. Older per-point data is retained
as one-point samples when the saved format is upgraded.
The host identifies a cycle by the quota group, window and next reset time,
allowing for estimates that differ by less than two minutes. It checks the
current cycle first, then earlier cycles. A late decrease updates the matching
cycle in Past, not the live indicator. Stale increases are ignored.
A later reset can start a new cycle even if the remaining percentage is the
same or lower. A moving deadline at 100% alone is not a reset.
A task or subagent still active across a reset can keep the earlier cycle
open. The main window shows only the latest cycle. Each thread contributes
only newly elapsed Working time and waits do not count.
After restart the host restores the known limit identity from saved statistics.
If an update omits unchanged metadata, only already-known identity/window
metadata is reused; a new usage percentage is still required.
When a cycle closes, pending time is added undivided to its last measured
point. If that point belonged to a multi-point drop, only the last point
changes. A period with time but no measured drop can occupy an unused slot;
it never displaces a measured step. Empty closed periods are removed.
The current cycle and earlier cycles are saved by the host in the shared Windows
registry, separately from UI preferences. Existing Usage and token counters
remain unchanged. Click the Worktime text again to read a fresh graph snapshot.

For troubleshooting, enable **Diagnostics** from the host tray.
It starts off and clears its 128-event in-memory buffer when disabled. Ask the
agent to call `tmi_desktop.diagnostics_read` with category `worktime` and, if
needed, a `limit` (default 20, maximum 64). The tool only reads the calling
authenticated work's records and does not require Computer Use consent. No
diagnostic file is written; returned records can enter the agent's context.

## 8. Optional graphics

Unicode formula text works without a renderer. Graphical LaTeX requires the
external renderer in [MicroTeX Setup](MICROTEX_SETUP.md); MicroTeX binaries/fonts
are not distributed. Once available, completed formula blocks render locally.
Open formula opens the cached image with fit/original size, zoom and Copy image.
The image viewer uses the same clipboard action. Full Load remains text-only.

Reloading a conversation automatically renders only its newest 3 graphic
occurrences in total (available LaTeX, Mermaid and Visualize). Older graphics
stay textual and can be opened on request, without starting their renderers
during loading. Resize keeps this selection, even for repeated identical
diagrams. New live messages retain normal automatic previews.

Change **Graphic previews at reload** in Configuration, or set
`HistoryGraphicPreviewLimit` under `[Conversation]` in the local INI. The default
is 3; 0 disables automatic graphics on reload. Changes apply at the next reload.

A completed Visualize reference opens an interactive HTML view directly in the
conversation. Its buttons, tabs, tooltips and expandable source receipts work
in place; the conversation reserves space and adjusts it when content expands
or collapses. Repeated occurrences keep independent widget state. Views outside
the conversation viewport are suspended and resume with their state when shown
again; there is no background refresh timer.

Click **Open visualization** for the separate nonmodal viewer, with zoom,
**Reload** and **Copy image**. Older deferred graphics can be opened inline on
request. Closing the separate viewer does not rebuild history. Widget state is
memory-only. Views share the WebView profile and browser process rather than
launching a separate full desktop client for each view.

Visualize requires the separately installed Microsoft Edge WebView2 Runtime
and the supplied loader/assets. Its UTF-8 fragment must exist locally and be
at most 1 MB. Missing dependencies are reported on use; the browser initializes
only when there is graphic content to render, including retained rolling history.

Widgets run in an opaque-origin sandbox. Native objects/commands, arbitrary
navigation, downloads, browser permissions, arbitrary file resources and
fetch/XHR are blocked. Allowed static CDN resources may make HTTPS requests.
Follow-ups ask before replacing a draft and never submit it automatically.
Basic styles/icons/tabs/tooltips/state/follow-up APIs are supported. The next
local update adds arrow/Home/End tab navigation, previous/next and named variant
selection for carousels, and mouse/keyboard/touch tooltips that disappear when
their target is hidden or removed. These controls are event-driven, with no
autoplay or refresh timer. Existing inline sizing and offscreen suspension remain
active. Host-only
Tweak/calendar and generic MCP Apps are not included.

Completed assistant code blocks marked `mermaid` render automatically as inline
diagrams. Incomplete streaming blocks and ordinary code examples remain text.
Inline diagrams include local zoom/reset controls, drag-to-pan, Ctrl+wheel zoom
and double-click reset. **Open diagram** opens the separate viewer for zoom,
scrolling and Copy image. Conversation resize repositions the live diagram,
while Full Load keeps the original source text.
If rendering fails, the fenced source remains visible with an explanatory link.

Mermaid uses the supplied local library and adapter, plus WebView2. It does not
contact an online renderer or load CDN resources. Diagrams run in strict mode
without native commands, network access or graph click actions. Source is
limited to 50,000 characters and 500 edges, with a 15-second automatic rendering
deadline. See [Third-Party Notices](THIRD_PARTY_NOTICES.md) for component licenses.

## 9. Preferences, maintenance and updates

UI preferences are local in `TMILitePlus.ini`: rolling/activity/resume limits,
cache, conversation colors, update channel/schedule, polling, last selection,
download destination and EULA acceptance. Defaults initialize first; missing
INI entries use their documented defaults, while read errors are reported.
Configuration separates conversation/interface preferences from application
updates and their commands. Descriptive selectors control cached-history use
and whether to hide the thread list after selection. It also exposes the graphic
preview limit at reload, alongside the rolling-line, activity-row and resume-turn
limits, color presets and update-channel/check-frequency selectors.

**Auto switch at host startup** selects Enabled/Disabled for the next host start.
The host saves this choice as `[Host] AutoSwitchEnabled` in `TMIHost.ini`
beside `TMIHost.exe`; an absent setting means Disabled. This preference does not
change the running host toggle immediately, and a frontend restart does not
reset that global toggle.

The host writes common defaults in `HKCU\Software\TMILitePlus`, including
Codex path and common permission defaults. Frontends submit changes rather than
rewriting stale values. Model/reasoning and native thread metadata remain
Codex-owned, not duplicated common defaults.

**Browser Tools** uses the optional TMI Browser extension for Chrome. See the
[Browser Tools setup](BROWSER_TOOLS.md). Share the current tab from the extension
after opening the thread. It retains the same tab for later prompts.
This does not change the ChatGPT desktop app or Codex's global configuration.
TMI Computer Use (`tmi_desktop`), HTML/Mermaid and LaTeX viewers are unaffected.

The Browser Tools button is green when the current thread has a shared tab.
It opens the associations, instructions and manual diagnostics. Release one
or all tabs without closing the browser or reconnecting a thread.
The extension does not use Node or Playwright at runtime.

For supported Codex startup, TMI disables the automatic marketplace recommendation
prefetch. This is separate from browser tab sharing.

The host owns Codex detection and startup/six-hour version checks, even without
a frontend. Frontends use its shared cached status; Recheck requests a fresh
check. **CLI Setup** asks the host to open on-demand `TMIMaintenance.exe`.
The host resolves the configured/current standalone executable and performs a
bounded local version probe before publishing local availability. An unknown
version does not block app-server startup. Historical release directories are
not searched or launched. Version/help probes (3 seconds each, including output reads), GitHub checks
(5-second connection / 8-second response timeouts), and the once-per-host
startup-configuration inspection (15 seconds) are advisory background operations.
Their failure does not keep the service offline: the actual app-server launch
and initialization report any operational/configuration error on the connection.
Ordinary reconnects and additional frontends do not repeat startup inspection.
Earlier CLI versions explicitly report this inspection capability unavailable.
In **CLI Setup**, **Codex version to use** lists installed standalone packages.
Selecting an older version validates only that executable and saves it for TMI;
it does not uninstall newer packages or change the system `codex` command.
Maintenance already owns the disconnected-server state, so the selected version
is used when the window closes. A successful install/update automatically selects
the updated current installation, even if an older version was selected before.
The Update button and CLI Setup update highlight compare the latest available
release with the newest installed version, not the selected runtime version.
Selecting an older installed CLI therefore does not advertise an update that is
already installed. Version-check details distinguish the selected CLI, newest
installed CLI, and latest available release.
Install and Update both use the official installer with the exact version shown
from the official release channel, rather than resolving a changing `latest`
target during installation. The installed executable must match that captured
version before TMI changes the selection or removes older packages.

### Check the global Codex configuration

An orange **CLI Setup** button can indicate a configuration warning as well
as an update. Hover over the button for details. In **CLI Setup**, first
choose **Codex version to use**, then click **Check configuration**.
The window identifies the selected version and the global `config.toml` file.
It checks a temporary copy with that executable, not the newest available CLI.
Warnings from the last connection are separate: they may concern a project
file or command-line setting. This window does not edit either of those.

1. **Existing settings** shows individual settings, their TOML values and
   status. Select a row to read or copy its full value in **Selected value**.
   Recognized credential fields are masked. The list is not a full text
   editor: it does not offer multiline values or nested tables for removal.
2. **Go to obsolete** jumps to a removed, deprecated or renamed setting.
   The first is selected automatically. Use **Remove** to propose deleting
   that setting, or **Use …** to rename a known equivalent while keeping its
   value. An existing replacement is never overwritten. **Not listed** is
   not proof that a key is obsolete.
3. Under **New setting**, choose an available feature or enter a key such as
   `memories.use_memories`. Enter a TOML value (for example `false`, a number
   or a quoted string), then select **Add**.
4. Review **Proposed changes**. TMI checks each draft. Only **Apply…** and
   confirmation write an accepted draft. **Reload and reset** discards the
   proposals and rereads the file. If another program has changed the file,
   review it again before applying your changes.

**Help** follows the selected row or new key. It shows the description,
type, allowed values, limits and default when the selected CLI's schema
provides them. Some keys have only a type or no help. On first use per version,
TMI requests the public schema from the corresponding OpenAI Codex GitHub tag
and caches it in `%LOCALAPPDATA%\TMILitePlus\ConfigHelp` for offline use.
It does not upload your TOML. An unavailable schema does not prevent local
validation. **Online reference** opens the current
[Codex configuration guide](https://learn.chatgpt.com/docs/config-file/config-reference),
which may differ from an older CLI.

### CLI diagnostics and retained versions

**Network diagnostics** is available for the selected Codex CLI 0.166.0 or later.
It runs only when clicked, using `doctor --network-only --no-color --ascii` and
streaming its output into CLI Setup's existing output area. It checks network
connectivity, not databases or MCP servers, and stops after a 60-second timeout.
Other CLI operations are disabled while it runs. It does not install anything,
change the selected CLI, save retention preferences or start an AI turn.

**Keep previous minor versions** defaults to 1; for example, `0.164.x` counts as
one series, with its installed patches kept together. **Minimum install age
(days)** defaults to 7. Automatic cleanup runs after a successful update and
keeps the active minor series, the requested previous series and any packages
younger than the minimum. Zero disables the corresponding count or age rule.
Age is measured from the local package directory's creation time.

**Clean up versions** runs a manual cleanup without those count or age rules.
It keeps the active CLI, the immediately preceding installed version and all
newer versions. Both modes also protect the installer target. Cleanup needs no
GitHub lookup, does not stop running processes and leaves conversations and
configuration untouched.
Retention preferences live in the local INI under `[CodexCLI]`:
`KeepPreviousMinorVersions` and `MinimumReleaseAgeDays`. Saving them does not
overwrite another frontend's UI/session preferences. The selected executable
remains a shared Windows-registry setting, like the existing CLI path.
While Maintenance is open, idle catalog/work processes are disconnected and
frontend drafts remain intact. After closing it, the host restores only thread
sessions currently attached to frontends, without replaying prompts. Detached
idle work and catalog connections remain suspended until actually requested.
Each restoration concludes success/error with a bounded wait; one failed
thread does not leave other threads offline. Working/opening/waiting work
prevents maintenance. A failed selected connection can be retried with Connect.

Maintenance can also run alone, without host/frontend. It enforces a single
maintenance window and refuses unsafe connected-operation conditions. Internal
Thread Transfer is not part of the normal public UI.

**Release** checks stable 2.x builds only (`stable-2`). **Rolling** checks
both stable and rolling 2.x builds (`stable-2` and `rolling-2`), at the
Rolling check frequency. TMI offers only the newest eligible bundle when its
build number is higher than the installed one. A missing rolling build does
not prevent a stable update. Checks run in the background; installation still
requires confirmation. The legacy 1.x updater remains separate. The
[stable 2.11 release](https://github.com/SbiriJJ/tmi-lite-plus/releases/tag/v2.11)
provides the full bundle for initial installation.

Downloaded 2.x bundles stage the four
matching executables, supplied runtime assets and documentation together.
They are not packages for the 1.x updater. Personal INI settings are never
overwritten. For local 2.x updates, place matching
staged files in `update\\`: newer numeric Windows file versions are required
for binaries, changed data/docs are compared by content. Personal INI settings
are not replaced. Restart and Update is coordinated with the host and refuses
active work/requests or running maintenance; idle frontends are allowed.
The updater restores each frontend's window and reconnects its attached thread
once the Host is ready. Empty windows stay empty. Only updates started from a
build that supports this feature restore the windows.

Never copy a lone incompatible binary over a running bundle. Keep backups.
Do not use TMI Lite+ and the **ChatGPT desktop app on the same project at the
same time**; TMI provides no cross-client coordination.
