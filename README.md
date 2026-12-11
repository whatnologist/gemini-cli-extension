# Get Shouting extension for Gemini CLI

Get Shouting let's you create and publish multi-channel marketing campaigns: social posts, paid ads, email, SMS, CRM and analytics. From fully agentic to fully manual, you always have control.

Remote MCP server (OAuth, **50** tools): `https://www.getshouting.app/api/mcp`. Your assistant writes copy; Get Shouting validates, saves, and publishes or schedules only after you confirm.

## What is Get Shouting?

Get Shouting let's you create and publish multi-channel marketing campaigns: social posts, paid ads, email, SMS, CRM and analytics. From fully agentic to fully manual, you always have control.

## How to use Get Shouting?

Follow this README to install the extension and add its MCP configuration to Gemini CLI (or use the MCP config block below for other clients).

### Gemini CLI

```bash
gemini extensions install https://github.com/whatnologist/gemini-cli-extension
```

Start `gemini`. The first time a Get Shouting tool runs, a browser opens for sign-in and OAuth approval. No API keys are stored in this extension.

### Cursor or VS Code (same remote server)

- **Cursor:** [Install Get Shouting MCP](cursor://anysphere.cursor-deeplink/mcp/install?name=get-shouting&config=eyJ1cmwiOiJodHRwczovL3d3dy5nZXRzaG91dGluZy5hcHAvYXBpL21jcCJ9)
- **VS Code:** [Install Get Shouting MCP](vscode:mcp/install?%7B%22name%22%3A%22get-shouting%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.getshouting.app%2Fapi%2Fmcp%22%7D)

Review the [setup guide](https://www.getshouting.com/resources/howto/how-to-connect-ai-assistants/) and [in-app help](https://www.getshouting.app/help/ai-assistants) before enabling production publishes or spend.

## MCP configuration

```json
{
  "mcpServers": {
    "get-shouting": {
      "type": "http",
      "url": "https://www.getshouting.app/api/mcp"
    }
  }
}
```

Optional client hint: `https://www.getshouting.app/api/mcp?client=gemini-cli`

**Public read-only tools (no OAuth, no `Authorization` header):** `https://www.getshouting.app/api/mcp/public` — platform specs, ad budget guidance, Marketing Academy search. Use `/api/mcp` when you are ready to publish, send, or spend.

## Key features of Get Shouting

- Create agentic or one-off multi-channel marketing campaigns from your URLs, connected store, or documents
- Social posting across 10 platforms including TikTok, Instagram, Facebook, Pinterest, and YouTube
- Paid social ads and post boosts
- Email blasts
- SMS blasts
- Automated CRM and segmentation
- Actionable Analytics that show detailed performance and ROAS
- Visual editing
- Fully Agentic to fully manual, you always have control

## Use cases of Get Shouting

- Digital Marketing of any Product, Service, Store, or Business
- Connect an MCP-compatible client to this repository's service.
- Review the README-backed setup before enabling it in production.

## FAQ from Get Shouting

- **Will this look like AI Marketing slop?** No. We generate your marketing materials from your source materials, using your images and videos, so you always look and sound authentic.
- **Can I visually edit and control the layout of posts, emails, and Ads?** Yes.
- **Can I use my own marketing creative?** Yes. You can import from Canva, Google Drive, or direct upload.
- **Is there a full agentic mode?** Yes. You can create an Agentic Campaign that self-improves every 2 weeks.
- **Are there spend gates?** Yes. Every paid ad or send requires your approval.
- **Does Get Shouting work for teams?** Yes. We scale with your organization and have role and permissions management built in.
- **Is Get Shouting free?** No. You get a 14 day free trial. After that, you need to subscribe to maintain full functionality.

### Where is the source code for Get Shouting?

This repository (`https://github.com/whatnologist/gemini-cli-extension`) is the Gemini CLI install bundle and documentation. The hosted MCP service runs at `https://www.getshouting.app/api/mcp`.

### Does Gemini CLI Extension include a standard MCP config?

Yes. The **MCP configuration** JSON block above matches the remote server URL. `gemini-extension.json` in this repo sets the same `httpUrl` for Gemini CLI.

## Sample prompts

- Write an Instagram post announcing our new spring menu.
- Draft this month’s newsletter about our new product line.
- How are my social posts doing this month?

## Links

- Help: https://www.getshouting.app/help/ai-assistants
- Privacy: https://getshouting.com/legal/privacy-policy.html
- Terms: https://www.getshouting.com/legal/terms-of-use.html
- Support: support@getshouting.com

## Maintainers

Canonical source: `integrations/gemini-cli-extension/` in the SHOUTapp app repo. Bump `version` in `gemini-extension.json`, copy files here, and publish GitHub Release `v{version}` — see [SYNC.md](SYNC.md).