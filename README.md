# Get Shouting extension for Gemini CLI

Connect [Gemini CLI](https://github.com/google-gemini/gemini-cli) to [Get Shouting](https://www.getshouting.com) to plan cross-channel campaigns and run social posts, email, SMS, CRM journeys, inbox replies, and paid ads on Meta, Google, and TikTok, plus marketing analytics. One remote MCP URL; your assistant writes copy; Get Shouting validates, saves drafts, and publishes or schedules only after you confirm.

Create and publish goal-oriented cross-channel campaigns from fully agentic to fully manual — you decide how much control you want. Sign in to Get Shouting and connect social, email, ad, Shopify, WooCommerce, Canva, or Google Drive accounts in the web app for the channels you use.

## Install (Gemini CLI)

```bash
gemini extensions install https://github.com/whatnologist/gemini-cli-extension
```

Start `gemini`. The first time a Get Shouting tool runs, a browser window opens: sign in and approve access. No API keys are stored in this extension.

## MCP server

| Server | URL |
|--------|-----|
| Get Shouting (OAuth, 50 tools) | `https://www.getshouting.app/api/mcp` |

Optional query hint for support logs: `https://www.getshouting.app/api/mcp?client=gemini-cli`

## Install in Cursor or VS Code (same server)

Remote HTTP MCP — OAuth on first use (no extension required):

- **Cursor:** [Install Get Shouting MCP](cursor://anysphere.cursor-deeplink/mcp/install?name=get-shouting&config=eyJ1cmwiOiJodHRwczovL3d3dy5nZXRzaG91dGluZy5hcHAvYXBpL21jcCJ9)
- **VS Code:** [Install Get Shouting MCP](vscode:mcp/install?%7B%22name%22%3A%22get-shouting%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.getshouting.app%2Fapi%2Fmcp%22%7D)

## Public read-only tools (no sign-in)

For platform specs, ad budget guidance, and Marketing Academy search without OAuth:

`https://www.getshouting.app/api/mcp/public`

Do not send an `Authorization` header. Use `/api/mcp` when you are ready to publish, send, or spend.

## How it works

- Call `get_me` first for brands; use `choose_workflow` when the user has not named a goal.
- Your model writes copy; brief → commit tools validate and save (`set_post_copy`, `set_email_blast`, `campaign_commit_materials`). The server does not generate copy.
- Publishing, sending, scheduling, deleting, and ad spend return a preview and `confirmToken`; run again with approval only after the user agrees.
- Paid ads use the user's own Meta, Google, and TikTok ad accounts and go live on the schedule they approve. No Get Shouting fee on assistant-launched ad spend.
- Visual editing and some ad changes happen in the web app (`open_editor` / links in tool results).

## Requirements

- A Get Shouting account (subscription or trial).
- Channels connected in Get Shouting for what you publish or send.

## Sample prompts

- Write an Instagram post announcing our new spring menu.
- Draft this month’s newsletter about our new product line.
- How are my social posts doing this month?

## Links

- Help: https://www.getshouting.app/help/ai-assistants
- Setup guide: https://www.getshouting.com/resources/howto/how-to-connect-ai-assistants/
- Privacy: https://getshouting.com/legal/privacy-policy.html
- Terms: https://www.getshouting.com/legal/terms-of-use.html
- Support: support@getshouting.com

## Maintainers

Canonical source: `integrations/gemini-cli-extension/` in the SHOUTapp repo. After changing `httpUrl` or user-facing copy, bump `version` here, copy files to this public repo, and publish GitHub Release `v{version}` — see [SYNC.md](SYNC.md).