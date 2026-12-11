# Get Shouting

Get Shouting let's you create and publish multi-channel marketing campaigns: social posts, paid ads, email, SMS, CRM and analytics. From fully agentic to fully manual, you always have control.

This extension connects one remote MCP server at `https://www.getshouting.app/api/mcp` (**50** pinned tools). Your assistant writes copy; Get Shouting validates platform rules, saves drafts, and publishes or schedules only after the user confirms. Paid ads run in the user's own Meta, Google, and TikTok ad accounts on the schedule they approve.

## Key features

- Agentic or one-off campaigns from URLs, connected store, or documents
- Social across 10+ platforms; paid ads and boosts; email and SMS blasts; CRM and segmentation; analytics and ROAS
- Visual editing; Canva, Google Drive, and direct upload
- Spend gates: every paid ad or send requires approval

## How the tools work

- OAuth on first use. Call `get_me` for brands; `choose_workflow` when the user has not named a goal.
- Brief → commit: `*_brief` tools return constraints; you write copy; commit tools validate and save. The server does not generate copy.
- Publish, send, schedule, delete, or spend: preview + `confirmToken`; commit only after user approval.
- `open_editor` and result links for visual work in the web app.

## Public tools (no OAuth)

`https://www.getshouting.app/api/mcp/public` — no `Authorization` header. Use `/api/mcp` for signed-in publish, send, and spend.

## Docs

- https://www.getshouting.app/help/ai-assistants
- https://www.getshouting.com/resources/howto/how-to-connect-ai-assistants/