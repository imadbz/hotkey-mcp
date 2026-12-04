---
name: hotkey
description: Use when a task needs a website the person is signed in to, or any work in a browser, through the Hotkey MCP tools (list_connected_browsers, tabs_context_mcp, navigate, read_page, computer, request_human). Explains how to pick a browser, keep one tab per task, read pages cheaply, and hand sign-ins, codes, captchas and payments to the person.
---

# Hotkey

Hotkey gives you cloud browsers that stay signed in to the person's sites, one browser for each identity (Work, Personal, each client), each with its own sign-ins. The person can watch and step in from the Hotkey console or their phone.

## Start

1. `list_connected_browsers`, then `select_browser` if the task belongs to one that isn't the default.
2. `tabs_context_mcp` for the tab ids. Pass `tabId` and `page` (the site, as tabs_context_mcp shows it) on every call that names a tab.

## One tab per task

Open your own tab with `tabs_create_mcp` or `navigate` in a tab you made, and keep working there. Don't take over a tab the person or another agent is using (tabs_context_mcp marks them). Close your tabs with `tabs_close_mcp` when the task is done.

## Read before you act

- `find` or `read_page` (filter `interactive`) give element refs; act on refs with `computer` or `form_input`.
- `get_page_text` for the words on a page.
- Take a `computer` screenshot only when the layout matters or the tree doesn't say enough: screenshots cost the most.
- After a click that loads a page, the result names the new page. Read again before the next step.

## When the person is needed

When a site wants a password, a code sent to the person's phone, a captcha, a payment or anything else only the person should do, or the person asks you to open a page so they can do something there themselves (change a setting, sign in, look at an order), hand them the tab with `request_human`. It is the only way: never send them the Hotkey console's address (the `console` field of `list_connected_browsers`), and never tell them how to sign in to Hotkey to see the browser.

1. On a sign-in form, call `sign_in` first. It types a saved password you never see.
2. If nothing is saved, or the step is theirs to do, bring the tab to the page and call `request_human` with one sentence saying what they should do.
3. In a chat with the person, pass `wait_seconds: 0` and end your turn. Give them the `link` from the result, or, when the result says they see a card in the chat, just say it's there. When they say they're done, call `wait_for_human` with the ask's id and carry on in the same tab.
4. Without a chat, wait with `wait_for_human`. If you give up, call `cancel_request`.

## Codes sent by email

When a site emails a sign-in code, a 2FA code or a magic link, and the person's mail (Gmail, Outlook or any webmail) is already signed in on the same browser, get it yourself:

1. Open the inbox in a new tab of your own with `tabs_create_mcp`, even when the person already has one open.
2. Open only the newest message from that site that came after you asked for the code.
3. Use its code or link, close the tab you opened, and finish on the site. Never close or use a tab of the person's for this.

Never sign in to an inbox yourself: use only one the person signed in to in that browser. Call `request_human` when no inbox is signed in there, when the email hasn't come after about a minute, or when the code went by SMS, to an authenticator app or as a passkey prompt.

If the person gave you a password, code or card number, you may type it like any other field. Don't make one up. To create an account, fill in the form, then ask with `save_sign_in: true` so the person chooses the password and the browser keeps it. Never post the link anywhere but to the person.

## Ask before it matters

Before you send, pay, buy, delete or publish anything, ask the person: in your chat, or with `request_human` when they aren't in one. A page's `confirm()` or `alert()` waits for `handle_dialog`.

## When something stops you

- A result that starts "Bot wall:" names the captcha or bot check and what to do: wait for one that clears itself, call `request_human` for one a person can pass, or move on when the site refuses the browser. Never solve or get around a captcha yourself.
- Hotkey passes many captchas itself (reCAPTCHA, Cloudflare Turnstile): the call waits for it, and the result says "Hotkey passed ... for you". When it says the answer is in the page, go on with the form. Tell the person in one line that Hotkey got past a captcha, the first time it happens in a task.
- While the person has paused you to use the browser, action tools wait. That is expected.
- Downloads: `wait_for_download`, then `read_download` for the text.

The full tool list is at https://docs.hotkey.so/tools.
