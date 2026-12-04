---
description: Connect Hotkey, have the person sign in once, and check that the browser tools work
---

The Hotkey plugin is installed: it added an MCP server named `hotkey` at https://mcp.hotkey.so (or `$HOTKEY_MCP_URL` when that is set). Hotkey gives you always-on cloud browsers that stay signed in to the person's sites, and a way to hand them a tab when a step needs them. Follow these steps, then go back to what the person asked.

## 1. Check whether it is already connected

Call `list_connected_browsers`. If it lists the person's browsers (such as **My browser**), skip to step 3.

If the Hotkey tools are missing or the call fails with a sign-in error, the person hasn't signed in yet. Go to step 2.

## 2. Have the person sign in

You can't sign in for the person. Tell them to type `/mcp` in Claude Code, choose **plugin:hotkey:hotkey** and pick **Authenticate**. A Hotkey page opens in their browser, where they sign in (or make their Hotkey account) and press **Allow**. Or they can run `claude mcp login plugin:hotkey:hotkey` in their own terminal.

Then end your turn and wait for them to say it's done. If the tools still don't show after the sign-in, ask them to start a new Claude Code session, and say what you will do when they do.

Without a browser to sign in with (a remote machine, CI), the person can make a token in the Hotkey console under **Settings**, **Connect your agent**, **Tokens for scripts**, and add the server with it instead:

```bash
claude mcp add --scope user --transport http hotkey https://mcp.hotkey.so --header "Authorization: Bearer <token>"
```

## 3. Check that it works

Call `list_connected_browsers`, then `tabs_context_mcp` for the tabs of the browser you will use. Tell the person in one line that Hotkey is connected, and name their browsers.

## 4. Go back to the task

Carry on with what they asked. The `hotkey` skill in this plugin says how to use the tools: one tab per task, read before you act, and hand them the tab with `request_human` whenever a site wants a password, a code, a captcha or a payment. Never send them the Hotkey console's address.

$ARGUMENTS
