# TMI Lite+ Privacy Notice

Version 2.10  
Last updated: 23 December 2026

## Summary

TMI Lite+ is a local Windows desktop client. It does not operate a TMI Lite+
cloud service, advertising system, analytics service, user-account service, or
developer telemetry endpoint.

TMI Lite+ starts and communicates with a separately installed Codex CLI
`app-server`. Prompts, conversation data, selected file references, approvals,
tool interactions, and agent events are therefore processed by Codex CLI and,
where applicable, OpenAI services under the User’s Codex/OpenAI account and
their applicable terms and privacy policies.

## Data stored locally by TMI Lite+

Depending on use, TMI Lite+ stores:

- UI preferences and the last selected project/thread in the INI file beside
  the executable;
- common Codex-related settings in
  `HKEY_CURRENT_USER\Software\TMILitePlus`;
- the accepted EULA version and SHA-256 fingerprint in the local INI file;
- the latest session diagnostic information in
  `TMILitePlus.startup.log`;
- a bounded local rolling-history cache when that preference is enabled;
- working-directory overrides;
- one UTF-8 Markdown file per local note in each selected working directory's
  `.tmi-notes` folder, including priority/completed metadata;
- local CLI retention preferences in the INI; the selected CLI executable is a
  shared registry setting, not a separate installation-date ledger;
- permanent desktop read/control grants, keyed by executable path, in
  `HKCU\Software\TMILitePlus\DesktopAccess` and its `Control` subkey;
- the explicit revocable global-read setting (`ReadAllWindows`) in DesktopAccess;
- host-owned Worktime measurements and quota-reset metadata in the current
  user's TMI registry settings;
- scheduled prompt text, target thread/project and directory, timing rules,
  enabled state, delivery state and bounded execution logs in
  `%LOCALAPPDATA%\TMILitePlus\schedules.json`;
- user-selected downloaded files at paths chosen by the User.

The session log is overwritten when the first TMI Lite+ instance starts.
Additional concurrently running instances append synchronized entries to that
same current-session log.

TMI also offers optional host **Diagnostics**, separate from the session
log. It is off at startup. When enabled, a 128-event buffer holds Worktime quota
observations and accounting decisions in RAM only. Disabling diagnostics clears
the buffer. It contains no prompt or reply text, credentials, file contents or
raw Codex messages. The read-only `tmi_desktop.diagnostics_read` tool exposes
only the authenticated calling work's records. As with other tool results,
records returned to an agent can enter its context and be processed by the
configured provider.

Pending asynchronous questions and unsent reply drafts are held in application
memory for the current session. Unsent drafts are not written to the INI file.
When the User sends a reply, it is forwarded to Codex CLI as conversation input.
Questions included in conversation history may also be present in TMI Lite+'s
local rolling-history cache and in Codex CLI's own persisted history.

Local notes may be edited from another frontend or external editor. TMI checks
for an external change before replacing a note. Notes are not automatically
sent to the agent; **<Prompt** appends their text to the prompt, and normal
prompt submission then sends it to Codex.

## Resident backend and local desktop tools

CLI Setup runs in the on-demand TMIMaintenance application. It uses the same
local settings and, when the host is running, its secured local connection.
Maintenance can also run alone; it introduces no separate account, telemetry
or remote service.

The local TMIHost backend uses secured named pipes for the current Windows
user/session. Ordinary local use does not start a Remote TCP listener; the
optional Remote tools start the configured listener on demand. It keeps live work metadata,
pending native Codex requests and a bounded event replay in memory. These
remain available while the host runs, even after a frontend closes. Unsent
request reply drafts are not written to local preferences.

Local schedules can continue while the host is running with no frontend open.
At activation their prompt and selected target/settings are sent to Codex CLI.
They are local host schedules, not a TMI cloud service or ChatGPT cloud Work.

TMI's tmi_desktop tools can enumerate windows and, after separate read/control
consent, read accessible text, capture a screenshot, launch an executable and
send supported control/window messages or keyboard/mouse input. Text and PNG
observations are returned to Codex;
they can subsequently be sent to the configured AI service and retained in
Codex history. Native password values are excluded from accessible-text reads,
but a screenshot may still contain confidential information visible on screen.

