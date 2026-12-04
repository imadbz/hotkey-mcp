<p align="center"><img src="icons/hotkey-256.png" width="96" height="96" alt="Hotkey"></p>

# Hotkey MCP server

[Hotkey](https://hotkey.so) gives your AI agent a browser of its own in the cloud, signed in to the sites you use. You sign in once, and the browser keeps its cookies and saved passwords in its own profile, so your agent can work on those sites while your laptop is shut.

When a site wants something only you can do, such as a code sent to your phone or your OK before a payment, the agent calls `request_human`. Your phone gets an alert with a link to that one tab. You do the step, tap Done, and the agent carries on.

- MCP address: `https://mcp.hotkey.so` (Streamable HTTP)
- Sign-in: OAuth 2.1 with dynamic client registration. No token to copy.
- Tools: the same names as Claude in Chrome (`navigate`, `read_page`, `find`, `computer`, `form_input`, `get_page_text`...), plus `request_human`, `sign_in`, downloads, PDFs and one browser per identity. The full list is at [docs.hotkey.so/tools](https://docs.hotkey.so/tools).
- Free plan, no card. Paid plans from $20 a month ([plans](https://docs.hotkey.so/limits)).

This repository holds only the files that MCP directories and plugin marketplaces read. Hotkey itself runs as a hosted service.

## Screenshots

Claude works in your Work browser while you watch in the console:

![Claude reads Wikipedia in the Work browser, shown in the Hotkey console](screenshots/1-agent-working.png)

When GitHub wants a sign-in, Claude asks you with a card in the chat:

![The ask card in a chat: GitHub's sign-in page, with Skip, I'm done and Take over](screenshots/2-ask-card-in-chat.png)

The same ask in Needs you on a laptop, and on your phone from the alert's link:

![Needs you with the ask open on GitHub's sign-in page](screenshots/3-needs-you.png)

![The ask on a phone: just that tab, with Done](screenshots/4-phone-hand-link.png)

One browser per identity, each with its own sign-ins:

![The browsers list: Work, Personal and Acme Inc](screenshots/5-browsers.png)

## Connect your agent

Make an account at [console.hotkey.so/sign-up](https://console.hotkey.so/sign-up), then add the server to your agent.

### Claude (claude.ai, desktop and phone apps)

1. On claude.ai or in the Claude desktop app, open **Customize**, then **Connectors**.
2. Press **+**, then **Add custom connector**.
3. Name it **Hotkey**, paste `https://mcp.hotkey.so` and press **Continue**.
4. Press **Continue** again, choose **Sign in now** and press **Add**.
5. Sign in to Hotkey and press **Allow**.

### Claude Code

```bash
claude mcp add --scope user --transport http hotkey https://mcp.hotkey.so
```

Then type `/mcp` in Claude Code (or run `claude mcp login hotkey`), sign in and press **Allow**.

Or install the plugin from this repository, which adds the server, a skill that tells Claude how to use Hotkey well, and `/hotkey:setup`:

```bash
claude plugin marketplace add imadbz/hotkey-mcp
claude plugin install hotkey@hotkey
```

### ChatGPT

1. On chatgpt.com, open **Plugins**, press **+**, then **Add custom MCP server**.
2. Name it **Hotkey** and paste `https://mcp.hotkey.so` as the **Server URL**.
3. Keep **Authentication** on **OAuth**, accept the warning and press **Create as a plugin**.
4. Install the plugin, sign in to Hotkey and press **Allow**.

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=hotkey&config=eyJ1cmwiOiJodHRwczovL21jcC5ob3RrZXkuc28ifQ%3D%3D), then press **Connect** next to hotkey, sign in and press **Allow**. Or add it to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "hotkey": { "url": "https://mcp.hotkey.so" } } }
```

### Codex

```bash
codex mcp add hotkey --url https://mcp.hotkey.so
```

A Hotkey page opens: sign in and press **Allow**. If none opens, run `codex mcp login hotkey`.

### The skill alone

```bash
pnpm dlx skills add imadbz/hotkey-mcp
```

### Other clients

Any MCP client that speaks Streamable HTTP and OAuth can use `https://mcp.hotkey.so`. For a script or an agent that can't open a browser, make a token in the console under **Settings**, **Connect your agent**, **Tokens for scripts**, and send it as `Authorization: Bearer <token>`.

## Try it

> Use my Hotkey browser to open my GitHub notifications and summarize the unread ones.

> Download last month's statements from my bank in my Hotkey browser. Ask me if it wants a code.

## Try it in Glama

Hotkey is listed on Glama: [glama.ai/mcp/connectors/so.hotkey/hotkey](https://glama.ai/mcp/connectors/so.hotkey/hotkey). There you can browse its tools, check its quality score and try the server online with the [MCP Inspector](https://glama.ai/mcp/inspector).

## Files

| Path | Read by |
|---|---|
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json`, `commands/` | Claude Code |
| `plugin.json`, `mcp.json` | Agent Plugins clients (Rakazo, Grok Build) |
| `.cursor-plugin/plugin.json` | Cursor |
| `skills/hotkey/SKILL.md` | Claude Code, skills.sh and any client that loads Agent Skills |
| `server.json` | The official MCP Registry, where Hotkey is `so.hotkey/hotkey` |
| `icons/`, `screenshots/` | Directory listings |

## Links

- Website: [hotkey.so](https://hotkey.so)
- Docs: [docs.hotkey.so](https://docs.hotkey.so)
- Privacy: [console.hotkey.so/privacy](https://console.hotkey.so/privacy)
- Terms: [console.hotkey.so/terms](https://console.hotkey.so/terms)
- Contact: hello@hotkey.so

The files in this repository are under the MIT License. Hotkey the service is under its own [terms](https://console.hotkey.so/terms).
