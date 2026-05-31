# Runner Builder

Build **standalone, offline checklist "runners"** — single HTML files that work from disk, save progress in the browser, and export to JSON. No build step, no dependencies, no backend.

Runner Builder is itself one self-contained HTML file: edit a guide visually or as JSON, preview it live, and download a finished runner you can ship, email, print, or keep in a folder.

**Live app:** https://paulwilliams-us.github.io/runner-builder/

> The live link activates once GitHub Pages is enabled (Settings → Pages → Deploy from a branch → `main` / `(root)`).

## Why

Most "checklist app" tooling is a hosted SPA with a backend behind it. For running an idea, onboarding a person, or following a runbook, you usually want the opposite: a portable file that opens instantly, works on a plane, and outlives any service. Runner Builder generates exactly that.

## Use it three ways

- **Visual builder** — a nested form (guide → phases → steps → blocks) with add / remove / reorder and per-block-type fields. No JSON required.
- **JSON** — hand-edit the guide, or paste output from an LLM. The two views stay in sync.
- **Copy AI prompt** — copies a prompt describing the schema. Paste it into any LLM, describe your runner, and drop the JSON it returns straight into the editor.

Then **Download runner** to get a self-contained `.html` named after the guide's `id`.

## Block types

| Type | What it is | Counts toward progress |
|------|------------|:----:|
| `check` | A checkbox line | ✅ |
| `task` | Checkbox + an "Open ↗" action button | ✅ |
| `action` | A standalone prominent button | — |
| `field` | A labelled input, saved and included in the export | — |
| `note` | A callout / tip | — |
| `link` | An external info link | — |
| `prompt` | A copy-to-clipboard prompt | — |
| `code` | A copy-to-clipboard code block | — |

## What a generated runner gives you

- Collapsible phases with a live progress bar
- Persistent state (`localStorage`), so progress survives reloads
- Copy-to-clipboard on prompt/code blocks
- Export / import progress as JSON, and a reset
- Light / dark theme
- A print stylesheet — the same file saves as a clean PDF

## Examples

Two worked runners built on the same schema:

- [`examples/idea-runner.html`](examples/idea-runner.html) — validate a product idea (AI-prompt heavy)
- [`examples/onboarding-runner.html`](examples/onboarding-runner.html) — a cruise crew / artiste joining pack (tasks, action buttons, captured fields)

## Run locally

No tooling needed — open any of the `.html` files in a browser:

```bash
open index.html        # macOS
# or just double-click the file
```

## Project layout

```
runner-builder/
├── index.html               # the builder (served at the root by GitHub Pages)
├── examples/
│   ├── idea-runner.html
│   └── onboarding-runner.html
├── README.md
└── LICENSE
```

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, ship it.
