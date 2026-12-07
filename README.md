# Mirra MCP server

Let your AI assistant check and improve your website with [Mirra](https://mirra.page). Ask Claude, ChatGPT, Cursor or any MCP client "what's new on my site?" and it reads your Mirra reports: page speed, SEO issues, AI search visibility, security, uptime and the fixes waiting for your OK.

- **Endpoint:** `https://app.mirra.page/api/mcp` (remote, Streamable HTTP)
- **Sign-in:** OAuth 2.1 with your Mirra account. You pick the workspace and whether the assistant may make changes. Nothing to install, no API key to paste.
- **Free:** the free plans cover one site per product. Paid plans raise the limits.

## Connect

**Claude (claude.ai and the desktop app):** Settings → Connectors → Add custom connector → paste `https://app.mirra.page/api/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http mirra https://app.mirra.page/api/mcp
```

**Cursor:** add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "mirra": { "url": "https://app.mirra.page/api/mcp" } } }
```

**ChatGPT:** Settings → Connectors → Create → paste the endpoint URL (developer mode).

The first call opens a Mirra sign-in page. Revoke access any time in Mirra under Settings → Account → Connected assistants.

## What it can do

Tools that only read work with any connection. Tools marked ✎ need the "make changes" permission on the sign-in page.

| Area | Tools |
|---|---|
| Quick checks on any public site | `check_speed`, `scan_security`, `get_brand`, `search_styles` |
| Your account | `account_status`, `capabilities`, `list_services`, `upgrade` |
| Add a site | `add_site` ✎ (every product on its free plan), `connect_service` ✎, `verify_install`, `try_page` ✎, `get_job` |
| What's new and what to decide | `whats_new`, `list_actions`, `approve_action` ✎, `skip_action` ✎, `site_report` |
| Search and AI search (Rank) | `rank_overview`, `rank_issues`, `rank_indexing`, `rank_ai_visibility`, `rank_fact_check`, `rank_citations`, `rank_demand`, `rank_results`, `rank_weekly`, `rank_page_gaps`, `rank_add_fix` ✎, `rank_draft_page` ✎ |
| Redesigns (Transform) | `transform_site` ✎, `preview_design`, `edit_design` ✎, `list_versions`, `restore_version` ✎, `buy_design` ✎, `get_order` |
| Alerts | `get_notifications`, `set_notifications` ✎ |

Prompts: `mirra_today` and `mirra_week` give a short daily or weekly rundown.

## Things to ask

- "How fast is example.com on mobile?"
- "What's new on my site this week?"
- "Which of my SEO issues should I fix first?"
- "Does ChatGPT recommend us when people ask for a coffee roaster in Exeter?"
- "Add shop.example.com to Mirra."

## Safety

The assistant never pays for anything: plans are bought in the browser. It can only make changes if you ticked "make changes" when you connected, and every change shows in Mirra. Text the tools read from websites is marked as untrusted data.

## Links

- Website: https://mirra.page
- Docs: https://app.mirra.page/docs
- Support: https://mirra.page/contact
