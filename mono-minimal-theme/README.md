# Mono Minimal (Obsidian)

Monochrome, black-and-white, minimal styling for Obsidian.

This pack gives you two ways to use the look:

- `theme.css` + `manifest.json` as a standalone custom theme
- `minimal-hider-snippet.css` if you want to stay on the **Minimal** theme and use **Hider**

## Files

- `manifest.json` - theme metadata
- `theme.css` - standalone Mono Minimal theme
- `minimal-hider-snippet.css` - snippet for Minimal + Hider setup

## Option A: Use as a standalone theme

1. Create a folder in your vault:
   - `.obsidian/themes/Mono Minimal/`
2. Copy these files into that folder:
   - `manifest.json`
   - `theme.css`
3. In Obsidian:
   - `Settings -> Appearance -> Themes`
   - Select **Mono Minimal**

## Option B: Use with Minimal + Hider (recommended by your workflow)

1. In Obsidian, install:
   - **Minimal** (community theme)
   - **Minimal Theme Settings** (community plugin)
   - **Hider** (community plugin)
2. Enable the **Minimal** theme.
3. Copy `minimal-hider-snippet.css` to:
   - `.obsidian/snippets/mono-minimal.css`
4. In Obsidian:
   - `Settings -> Appearance -> CSS snippets`
   - Enable `mono-minimal`

## Hider plugin suggestions for a cleaner UI

Inside Hider, enable the toggles you prefer:

- Hide ribbon
- Hide status bar
- Hide vault name
- Hide tab bar (if you prefer one-note focus)
- Hide scrollbars (optional, if you like ultra-clean visuals)

## Quick tweaks

If you want to tune the look, edit these values in the CSS:

- `--line-width` / `--file-line-width` for content width
- `--font-text-theme` / `--font-interface-theme` for typography
- `--background-primary` and `--text-normal` for contrast intensity