Window identities, snapshots and temporary work consent are kept in host
memory, not a new TMI screenshot archive. Permanent app grants are stored in
the registry and can be revoked through Computer Use. Authorized content reads,
captures and control require an on-screen warning; no hidden-access mode is
provided. Use these capabilities only with informed consent. A warning is not
a guarantee against third-party modifications to the software. Revocation does not
delete previous tool responses or undo actions. Physical ESC interrupts
Computer Use while active. Exit TMI host from the tray to end owned resident
work; applications that were opened or controlled are not terminated merely
because the host exits.

## Optional TMI Remote

TMI Remote connects a second computer to a configured TMI Host by IPv4 and TCP
(default Host port 47931). The remote console displays the Host address and
requests operator consent for RO or RW. `Permission=RO` permits a separately
approved later RW upgrade; `Permission=RW` asks for both scopes initially.
The INI contains the Host address, port, initial consent scope and retry delay,
not an AI account or password.

**TMIRemote64 and TMIRemote86** use TLS with a pairing code to compare on
the Host and the target. Windows stores local identity keys. Each endpoint
remembers its peer's fingerprint by IP in `[RemotePeers]`. These records
persist across restarts and are separate from the operator's RO/RW consent.

**TMIRemoteXP** is restricted to a directly connected trusted IPv4 LAN.
Its traffic is unencrypted. IP checks are not cryptographic authentication.
Window metadata, text, PNG screenshots, action arguments and responses, and
any file paths or contents transferred by the XP file tools travel in plaintext.
Use all editions only on an operator-controlled trusted LAN; never expose
the port to the Internet. Remote observations and file data returned to the
agent may also reach the configured AI provider and remain in Codex history.

The optional window monitor sends complete PNGs to one token-authenticated TCP
reader on the Host computer, through a listener bound only to loopback. It uses
a separate Remote connection to the same trusted-LAN Host port. Monitor frames
are not included in the MCP tool response or recorded by TMI; a reader may save
or forward frames independently. Keep the temporary reader token private.

The Remote console retains approval in memory until it restarts or the operator
revokes it with ESC. Normal task release ends access/borders but retains that
grant. A fixed azure/red indicator stays on during an active task connection,
including communication outages. ESC from any window then revokes access;
after release, ESC is intercepted only in the focused Remote console.

Stable request identities, outstanding results and revocation state are retained
in runtime memory to recover a lost reply without repeating uncertain input.
A network timeout does not silently expire the session. Remote does not create
a separate screenshot/history archive or install a background service. Revoking
or deleting Remote does not erase data already returned to the agent/provider.
The operator configures firewall access; TMI does not change firewall rules.

## Data handled by Codex CLI and other tools

Codex CLI controls authentication, conversation persistence, OpenAI requests,
model use, tools, commands, MCP servers, and its own logs or local storage.
TMI Lite+ displays and forwards protocol data but does not replace Codex CLI’s
terms or privacy behavior.

The optional Memory viewer reads Codex's existing shared memory summary.
Memories and their source artifacts remain Codex-managed data, separate from
TMI's conversation cache. The native Memories controls change Codex's user or
selected-profile configuration only after the User saves them; they do not
expose the full active model context or generate a summary on Refresh.

A requested Codex diagnostic ZIP can contain configuration, logs or conversation
data according to the explicit choices shown before export. It is written to a
new local destination. TMI does not upload the ZIP automatically.

For compatible Delphi IDE Bridge operations, TMI stores a local change index in
`%LOCALAPPDATA%\TMILitePlus\BridgeChanges`, independent of the conversation
history cache. It may contain thread, turn, tool call and change identifiers,
timestamps, file paths, revisions, operation and save status, line counts,
and patch references with sizes, SHA-256 hashes or unavailability reasons.
It does not store source files, patch text, tool arguments or full MCP replies
in this index.

The Bridge maintains its own patch files and batch manifests. TMI validates
the selected patch and displays it locally without sending it to the agent.
To clear TMI's index, close TMI including the Host and remove the BridgeChanges
directory. Reopening stored conversations can recreate entries from available
Bridge reports. Clearing the index does not delete the Bridge's own files.

Commands, MCP servers, network tools, browser tools, package managers, and
other processes started through Codex CLI may independently read, transmit, or
store data according to their configuration. The User must review those tools
before approving them.

