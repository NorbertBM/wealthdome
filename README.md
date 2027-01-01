# Wealth Dome

Market-intelligence dashboard for long-term investors: weekly market report, ETF and sector tables ("Dome Shield" market mode), a tracked model portfolio, a stock analyzer, a swing-trade scanner and the **Stock inspection** deck for videos with a public scorecard.

The whole app is one file: `index.html` (HTML + CSS + JavaScript, no build step).

## How it runs

The app is a **Claude artifact**. The live version is at
https://claude.ai/artifact/7ZC1RXUjjgb26p99UzCABd (private to the owner).

Inside claude.ai the page gets three capabilities from the artifact runtime (`window.claude`):

| Capability | Used for |
|---|---|
| `db` | The shared database (collection `tracker`) where the research engine writes reports, market tables, portfolio snapshots, analyses, swing scans and inspections. |
| `mcp` → `fire_trigger` | The buttons that ask the research engine (a scheduled Claude task) to analyze or inspect a stock. |
| `downloads` | CSV / PNG / ZIP exports. |

**Opened locally** (Live Server or double-click), `window.claude` doesn't exist, so the app falls back to *local mode*: data lives in the browser's `localStorage` (key `wit-v2`), the database is empty and the request buttons show a message instead of firing. Local mode is good for layout and UI work; real data only appears in the claude.ai version.

## Working on it in VS Code

1. Open this folder in VS Code.
2. Install the **Live Server** extension (ritwickdey.LiveServer) and click **Go Live** to preview `index.html`.
3. Edit, commit, push as usual.

### Getting changes into the live app

The artifact is not deployed from GitHub automatically. After pushing, ask Claude in a chat:

> Update the Wealth Dome artifact from my repo (github.com/NorbertBM/wealthdome, or my local folder ~/WebApps/wealthdome).

Claude reads `index.html`, checks it, and publishes it as a new version of the artifact. If the repo is private, link the chat to this computer (or make the repo public) so Claude can read the file.

When Claude changes the app directly in a chat, ask it to also update this folder so the repo stays the source of truth.

## Project layout

```
index.html                  the app
docs/data-model.md          database documents (what the research engine writes)
prompts/research-engine.md  the stored prompt of the weekly research task
```

## Privacy

Never commit database exports (`tracker` JSON, portfolio holdings, cash). The `.gitignore` blocks the usual export file names. The app code itself contains no personal data.
