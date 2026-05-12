# pinmcp-legal

Static legal pages for **PIN MCP** — a personal Pinterest MCP server operated
by Julien Marani. Hosted via GitHub Pages so the URLs stay reachable even
when the MCP server itself is offline.

| Page | URL |
| --- | --- |
| Index | <https://julienmarani98.github.io/pinmcp-legal/> |
| Privacy policy | <https://julienmarani98.github.io/pinmcp-legal/privacy.html> |
| App purpose | <https://julienmarani98.github.io/pinmcp-legal/app-info.html> |

These URLs are referenced in the Pinterest developer dashboard for the PIN
MCP application.

## Why public

GitHub Pages on the free tier requires a public repository. This repo
intentionally contains **only** static legal documents — no code, no
secrets, no operational data. The PIN MCP server source itself lives in a
separate private repository.

## Stack

- Plain HTML + CSS, no build step.
- Deployed automatically by GitHub Pages from the `main` branch root.