The optional Chrome extension communicates with TMI Host through a local
native connector. Tab titles, origins, authorized search results and content
requested from a shared tab can enter the Codex conversation. Actions can
submit data to the website using the user's existing browser session.
Review the selected thread, shared tab and search permissions before use.

## Network activity initiated by TMI Lite+

TMI Lite+ may initiate network activity when:

- the Codex CLI maintenance feature checks package/version information or
  performs an installation/update selected by the User;
- the User chooses Download for an HTTP or HTTPS transcript link;
- the optional Remote console connects/reconnects to its configured Host, or
  Host handles an explicitly requested Remote connection and tool call;
- a Visualize fragment is rendered for an inline preview or opened by the User,
  and its static scripts, styles, images or fonts use allowed external CDNs;
- opening **CLI Setup > Check configuration** for a CLI version without a
  cached schema requests that version's public configuration schema from
  GitHub. The request identifies the CLI version, not the contents of your
  configuration. The schema is kept in `%LOCALAPPDATA%\TMILitePlus\ConfigHelp`
  until removed. Selecting a key performs a local lookup. **Online reference**
  opens the current public documentation in your default browser;
- scheduled or manual Release/Rolling checks contact the public GitHub
  repository and download an available application update.

Application update checks send standard HTTPS request information (including
IP address and an application/version User-Agent) to GitHub and its download
infrastructure. They do not send conversation text, project paths or prompts.
The selected channel, frequency and last-check timestamps are stored in the
local INI. Packages are verified and staged in `update`; personal INI settings
are not replaced. The 2.x Release/Rolling endpoints (`stable-2`/`rolling-2`)
are separate from legacy 1.x Latest/`rolling`. A 2.x package includes matching
executables, supplied runtime assets and documentation. Local staged executable
checks remain supported.

Visualize fragments are read and executed locally in WebView2 for automatic
inline previews or when opened by the User. History previews are limited to
the configured newest graphic occurrences (default 3 across all formats;
0 disables automatic history previews). New live messages retain automatic
previews. Approved static CDNs can receive ordinary HTTPS request information,
including the requested resource URL and IP address. Fragment authors control resource
URLs; review untrusted content before opening it. No native commands, browser
permissions, arbitrary file resources or fetch/XHR are granted to a widget.
WebView2 browser cache/profile data is stored under
%LOCALAPPDATA%\TMILitePlus\Visualization. Preview bitmaps and widget state are
held in frontend memory only. Mermaid uses its supplied local runtime without
network access; optional LaTeX rendering is local too. Copy image writes the
Windows clipboard; a follow-up changes the prompt only after confirmation and
is not submitted.

## Personal and confidential data

Do not place personal, confidential, regulated, or third-party data in prompts,
working directories, attached files, logs, or tools unless authorized and
appropriate for the configured Codex/OpenAI account and every involved service.

Startup logs may contain paths, thread identifiers, titles, operational errors,
or conversation-related metadata. Protect them as you would protect the
underlying development project.

## Retention and deletion

TMI Lite+ does not control the retention of conversations or account data
managed by Codex CLI or OpenAI.

To remove TMI Lite+ local preferences, close all TMI Lite+ frontend instances, exit TMI host from the tray, and
remove the local INI file and the
`HKEY_CURRENT_USER\Software\TMILitePlus` registry key. Remove downloads and
logs separately if required. Remove any local rolling-history cache files and
the WebView2 profile at %LOCALAPPDATA%\TMILitePlus\Visualization separately
when removing the corresponding local data. This does not delete Codex/OpenAI
conversation history or previous tool responses.

Delete schedules in their editor, or remove
`%LOCALAPPDATA%\TMILitePlus\schedules.json` after exiting the host to remove
all locally saved schedules and their logs. Removing Worktime registry data
does not change native Codex/account statistics.

To stop Remote and clear its in-memory approvals, exit its console. While a task
connection is active, ESC from any window ends/revokes it; while idle, focus the
console and press ESC to clear remembered approval. This does not remove
pairing records. Removing the target INI does not clear the Host's peer
fingerprint or delete the Windows identity keys. This does not undo remote actions
or delete Codex/provider history.

## Changes

This notice may be updated when TMI Lite+ storage, networking, or public
update behavior changes. A change to the EULA version or text causes the
disclaimer to be displayed again.
