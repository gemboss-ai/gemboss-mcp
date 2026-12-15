<img src="assets/gemboss-512.png" alt="GemBoss" width="64" height="64">

# GemBoss for AI agents

Connect Gemini, Claude, Codex, ChatGPT or any MCP client to [GemBoss](https://gemboss.ai), which builds and hosts storefronts and landing pages for Shopify merchants.

- **Build:** start a landing page from a brief, render it on desktop and mobile, and revise its sections and copy until it passes.
- **Measure:** read your funnel, conversion by device, channel and visitor type, campaign revenue, page performance, and heatmaps and session recordings as text.
- **Decide:** rank the pages worth fixing first, by measured opportunity.

Nothing goes live from a chat. Every change is saved as a draft with an undo history, and publishing is a request that a person approves in GemBoss. Pages are archived, never deleted.

This repository holds only the install manifests. The server is `https://mcp.gemboss.ai/directory/mcp` (Streamable HTTP, OAuth).

## Install

| Client | How |
|---|---|
| Gemini CLI | `gemini extensions install https://github.com/gemboss-ai/gemboss-mcp` |
| Google Antigravity | `agy plugin install https://github.com/gemboss-ai/gemboss-mcp` |
| Claude Code | `claude plugin marketplace add gemboss-ai/gemboss-mcp`, then `claude plugin install gemboss@gemboss` |
| Codex | `codex plugin marketplace add gemboss-ai/gemboss-mcp`, then `codex plugin add gemboss@gemboss` |
| Claude (web, desktop) | Settings > Connectors > Add custom connector, URL `https://mcp.gemboss.ai/directory/mcp` |
| Any other MCP client | Add a remote server with the URL `https://mcp.gemboss.ai/directory/mcp` |

## Sign in

On the first tool call your client opens a GemBoss sign-in page in the browser. Sign in, tick the stores the agent may work on, and approve. What the agent may change in each store follows your role there. Without a connected Shopify store it works on sample products only.

## Try

- "List my GemBoss pages and tell me which one to fix first, and why."
- "Build a landing page for my best seller for cold traffic from Meta ads. Show me the preview; do not publish."
- "Compare mobile and desktop conversion over the last 30 days and suggest one change."

## Links

[Docs](https://gemboss.ai/docs) · [Privacy](https://gemboss.ai/privacy) · [Terms](https://gemboss.ai/terms) · [Contact](https://gemboss.ai/contact)
