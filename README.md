# rice for AI agents

Give your AI assistant real wedding and event vendors. rice is a directory of Agent-Ready businesses: venues, churches, florists, DJs, bands, photographers, videographers, caterers, cakes, hair & makeup, dresses and suits, transport, stationery and planners. Each one publishes its own prices, packages, menus, open dates and tour slots, so your assistant can answer with real numbers instead of guesses.

This plugin gives your agent two things:

- **The rice MCP server**, with tools to search vendors, read full listings and check dates and tours.
- **The `wedding-vendors` skill**, which teaches the agent to shortlist well. It checks your date before calling a vendor free, works out estimates for your guest count (minimum spends included), flags unverified listings, and never books or emails anyone without your go-ahead.

No account or API key needed.

## Install (30 seconds)

Pick one method per agent. A plugin updates itself, while `npx skills` copies files you update by hand. Installing both gives you everything twice.

**Claude Code**

```bash
claude plugin marketplace add conleonidou/rice-skills
claude plugin install rice-weddings@rice
```

Inside a session you can also use `/plugin marketplace add conleonidou/rice-skills`, then `/plugin install rice-weddings@rice`.

**Codex**

```bash
codex plugin marketplace add conleonidou/rice-skills
codex plugin add rice-weddings@rice
```

**GitHub Copilot (CLI and VS Code)**

```bash
copilot plugin marketplace add conleonidou/rice-skills
copilot plugin install rice-weddings@rice
```

In VS Code, run **Chat: Install Plugin From Source** and enter `https://github.com/conleonidou/rice-skills`.

**Gemini CLI** (the skill, plus the server)

```bash
gemini skills install https://github.com/conleonidou/rice-skills.git --path skills
gemini mcp add --transport http rice https://YOUR-RICE-HOST/api/mcp
```

**Any other agent** (Cursor, OpenCode, Windsurf, Amp, …)

```bash
npx skills@latest add conleonidou/rice-skills -a <agent>
```

Then add the MCP server in your agent's settings: `{ "mcpServers": { "rice": { "url": "https://YOUR-RICE-HOST/api/mcp" } } }`.

**Claude.ai, Claude Desktop and ChatGPT**

These use connectors rather than plugins. Add a custom connector with the server URL and no authentication. rice's server sends the same guidance on connect. The `/agents` page on your rice site has step-by-step instructions for each assistant.

## Which rice server

The plugin connects to `$RICE_URL/api/mcp`, or `http://localhost:3000/api/mcp` when `RICE_URL` isn't set. Point it at a hosted rice:

```bash
export RICE_URL=https://YOUR-RICE-HOST
```

## Try it

> We're getting married on 26 June 2027 near Limassol, about 60 guests, something by the sea. Venue budget around €9,000. Shortlist 2–3 venues with rough costs.

## Tools

| Tool | What it does |
|---|---|
| `search_connected_vendors` | Ranked search by type, area, guests, budget, dates, vibe and music |
| `get_vendor_manifest` | Full listing: packages, menus, inclusions, links, contact |
| `check_vendor_availability` | Open event dates, plus tour and consultation slots |
| `register_or_update_vendor` | For businesses managing their own listing |

## Privacy

The server receives only what your agent sends in a tool call: search filters such as area, dates, guest count and budget. It doesn't need an account and stores nothing about you. rice never contacts vendors on your behalf; your agent drafts enquiries and sends them only with your go-ahead.

## Run a wedding business?

Publish your listing in the rice business portal (`/vendors/connect`), and every assistant with this plugin can quote your prices and open dates.
