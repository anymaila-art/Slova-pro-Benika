# AGENTS.md

## Architecture

This is a static, single-file web app. Everything lives in `index.html`:

- Inline `<style>` block for layout and visual design (large touch-friendly buttons, playful color palette, chalkboard-style word display).
- Inline `<script>` block containing all logic: builds the on-screen keyboard from an array of Czech (diacritic-free) letters, appends tapped letters to a `currentWord` string capped at 12 characters, and renders it into the `#word-display` element. The "Smazat" (clear) button resets the word.

There is no backend, no build step, and no persistence layer — this app has no data storage needs, so no Netlify Database or Blobs usage is required.

## Key files

- `index.html` — the entire application (markup, styles, and script).

## Conventions

- No frameworks or external dependencies are used; keep it that way unless the scope of the app changes significantly.
- Keep the UI large-target and simple, since the audience is young children.
- Comments in the code are in Czech, matching the original author's language; keep new comments consistent with that if edited.
