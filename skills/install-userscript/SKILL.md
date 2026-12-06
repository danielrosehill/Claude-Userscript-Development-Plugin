---
name: install-userscript
description: Install (or update) any userscript into the user's Tampermonkey or Violentmonkey in Chrome by driving the browser, from a raw .user.js URL or a local file, then prove it's running on a matching page. Use for "install this userscript", "copy it into Tampermonkey", "add the script to Tampermonkey", "is the script installed", "update the userscript".
---

# Install a userscript into Tampermonkey

Generic version of the procedure proven in `aliexpress-shopper:il-install-userscripts` (2026-10-26).
Browser: Claude in Chrome, the user's own Chrome (where their Tampermonkey lives). Open your own tabs.

## Inputs

- `source`: a raw URL ending `.user.js` (best: Tampermonkey can then auto-update), or a local file path.
  If it's local only and the repo is public, run `publish-userscript` first (sets `@updateURL`/`@downloadURL`) and use the raw URL.
- `test_page`: a URL the script's `@match` covers, used for the proof step. Default: the first `@match` with the `*` filled in sensibly.
- How to detect that it's running: the script's console log prefix, a DOM stamp/attribute, or a page element. Read the script and pick one. If it has none, suggest adding a `console.log('[name] active')` line.

## Procedure

1. **Manager present?** Open `chrome://extensions` in a new tab. Look for Tampermonkey (stable
   `dhdgffkkebhmkfjojejmpbldmpobfkfo`, BETA `gcalenpjmijncebpfijmoaglllgpjagf`) or Violentmonkey. If there's none, link
   https://www.tampermonkey.net/ and stop. Installing an extension is the user's call.
2. **Expected version:** `curl -s <url> | grep -m1 '@version'` (raw.githubusercontent.com caches for ~5 min after a push).
3. **Install from URL:** open the raw URL in a new tab. Tampermonkey intercepts `.user.js` and shows its install page
   (name, version, `@match`). Check the name and version, then `find "Install button"` and click it by ref.
   An already-installed script shows **Reinstall/Update**: click that only if the version is newer.
   If Chrome blocks scripting the extension page, ask the user to click Install and wait.
4. **Local file, no URL:** Tampermonkey Dashboard → `+` (new script) → replace the editor content with the file → Save (Ctrl+S).
   Pasting into the editor through the agent is unreliable; if it fails, ask the user to paste it, and give them the path.
5. **Prove it:** open or reload `test_page`, wait ~4 s, then check the detection signal (`read_console_messages` with
   the prefix as the pattern, or read the DOM stamp). The install page closing is not proof.
6. **Report:** script, version, manager, ✓ running (signal seen) / ✗ not seen (why), and whether auto-update is wired (`@updateURL`).

## Notes

- **Observed 2026-12-06 (Tampermonkey BETA, Chrome on Linux):** the agent can open the install page, but can't read, screenshot or click it
  (`chrome-extension://…/ask.html` is off-limits to Claude in Chrome). So the user clicks Install. If the user picks "process with Chrome",
  the tab shows the raw code (`#bypass=true`) and re-opening the URL doesn't bring the install page back. Fallback: put the raw URL on the
  clipboard (`wl-copy` on Wayland), and the user goes to Dashboard → Utilities → Import from URL. The user also had to reload the extension
  (Chrome's user-scripts permission) before scripts ran. Proof that worked: `read_console_messages` pattern `<prefix>` on a matching page after a reload.

- Never trigger browser dialogs. If the script's page is a signed-in session (bank, health fund), only read it in the proof step.
- Scripts that run on sensitive sites should be the user's own or reviewed: read the source before installing, and say in one line what it does.
