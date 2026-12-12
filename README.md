<p align="center">
  <img src="assets/rania-wink-big.gif" alt="RANIA, the winking cat pilot" height="360">
</p>

<h1 align="center">RANIA Remote Pilot</h1>
<p align="center"><b>PC Control</b><br>
Let the AI assistant you already use work on your computers, the ones you link and approve.</p>

<p align="center">
  <a href="https://rania.app">Website</a> ·
  <a href="mailto:support@rania.app">Support</a> ·
  <a href="https://rania.app/legal/terms">Terms</a> ·
  <a href="https://rania.app/legal/privacy">Privacy</a>
</p>

<p align="center">
  <a href="https://rania.app/download"><img src="https://img.shields.io/badge/Download-Free%20for%20Windows-ff7a59?style=for-the-badge&logo=windows" alt="Download free for Windows"></a>
  <a href="https://rania.app/connect"><img src="https://img.shields.io/badge/Connect-your%20AI-1f6feb?style=for-the-badge" alt="Connect your AI"></a>
  <a href="https://github.com/rania-remote-pilot/rania/stargazers"><img src="https://img.shields.io/github/stars/rania-remote-pilot/rania?style=for-the-badge&color=ffb84d" alt="GitHub stars"></a>
</p>

<p align="center">
  <img src="assets/rania-demo.gif" alt="RANIA in action: your AI working on your own PC" width="560">
</p>

<p align="center"><b>Like RANIA? Give us a ⭐ on GitHub. It helps other people find us.</b></p>

---

## Free. Every tool. No card.

- **Free plan, forever:** every tool open, 11,000 tool calls a month, 1 linked PC, no card needed.
- **Built-in maintenance tools:** read-only health checks (performance, network, printer, updates, disk) plus maintenance tools that always show their plan first.
- **From your phone or any device:** open the AI assistant you already use and just say what you need.
- **160+ tools in one place**: files, documents, apps, screen, mouse and keyboard, and maintenance.
- **You stay in control:** you approve sensitive actions on your PC, and a Stop button works at any moment.
- **In your language:** 18 languages, including right-to-left Arabic.
- **Works with many AI assistants that support MCP / custom connectors:** no lock-in to one company.

More than one PC? **Personal: US$4.99/month or US$49/year** (2 months free): up to 5 PCs, no call cap (fair use). **Pro: US$19/month**: up to 20 PCs, for power users and small businesses. Organisations: contact us. On the free plan, going over 11,000 tool calls in a month shows a "monthly limit reached" message (status, ping and list calls are not counted). If the free monthly allowance ever changes, we will email you at least 30 days before.

## What is RANIA?

RANIA is a remote MCP server. Add it to your AI assistant, sign in, link your computer with the RANIA app, and then just ask in plain language:

- "Find last month's invoices on my home PC and send me a summary."
- "Merge these two PDFs on my desktop."
- "Check my disk space and Windows Update status."

It works with many AI assistants: Claude, ChatGPT, Microsoft Copilot (Copilot Studio and VS Code), Gemini (CLI), Grok Build (formerly Cursor), Mistral Vibe and other MCP-compatible apps. You keep the assistant you like.

**Server URL**

```
https://rania.app/mcp
```

Transport: Streamable HTTP. Sign-in: OAuth in your browser (no pairing codes, no tunnels).

## What it can do

- **Smart Health (read-only):** a one-request health summary, live performance, event-log errors in plain words, stability, disk health and space, drivers, services, Windows Update, network, printers, battery, audio, security settings and recent changes. Checks change nothing.
- **Maintenance tools:** network quick fix, startup items on/off, temp file and app cache cleanup, browser settings reset, Store app and Office maintenance, print queue clearing, and more. Each one shows its plan first, and many can be undone.
- **Administrator tools (coming with the signed update):** System File Checker, DISM, disk check, network reset, Windows Update reset and similar. Not available today; once they arrive they stay off until turned on at the PC, and each one needs an Allow click and Windows' own UAC prompt.
- **Live control:** screenshots, mouse, keyboard and windows, with Full control only.
- **Files and Office:** browse, search, read and edit files (with automatic backups); work with PDF, Word, Excel and image files on the PC itself.
- **Developer:** Git status and diffs, guarded project edits, builds and tests, and a terminal the person at the PC approves.
- **Several PCs:** link several PCs to one account and choose which one to work on.

## Safety and consent, in plain words

- **You decide on each PC.** Every linked PC has its own access level: Full control, Read only or No access. Anything not allowed is refused.
- **The person at the PC says yes.** PowerShell/CMD and other sensitive actions pop up a prompt on that PC: "Allow this time only" (the default), "Allow for this session", "Always allow" or "Deny". Remembered choices can be reset later with "Ask me again".
- **A Stop button the AI cannot press.** "Stop AI Control" on the PC pauses AI actions at once.
- **You can see it working.** A RANIA badge shows on screen while the AI uses the mouse, keyboard or windows.
- **Mistakes can be undone.** Deleted files are kept for 14 days in a recycle area, and overwritten files are backed up.
- **Private stuff stays private.** Password stores, browser logins and keys are off-limits to file tools.
- **Everything is logged.** Every action is recorded in an activity log on the PC.

