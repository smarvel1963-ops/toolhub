# Tool Hub
Save path: C:/MarvelApps/toolhub/README.md

Live (once pushed): https://smarvel1963-ops.github.io/toolhub/ - a Marvel Corp Hub, built 12/21/2026 from Scott's ChatGPT design package (23 pages,
19 screens + phone layouts: C:/MarvelApps/docs/new_apps/from_scott_2026-12-21/tool_hub/). His package was the go-ahead to build. The look is his own
design: a charcoal menu, red buttons and soft red cards. The app is "Tool Hub".

This repo is Tool Hub's OWN shell: index.html, manifest.json, icons, sw.js and privacy.html. The app itself is the shared Hub engine in the Day Hub repo, run
with window.DH_MODE = "tool" plus tool.js (records, rules, actions), toolpages.js (every page) and tooltiles.css (the look, loaded only here).

- Every record, photo, receipt and manual stays on the phone in IndexedDB (toolhub.vault: "rec" + "files"). Never in S, so never in the Drive backup or the Google Sheet. Erase empties it.
- Only the person's own entries; a new phone shows "add your first tool" boxes. None of the design's sample tools or numbers.
- Values are the person's own entered prices, always labeled "entered value". The app never looks up or makes up a price. Wish list prices are typed by the person.
- No real tool brands in the app's own words or pictures. The Overview picture is drawn in toolpages.js; the person can use their own workshop photo.
- Locations are what the person recorded, never GPS. Kit readiness comes from recorded condition and loans; it is not a safety inspection.
- Borrowed & Loaned sends nothing: Remind opens a text or an email on the phone for the person to send.
- Warranties: the person's own dates and papers; the app never says what a warranty covers ("check with the maker").
- Business Mode is tracking only (member references, check-out, job kits, reports): no payroll, tax or accounting; invites nobody, grants nothing.
- The AI helper gets ONLY the one tool or kit the person taps to send (shown first). Photos and files never.
- No prices, trials or "Pro" words (Scott's call).
- Icons: made by C:/MarvelApps/docs/new_apps/tool_hub/make_tool_folder.py.
- Release order: push THIS repo first (and turn on GitHub Pages), then the Day Hub repo; then go_live_lists.py (docs/new_apps/tool_hub) puts it on every list of our apps.
- Tests: the Day Hub repo (python tests/test_tool.py); checklist: python C:/MarvelApps/docs/new_apps/tool_hub/check_tool.py.
