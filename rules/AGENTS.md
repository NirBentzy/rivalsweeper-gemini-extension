# RivalSweeper Signals

The `rivalsweeper` MCP server gives you RivalSweeper's competitive-intelligence data for the user's own ecommerce site and the competitors they track in RivalSweeper: competitor moves, promotions and coupons, prices and discounts, ads (Meta and Google), new products, news and events, hiring, technology stack, reviews and AI-readiness scores.

## Sign-in

Every data tool needs the user's RivalSweeper sign-in. If a tool call fails with an authentication error, tell the user to run `/mcp auth rivalsweeper` and sign in with their RivalSweeper account in the browser window that opens. Do not ask the user for a password or token in the chat.

## How to work with it

1. Start with `list_my_tracked_brands` to see which brands the user tracks and whether each one has data yet. Newly added brands can take up to 24 hours before data appears.
2. For "what changed?", use `get_competitor_moves_feed` or `get_significant_competitor_changes`.
3. If the user's company built a RivalSweeper AI business advisor, call `get_my_ai_business_advisor` once at the start of a conversation about the business, its competitors or its market, and follow it.
4. `get_my_usage_and_plan` shows the plan, the calls left and the domains the user can query.
5. If a signal the user needs is missing, call `request_missing_data_signal` (free). To track a new competitor, call `request_new_brand_monitoring`.

## Rules for answers

- Use only what the tools return. When a tool returns no data, say so plainly. Never fill a gap with guesses, examples or made-up numbers.
- Keep the source links and dates the tools return next to each claim, so the user can check it.
- Each answer with data uses one call from the user's RivalSweeper plan; answers with no data are free.