## Before you start

1. Create a RANIA account at [rania.app](https://rania.app).
2. Install the RANIA app on each computer you want your AI to help with (the app runs on Windows 10/11 today), sign in, and confirm the link on that computer.
3. Add RANIA to your AI app (below). The first time, a browser window opens so you can sign in.

## Add RANIA to your AI app

If your app is not listed, or the steps look different, check the app's MCP or connectors settings and add a remote (Streamable HTTP) server with the URL `https://rania.app/mcp`.

### Claude (web and desktop)

Open the connectors settings, add a custom connector, paste `https://rania.app/mcp`, then sign in when asked.

### Claude Code

```bash
claude mcp add --transport http rania https://rania.app/mcp
```

Then run `/mcp` inside Claude Code and follow the steps in your browser to sign in.

### ChatGPT

Check ChatGPT's apps / connectors settings, add a custom app or connector with `https://rania.app/mcp`, and sign in when asked. Adding your own MCP server may need Developer mode, and what is available depends on your ChatGPT plan.

### Visual Studio Code (GitHub Copilot)

Run **MCP: Add Server** from the Command Palette (or open **Chat: Open Customizations** > **MCP Servers** and click **+**), choose **HTTP**, enter `https://rania.app/mcp`, give it the ID `rania`, and choose the **Global** destination. Approve the trust prompt, then sign in when asked. On Copilot Business or Enterprise, your organisation's MCP policy may need to allow it.

### Microsoft Copilot Studio

In your agent, open **Tools** > **Add a tool** > **New tool** > **Model Context Protocol**. Enter the name `RANIA`, a short description and the URL `https://rania.app/mcp`. For authentication choose **OAuth 2.0** > **Dynamic discovery**, click **Create**, create a connection (sign in), then **Add to agent**. Your organisation's data policies may need to allow it.

### Mistral Vibe (formerly Le Chat)

Open **Connectors**, click **+ Add Connector**, choose **Custom MCP Connector**, enter the name `RANIA` and the server URL `https://rania.app/mcp`, click **Connect**, and finish the sign-in. If RANIA adds new tools later, remove and re-add the connector to see them.

### Grok Build (formerly Cursor)

Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "rania": {
      "url": "https://rania.app/mcp"
    }
  }
}
```

Turn it on from **Customize** in the sidebar and sign in when prompted. Keep the URL exactly as shown, with no slash at the end.

### Gemini CLI

```bash
gemini extensions install https://github.com/rania-remote-pilot/rania
```

Or add this to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "rania": {
      "httpUrl": "https://rania.app/mcp"
    }
  }
}
```

Or run `gemini mcp add --transport http --scope user rania https://rania.app/mcp`.

Then run `/mcp auth rania` to sign in. Sign-in needs a browser on the same machine. Note: Google has moved free and Google One users from Gemini CLI to Antigravity CLI (see below).

### Google Antigravity (app and CLI)

In the CLI, run:

```bash
agy mcp add --type http rania https://rania.app/mcp
```

Or add this to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "rania": {
      "serverUrl": "https://rania.app/mcp"
    }
  }
}
```

To sign in: in the Antigravity app, go to **Customizations > Installed > MCP Servers** and click **Authenticate** next to RANIA; in the CLI, run `/mcp`, pick RANIA (marked `[Auth Needed]`) and choose **Authenticate**. Finish in your browser, then paste the code you are given back into Antigravity.

### Devin Desktop (formerly Windsurf)

Add this to your user MCP config file (`~/.config/devin/mcp_config.json`, or `%APPDATA%\devin\mcp_config.json` on Windows), then refresh the list in **Customize > MCPs**:

```json
{
  "mcpServers": {
    "rania": {
      "url": "https://rania.app/mcp",
      "transport": "http"
    }
  }
}
```

Sign in through the browser on first use. If RANIA shows **Needs authentication**, click **Authenticate**.

### Zed

Open **Settings > AI > MCP Servers**, choose **Add Server > Add Remote Server**, enter `https://rania.app/mcp` with no headers, and complete the sign-in. A green dot means RANIA is active.

### Cline

Click the **MCP Servers** icon (stacked servers) in the Cline toolbar, go to the **Remote Servers** tab, enter the name `RANIA`, the URL `https://rania.app/mcp` and the transport **Streamable HTTP**, then click **Add Server** and sign in when asked.

### Other MCP apps

Most MCP-compatible apps have an "add remote server" option. Use:

- URL: `https://rania.app/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth (sign in in your browser)

## Help

- Website: [rania.app](https://rania.app)
- Support: [support@rania.app](mailto:support@rania.app)
- Terms: [rania.app/legal/terms](https://rania.app/legal/terms)
- Privacy: [rania.app/legal/privacy](https://rania.app/legal/privacy)

RANIA's server is a hosted service run by RANIA APPS (ABN 72 784 304 788). This repository holds documentation and listing files only; it does not contain the server code. The README and assets are for information only.

Copyright (c) 2026 RANIA APPS (ABN 72 784 304 788). All rights reserved. See [LICENSE](LICENSE).

RANIA™, RANIA Remote Pilot™ and the RANIA cat logo are trade marks of RANIA APPS. No licence to use them is granted.
