<div align="center">

<img src=".claude-plugin/icon.png" alt="rice, a little rice ball with a smile" width="132" />

# rice for AI agents

**Real wedding vendors for your AI assistant: live prices, open dates and tour slots, straight from the businesses.**

[![License: MIT](https://img.shields.io/badge/license-MIT-171717?style=flat-square)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-171717?style=flat-square)](#-tools)
[![No API key](https://img.shields.io/badge/API_key-not_needed-525252?style=flat-square)](#-install)
<br />
[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-525252?style=flat-square)](#claude-code)
[![Codex](https://img.shields.io/badge/Codex-plugin-525252?style=flat-square)](#codex)
[![Copilot](https://img.shields.io/badge/Copilot-plugin-525252?style=flat-square)](#github-copilot)
[![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-skill-525252?style=flat-square)](#gemini-cli)

[Install](#-install) · [What it does](#-what-your-assistant-can-do) · [Example](#-what-it-looks-like) · [Tools](#-tools) · [For businesses](#-run-a-wedding-business)

</div>

---

Ask your assistant to find a wedding venue and you usually get a guess: a list of names, a price from 2021, and no idea whether your date is free. **rice** fixes that. It's a directory of Agent-Ready businesses that publish their own prices, packages, menus, open dates and tour slots, so your assistant answers with real numbers.

This plugin gives any agent two things:

| | |
|---|---|
| 🔌 **The rice MCP server** | Tools to search vendors, read full listings, and check dates and tours. |
| 🍙 **The `wedding-vendors` skill** | Teaches the agent to shortlist well: check your date before calling a vendor free, work out real estimates (minimum spends and guest limits included), flag unverified listings, and never book or email anyone without your go-ahead. |

## ✨ What your assistant can do

<table>
<tr>
<td width="33%" valign="top">

### 🔎 Search
Venues, churches, florists, DJs, bands, photographers, videographers, caterers, cakes, hair & makeup, dresses & suits, transport, stationery and planners, ranked by area, guests, budget, dates and vibe.

</td>
<td width="33%" valign="top">

### 💶 Price it properly
Per-guest prices, flat fees, packages and minimum spends, worked out for *your* guest count, with no surprises later.

</td>
<td width="33%" valign="top">

### 📅 Check dates & tours
Which wedding dates are open or held, and real tour and consultation slots, so your agent can draft the enquiry for you to send.

</td>
</tr>
</table>

## 💬 What it looks like

> **You:** It's just us and 35 guests, an intimate dinner by the sea near Limassol on 19 June 2027. Which venues could do it and what would it actually cost?
>
> **Your assistant:** Two venues fit, and both have 19 June open.
>
> | Venue | Date | Menu | Minimum spend | You'd pay |
> |---|---|---|---|---|
> | Amathus Boutique Seaside Hotel | ✅ Open | €165 / guest | €11,000 | **€11,000** (≈ €297 a head) |
> | Villa Solis Olive Grove Estate | ✅ Open | €115 / guest | €8,500 | **€8,500**, but the minimum is 40 guests |
>
> At your size the €195 tasting menu at Amathus costs nothing extra, since you're paying the minimum anyway. Thalassa is seaside but needs 60+ guests. Want me to draft an enquiry to Amathus?

## 🚀 Install

Pick **one** method per agent. Plugins update themselves; `npx skills` copies files you update by hand. Installing both gives you everything twice.

### Claude Code

```bash
claude plugin marketplace add conleonidou/rice-skills
claude plugin install rice-weddings@rice
```

<sub>Inside a session: <code>/plugin marketplace add conleonidou/rice-skills</code>, then <code>/plugin install rice-weddings@rice</code>.</sub>

### Codex

```bash
codex plugin marketplace add conleonidou/rice-skills
codex plugin add rice-weddings@rice
```

### GitHub Copilot

```bash
copilot plugin marketplace add conleonidou/rice-skills
copilot plugin install rice-weddings@rice
```

<sub>In VS Code: run <b>Chat: Install Plugin From Source</b> and enter <code>https://github.com/conleonidou/rice-skills</code>.</sub>

### Gemini CLI

```bash
gemini skills install https://github.com/conleonidou/rice-skills.git --path skills
gemini mcp add --transport http rice https://YOUR-RICE-HOST/api/mcp
```

<details>
<summary><b>Cursor, OpenCode, Windsurf, Amp and other agents</b></summary>

<br />

Add the skill:

```bash
npx skills@latest add conleonidou/rice-skills -a <agent>
```

Then add the server in your agent's MCP settings:

```json
{
  "mcpServers": {
    "rice": { "url": "https://YOUR-RICE-HOST/api/mcp" }
  }
}
```

If your app only runs local (stdio) servers, bridge it with `npx -y mcp-remote https://YOUR-RICE-HOST/api/mcp`.

</details>

<details>
<summary><b>Claude.ai, Claude Desktop and ChatGPT</b></summary>

<br />

These use connectors rather than plugins. Add a custom connector named **rice** with the server URL and no authentication. rice's server sends the same guidance on connect, so you don't need the skill there. The `/agents` page on any rice site has step-by-step instructions for each assistant.

</details>

### Point it at your rice

The plugin connects to `$RICE_URL/api/mcp`, or `http://localhost:3000/api/mcp` when `RICE_URL` isn't set:

```bash
export RICE_URL=https://YOUR-RICE-HOST
```

## 🧰 Tools

| Tool | What it does |
|---|---|
| `search_connected_vendors` | Ranked search by type, area, guests, budget, dates, vibe and music, with the reasons each one fits |
| `get_vendor_manifest` | The full listing: packages, menus, inclusions, capacity, links and contact |
| `check_vendor_availability` | Open and held event dates, plus tour and consultation slots |
| `register_or_update_vendor` | For businesses managing their own listing (updates need the listing's API key) |

The first three are read-only, so assistants can call them without asking each time.

## 🧪 Tested

The skill was built with [skill-creator](https://github.com/anthropics/skills) and tested against a live rice directory, comparing agents with and without it. The six test cases are in [`evals/`](evals): a venue shortlist, an empty category, a tour request, three vendors under one budget, a 35-guest dinner and a vague request. Run them yourself:

```bash
claude plugin eval .
```

## 🔒 Privacy

The server sees only what your agent sends in a tool call: search filters such as area, dates, guest count and budget. There's no account, and it stores nothing about you. rice never contacts vendors on your behalf: your agent drafts the enquiry, and it goes out only with your go-ahead. The full policy is at `/privacy` on your rice site.

## 💍 Run a wedding business?

Publish your menus, prices and open dates once in the rice business portal (`/vendors/connect`), and every assistant with this plugin can quote you to couples straight away, without phone tag or PDF price lists.

---

<div align="center">
<sub>Made with 🍙 by rice · <a href="LICENSE">MIT License</a></sub>
</div>
