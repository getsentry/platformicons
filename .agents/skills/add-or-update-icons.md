---
name: add-or-update-icons
description: Add or update platform icons in this repo. Use when the user wants to add a new SVG icon, update existing icon art, or register a new platform name. Triggers on "add icon", "new icon", "update icon", "create icon", "add platform", or any request involving SVG files in svg/ or svg_80x80/.
---

# Add or Update Icons

Add or update platform icons. Expects SVG art to be provided — as file content, a reference image, or a link (e.g. a CDN URL to the SVG).

## Workflow

1. **Decide: new or update.** Check whether `svg/{name}.svg` and `svg_80x80/{name}.svg` already exist.
   - **Update** — the user is replacing art. Jump to step 2.
   - **New** — continue through all steps.

2. **Author or replace the SVGs.** Start with `svg_80x80/{name}.svg` (viewBox `0 0 80 80`), then scale down to `svg/{name}.svg` (viewBox `0 0 20 20`). Both files must pass the SVG rules below.

3. **Register the platform.** Only for new icons. Add entries to `PLATFORM_TO_ICON` in `src/platformIcon.tsx`, alphabetically. Ask the developer which case applies:
   - **Direct** — key and value match the SVG filename (e.g. `android: "android"`). Most standalone platforms/languages.
   - **SDK/framework slug** — a hyphenated key maps to the icon name (e.g. `"python-flask": "flask"`). Used when a language-framework combination should resolve to a framework-specific icon.
   - **Alias** — key maps to an existing icon under a different name (e.g. `cocoa: "apple"`, `node: "nodejs"`). No new SVG needed.
   - Hyphenated keys must be wrapped in double quotes.

4. **Update `src/icons.generated.ts`.** Only for new icons. Add an import from `../svg/{name}.svg` and `../svg_80x80/{name}.svg` (with a `_lg` suffix), and add entries to both the `icons` and `iconsLg` objects — all alphabetically. Hyphens in filenames become underscores in the import identifier.

5. **Pull request.** When creating a PR, request review from `design-engineering`.

## SVG Rules

- The `<svg>` tag carries only `xmlns` and `viewBox`. No `width`, `height`, or `fill` on the root.
- First child is always `<rect width="100%" height="100%" fill="..."/>` — the background frame. Default fill is `"#fff"` or `"#000"` unless the brand dictates otherwise.
- Whitespace between the `<rect>` and the art that follows. No elements jammed against the rect.
- The art must be horizontally and vertically centered within the viewBox.
- Retain the original aspect ratio of the art. Use uniform scaling — do not skew dimensions to fit a shape size.
- Size the art to leave breathing room inside the viewBox:
  - Circle logos: ~64px content in 80px box (scale to ~16px in 20px box).
  - Square logos: ~56px content in 80px box (~14px in 20px).
  - Triangle logos: ~64px content in 80px box (~16px in 20px).
  - Tall & narrow: ~70px high in 80px box (~17.5px in 20px).
  - Short & wide: ~70px wide in 80px box (~17.5px in 20px).
  These are starting guides — verify visually.

## Done

Both SVGs exist and follow the rules. For new icons, `platformIcon.tsx` has the mapping.
