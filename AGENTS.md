# Agent rules for midnight-phoenix

These rules apply to every AI agent that works on this repository.

## Orchestration

- **Gemini Neon (High)** is the orchestrator. It plans the work, splits it into tasks and reviews the results.
- **Claude Opus 5.5 (High)** sub-agents do all implementation, debugging and verification work.
- Each change is reviewed by an independent Claude Opus 5.5 (High) QA sub-agent before it is committed or pushed.

## Theme files

| File | Notes |
|---|---|
| `midnight.theme.css` | Midnight (31px title bar with window dots) |
| `midnight-oled.theme.css` | Midnight OLED: same layout as `midnight.theme.css`, Onyx palette |
| `midnight-dms.theme.css` | Midnight (DMS): 12px top gap, colors rendered from the matugen template |
| `matugen/midnight-dms.theme.css` | matugen template for `midnight-dms.theme.css` |

- **Validate every `.theme.css`** with Sunbird's checker. Each shipped theme must report `problems: 0`:

  ```sh
  cargo run --manifest-path <sunbird>/Cargo.toml -p phoenix-themes --example check_theme -- <theme.css>
  ```

  The matugen template contains `{{colors.*}}` placeholders, so check it after rendering it with real colors.
- **Keep `matugen/midnight-dms.theme.css` strictly in sync with `midnight-dms.theme.css`.** The two files must
  have the same lines. The only differences allowed are the `{{colors.*.hex}}` placeholders where the DMS
  theme has hex colors. Make every layout or rule change in both files in the same commit.
- The layout rules (rail, sidebar, user panel, composer, friends cards) are shared by all themes. A layout fix
  in one theme usually applies to all of them. The exception is the title-bar height (31px vs 12px), which
  changes the values that depend on it (for example `#rail-nav` `padding-bottom`: 32px vs 13px).
- Follow Sunbird's element-rule spec (`docs/element-rules.md` in the Sunbird repo). There is no specificity:
  a later rule wins. Selectors match Discord's ID paths, not a DOM.

## Visual verification

- Verify every visual or layout change headlessly, in an isolated session: a virtual compositor (for example
  `kwin_wayland --virtual`) with a separate `LIBDISCORD_DATA_DIR`. Never disturb the user's live Discord.
  Never kill, signal, restyle or reload it. Never use `pkill`/`killall` by process name: stop only the headless
  process you started, identified by its own `DISPLAY`/environment.
- Use the Sunbird debug shell (`SUNBIRD_DEVTOOLS=1`) to find elements: `/themes/elements` and
  `/themes/elements/light`. Use `POST /themes/reload` to iterate.
- When testing the composer, paste or type only. **Never press Enter or send a message** from a real account.
  Clear any draft text or attachments before you close the session.
- **Never commit screenshots of a personal account.** Keep them outside the repository. Only generic previews
  without personal data (`previews/`) belong in git.
