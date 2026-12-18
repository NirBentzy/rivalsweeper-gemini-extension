# RivalSweeper Signals for Gemini

Competitive intelligence for ecommerce brands, inside Gemini CLI, Antigravity, the Gemini app and Gemini Enterprise.

[RivalSweeper](https://www.rivalsweeper.com) tracks your competitors' websites, promotions, prices, ads and news. This extension connects Gemini to the RivalSweeper Signals MCP server (`https://mcp.rivalsweeper.com/mcp`), so you can ask things like:

- "What did my competitors change this week?"
- "Which promotions and coupons are my rivals running right now?"
- "How deep are my closest competitor's discounts compared with mine?"
- "Which Meta ads did my rivals keep running, and which did they stop?"
- "Compare my AI-readiness score with my closest competitors."

You sign in with your RivalSweeper account (OAuth). There is no API key to create or paste. Answers cover your own site and the competitors you track in RivalSweeper.

## Gemini CLI

```bash
gemini extensions install https://github.com/NirBentzy/rivalsweeper-gemini-extension
```

Then start Gemini CLI and sign in once:

```
/mcp auth rivalsweeper
```

A browser window opens. Sign in with your RivalSweeper account, then ask Gemini about your competitors. `/mcp` shows the server and its tools.

Prefer not to install an extension? Add the server directly:

```bash
gemini mcp add --transport http rivalsweeper https://mcp.rivalsweeper.com/mcp
```

## Antigravity (CLI and IDE)

```bash
agy mcp add rivalsweeper https://mcp.rivalsweeper.com/mcp
```

Then open `/mcp`, select `rivalsweeper` (it shows "Auth Needed"), press Enter and choose **Authenticate**. This repository is also an Antigravity plugin (`plugin.json`, `mcp_config.json`, `rules/AGENTS.md`): clone it and run `agy plugin install ./rivalsweeper-gemini-extension`.

## Gemini app (gemini.google.com)

Google lets people in the US with a personal Google account add a custom app by its MCP URL. On gemini.google.com (web), go to **Settings** > **Connected Apps** > **Add a custom app**, enter `https://mcp.rivalsweeper.com/mcp`, click **Next** and sign in with your RivalSweeper account. See [Google's help page](https://support.google.com/gemini/answer/17209137) for who can use custom apps.

## Gemini Enterprise and Gemini Team

An admin adds RivalSweeper once for the whole company: [step-by-step guide](docs/gemini-enterprise.md).

## What you get

Read-only tools for competitor moves, active promotions and coupons, prices and discount depth, Meta and Google ads, new products and pages, bestsellers by review growth, homepage changes, news and events, hiring, technology stack, customer reviews, AI-readiness and how AI models describe a brand, plus predicted competitor moves. Two tools send a request to RivalSweeper: track a new competitor, or report missing data. If you sign in with "Read only", those two are hidden.

The full, current tool list is on the [RivalSweeper MCP page](https://www.rivalsweeper.com/features/rivalsweeper-mcp).

## Plans

Each answer with data uses 1 call from your RivalSweeper plan; answers with no data are free. The 14-day free trial includes 200 calls. [See plans](https://www.rivalsweeper.com/pricing). Building without a RivalSweeper plan? Use a [prepaid API key](https://www.rivalsweeper.com/solutions/signals-api).

## Privacy and security

- OAuth 2.1 with PKCE; access is read-only on request (scope `signals:read`), and you can revoke it any time.
- Data covers only your company's site and the competitors it tracks. Another company's data is never reachable.
- [Privacy policy](https://www.rivalsweeper.com/privacy) · [Terms](https://www.rivalsweeper.com/terms) · [Security](https://www.rivalsweeper.com/security)

## Support

support@rivalsweeper.com

## License

MIT. This repository holds configuration and documentation only; the RivalSweeper service has its own [terms](https://www.rivalsweeper.com/terms).
