# Repository instructions

## Kohra & design intent

Personal dark colour theme (single variant, not for marketplace distribution) targeting VS Code (primary), Cursor, Zed, Ghostty, Sublime Text, cmux, T3 Code and Orca (`obsidian-kohra-theme` is a separate repo). Scaffolded from Tokyo Night (MIT) and ayu-mirage (MIT); see [NOTICE](NOTICE).

Cool fog-grey surfaces (OKLCH H 240, C 0.006) with slightly warm neutral text (H 75, C 0.012): warm paper under cold fog. Comments and operators stay cool so they sit back; comments are the lowest-luminance syntax token. Goal is "pleasant over long sessions," not philosophical coherence. No system accent.

## Source of truth: Paper → JSON

Since 2026-11-08 the design source is Paper file `01M6VVHS31B3BBZ1ZY4ZSFBYFS`. Make colour decisions there, then apply them to the theme files. If Paper and the theme files ever disagree, that is drift: reconcile rather than picking a winner.

- **`Kohra · final` page:** shipped editor palette (neutral ramp, hue buckets, chrome/state tokens, terminal, each swatch with hex, OKLCH, and WCAG ratio against `neutral/bg-editor`). Read this for editor ports.
- **Page 1:** Obsidian Night/Daybreak working frames and approved `Night · fixed` / `Daybreak · fixed` artboards (recorded in [handoff/2026-11-08-obsidian-colour-review-fixes.md](handoff/2026-11-08-obsidian-colour-review-fixes.md)).
- **Workflow:** colour decisions are made in OKLCH. Never change a hex value speculatively — only when explicitly told the new value or when conforming a token to its bucket.
- **MCP access:** Paper MCP server (`get_basic_info`, `get_children`, `get_jsx` for reads; `write_html`, `update_styles` for writes).
- **Figma is retired** (stale since 2026-08-24). Do not read Figma files as authoritative.

## OKLCH buckets & contrast floor

Every token belongs to one OKLCH bucket with locked (L, C) where only hue varies (`syntax-primary` and `accent-primary` hold two tiers). When extending or rebalancing, classify the new token first, then conform to its bucket.

- **Contrast floor:** comments are held to WCAG 2.2 large-text (3.0), not body text (4.5), so they stay below `syntax/operator` in lightness. Nothing falls below 3.0 against `neutral/bg-editor` (`#0b0e10`). Keep it that way.
- **Error exemption:** error fg (`#e07878`) and `diag/error-bg` (`#3f191a`) are the only tokens allowed out of their buckets. Do not conform either.
- **Warning:** `#bf801e` in every port (`#c29e70` is the yellow syntax hue, not a warning colour).
- **Palette pass order:** surfaces first (the bottom four neutral planes sit within 0.06 L and must move together), then primary text → syntax → diagnostics → VCS → terminal.

## Working with the JSONs

- `themes/kohra-color-theme.json` is JSONC with trailing commas stripped — do not introduce trailing commas when adding properties.
- `themes/kohra.zed-theme.json` and `themes/orca/*.json` are strict JSON.
- `.scripts/apply_kohra.py` holds the Tokyo Night → Kohra hex map (`M` dict). A clean run replacing 0 hexes and listing Kohra colours as "unmapped" is expected; keep `M` updated when a Kohra value changes.
- There is no `reference/`, `token-map.csv`, or `tokens.json` in this repo — don't recreate them unless asked.

## Rules

- Never change colour values speculatively. Only update a token when explicitly told the new value, or when re-running `.scripts/apply_kohra.py` with an explicit mapping change.
- All colour values go into the JSON as hex. Convert from OKLCH only when explicitly asked.
- Do not add new token entries to the VS Code theme — Tokyo Night's scope coverage is sufficient. Adding tokens to the Paper palette is fine when the design requires it.
- Do not modify `package.json` publisher, name, or version unless asked.

## Reference docs

- [docs/theme-reference.md](docs/theme-reference.md#oklch-bucket-system) — OKLCH bucket table, neutral ramps, single cyan, state tokens, and error exemption.
- [docs/theme-reference.md](docs/theme-reference.md#contrast-floor) — measured syntax contrast ratios and known chrome exceptions.
- [docs/theme-reference.md](docs/theme-reference.md#repo-layout) — full port/file listing and target notes.
- [docs/theme-reference.md](docs/theme-reference.md#testing-locally) — local install/reload steps for VS Code, Cursor, Zed, Ghostty, and Sublime Text.
- [docs/theme-reference.md](docs/theme-reference.md#implementation-priority) — palette pass order and neutral plane coupling.
