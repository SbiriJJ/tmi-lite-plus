# TMI Browser for Chrome

TMI Lite+ 2.10 — 23 December 2026

TMI Browser connects the agent to tabs you explicitly share in your existing
Chrome profile. It uses Chrome's public extension APIs and a local Windows
connector. No Playwright, Node.js, server port, or changes to Codex's
configuration are needed.

## Install the optional Chrome add-on

1. Install TMI Lite+ 2.10. From the [same release](https://github.com/SbiriJJ/tmi-lite-plus/releases/tag/v2.10),
   download `TMIBrowserTools-2.10.9853.24730-Win64.zip`, verify its SHA-256
   and extract it into the application directory, next to `TMIHost.exe`.
   Keep the subdirectories intact. This add-on is updated manually.
2. In Chrome, open `chrome://extensions`, enable **Developer mode**, choose
   **Load unpacked**, and select the `extension\chrome` directory. Keep its
   manifest key unchanged; it identifies the extension to the Windows connector.
3. In PowerShell, run `tools\Register-TMIBrowserChrome.ps1 -Connector <absolute path to TMIBrowserLink.exe>`
   as the Windows user who runs Chrome and TMI Host. Skip `-Connector` if the
   executable is already beside TMIHost.exe in the application directory.
   This registers a Chrome native host for this user only.

## Use with a thread

1. Open a thread in TMI. There is no browser toggle to enable and no thread
   restart is needed.
2. In Chrome, switch to the web page and open the TMI Browser extension.
   Choose the thread by title and share the current tab. In TMI, hover over
   **Browser Tools** to see the title and origin of that tab.
3. Use the same tab in subsequent prompts. Changing the active tab in Chrome
   does not change the assignment. Closing the shared tab or navigating to a
   different origin ends the assignment.

The **Browser Tools** button turns green when the current thread has a tab.
Click it for instructions, manual diagnostics and the list of shared tabs.
You can release one association or all of them without closing Chrome or
reconnecting any thread. Diagnostics runs only when you press its button.

The extension can search the shared tab by default. Its search-grant controls
let you authorize the current site or all ordinary web sites for search.
Search stays in the shared tab's Chrome window. A search match does not grant
permission to read arbitrary fields or operate on the matching page. To do so,
share that tab explicitly. A partial result indicates how many eligible tabs
could not be inspected; restricted browser pages are not readable by TMI.

## Commands available to the agent

- `browser_find_pages` — search tab titles/domains or authorized page content.
  Ask for only the count if a list is unnecessary.
- `browser_find` — locate visible elements by label, role or text.
- `browser_read` — request a field or a limited excerpt from the shared tab.
- `browser_act` — perform ordered steps (click, fill, select and submit).
  Supply `expect: { "text": "Order saved" }` if the task needs confirmation
  from the page. An uncertain submit is not retried. No full page is returned
  after the operation.

Chrome is the first supported target. Edge, Opera and Waterfox still require
browser-specific installation and testing. To disconnect entirely, release
the shared tabs or disable the extension in Chrome.
