# Get Shouting

Get Shouting is a marketing platform for social posts, email, SMS, CRM journeys, paid ads (Meta, Google, TikTok), inbox, and analytics. This extension connects one remote MCP server at `https://www.getshouting.app/api/mcp` (**50** pinned tools): campaigns, social, email, SMS, journeys, ads, and analytics on a single URL.

Plan cross-channel campaigns and run social posts, email, SMS, CRM journeys, inbox replies, and paid ads plus marketing analytics. Your assistant writes copy; Get Shouting validates platform rules, saves drafts, and publishes or schedules only after the user confirms. Paid ads run in the user's own ad accounts on the schedule they approve.

## How the tools work

- Sign-in is OAuth. The first call opens a browser to sign in to Get Shouting and approve access.
- Call `get_me` first to find the user's brands; most tools need a `brandId`. Use `choose_workflow` when the user has not named a goal.
- List and read with `list_content` and `get_analytics` (pass `channel` for email, sms, paid, or survey); paid ads with `ads_get` and `ads_check` before `ads_publish`.
- Writing follows brief, then commit: a `*_brief` tool returns constraints and context, you write the copy, and a commit tool (`set_post_copy`, `set_email_blast`, `campaign_commit_materials`) validates and saves it. The server does not generate copy.
- Anything that publishes, sends, schedules, deletes, or spends is confirm, then commit: the first call returns a preview and a `confirmToken`. Show the preview to the user and call again with the token only after they approve.
- Results include an Open in Get Shouting link to the record in the web app. Use `open_editor` for connection steps and visual work.

## Public tools (no OAuth)

Read-only endpoint for specs and academy search: `https://www.getshouting.app/api/mcp/public` — no `Authorization` header. Tools include `get_platform_specs`, `get_ad_budget_guidance`, `search_marketing_academy`. Use `/api/mcp` for signed-in publish, send, and spend.

## Docs

- https://www.getshouting.app/help/ai-assistants
- https://www.getshouting.com/resources/howto/how-to-connect-ai-assistants/