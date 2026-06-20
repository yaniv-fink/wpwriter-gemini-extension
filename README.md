# WPWriter - Gemini CLI Extension

Manage your WordPress sites from [Gemini CLI](https://geminicli.com): create, edit, optimize, and publish content, generate images, and manage SEO, media, menus, plugins, and autoblogging - all in natural language.

WPWriter is **BYOK** (bring your own AI key) and connects to **your own** self-hosted WordPress sites with your own credentials.

> **Requirements (June 2026):** As of June 18, 2026, Gemini CLI serves **Enterprise / Gemini Code Assist** accounts and **API-key** authentication. Free, Google AI Pro, and Google AI Ultra individual accounts were discontinued for Gemini CLI - those users should use the [Antigravity CLI](https://antigravity.google), which imports your existing MCP servers (Antigravity support is on our roadmap).

## Install

```bash
gemini extensions install https://github.com/yaniv-fink/wpwriter-gemini-extension
```

On first use, Gemini CLI opens the WPWriter OAuth flow in your browser (no API key to copy/paste). After you authorize, the WPWriter toolset (~160 tools) is available in your session.

Verify it's connected:

```bash
gemini mcp list
```

Then just ask, e.g. *"List my WordPress sites"*, *"Create a draft post about 10 WordPress SEO tips for 2026"*, or *"Show SEO scores for all my posts."*

## How auth works

This extension uses WPWriter's hosted MCP server at `https://mcp.wpwriter.com/mcp` (Streamable HTTP). It supports **OAuth 2.0 with Dynamic Client Registration + PKCE**, and the manifest sets `oauth.enabled: true` so Gemini CLI registers itself and runs the browser login on first use - no pre-shared key.

The OAuth flow opens a browser and completes via a localhost redirect (fine for local/desktop CLI use). If you're headless/CI or prefer a static key, use the API-key method below.

### Alternative: API-key auth

Generate a `wpw_...` key in your WPWriter dashboard, then replace the `mcpServers` block with a static `Authorization` header (paste your real key in place of the placeholder):

```json
{
  "mcpServers": {
    "wpwriter": {
      "httpUrl": "https://mcp.wpwriter.com/mcp",
      "headers": { "Authorization": "Bearer wpw_PASTE_YOUR_KEY_HERE" },
      "timeout": 120000
    }
  }
}
```

## What you can do

WPWriter exposes **~160 tools** across your connected WordPress sites. Unlike a basic REST-API wrapper, it's AI-native: it writes complete articles, generates and places images, and scores your SEO - not just create/list posts.

**Content creation & editing**
- Generate complete, formatted articles to a target word count (headings, tables, FAQs, call-to-action blocks - clean HTML)
- Improve or rewrite existing posts; targeted edits or full content replace
- Create and manage posts and pages; save as draft, schedule, or publish

**AI image generation**
- Generate featured images and in-body images with AI, auto-embedded in the post
- Set the featured image; swap or replace images in existing content

**SEO**
- Per-post SEO scores and a site-wide SEO overview
- Generate meta descriptions; edit SEO titles and metadata
- Suggest internal links and find broken links; rankings & Search Console insights

**Automation & autoblogging**
- Topic queues with scheduled, automatic generation and publishing
- Editorial calendar and run history

**Media library**
- Browse, upload, and audit media; bulk-generate alt text and titles

**Site management**
- Categories, tags, menus, homepage and blog page
- Plugins, themes, settings, custom CSS, and site identity (logo, icon)
- Comments moderation, and WooCommerce products & categories

**Multi-site**
- Manage every WordPress site connected to your WPWriter account from one place

All in natural language - just ask.

## Links

- WPWriter: <https://www.wpwriter.com>
- MCP docs: <https://www.wpwriter.com/docs/mcp>
- Privacy: <https://www.wpwriter.com/privacy>
