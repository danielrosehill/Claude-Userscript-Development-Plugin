# User Scripts

Develop, test, install and publish browser user scripts from inside Claude Code. Tampermonkey (and Greasemonkey/Violentmonkey-compatible) support is a set of skills within the plugin: scaffolding, in-browser validation via Claude in Chrome, README generation, semver-aware version bumping.

Formerly `userscript-development`. Saved settings moved from `.../claude-plugins/userscript-development/` to `.../claude-plugins/user-scripts/`; `onboard` moves an existing config across, and the skills still read the old location if the new one is absent.

## Skills

- `onboard` — optional one-time setup. Records the user's userscript repos base directory so other skills can default new scripts there.
- `new-userscript-repo` — bootstrap a new per-script workspace: ask public/private, create the GitHub repo, install this plugin at project scope, end task.
- `new-userscript` — scaffold a new `.user.js` with a complete `==UserScript==` metadata block.
- `test-userscript` — validate behavior live in a real Chrome tab via the Claude in Chrome MCP.
- `publish-userscript` — push to GitHub and wire `@updateURL` / `@downloadURL` so Tampermonkey can install from the raw URL.
- `generate-readme` — build a clean repo README from the metadata block.
- `install-userscript` — install or update a userscript in the user's Tampermonkey/Violentmonkey via Claude in Chrome, and prove it runs.
- `bump-version` — increment `@version` (Tampermonkey only auto-updates on monotonic version increase), commit, tag, push.
- `docs-lookup` — fetch the official Tampermonkey docs on demand.

## Optional configuration

The user can declare where they keep their userscript repos:

- **Env var:** `USERSCRIPT_REPOS_BASE=/path/to/userscripts` (takes precedence)
- **Config:** `userscripts_base_path` written by `onboard` to
  `${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/user-scripts/config.json`

Skipping is fine — skills will ask for a path each time if neither is set.

## Installation

```bash
claude plugins install user-scripts@danielrosehill
```

## Reference

Tampermonkey documentation: <https://www.tampermonkey.net/documentation.php?locale=en>

## License

MIT
