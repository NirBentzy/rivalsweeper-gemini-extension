# Connect RivalSweeper Signals to Gemini Enterprise (or Gemini Team)

This guide is for the Google Cloud or Gemini admin who adds RivalSweeper to your company's Gemini. It takes about 10 minutes. After it's set up, each person signs in with their own RivalSweeper account the first time Gemini uses it. Their answers cover your company's site and the competitors you track in RivalSweeper.

Web version of this guide: https://www.rivalsweeper.com/features/rivalsweeper-mcp#gemini-enterprise

## What you need

- A Gemini Enterprise app (Google Cloud console) or a Gemini Team workspace (gemini.admin.google.com), and an admin role there. On Gemini Enterprise that's `roles/discoveryengine.editor`, plus `roles/orgpolicy.policyAdmin` if you need to change the org policies in step 2.
- A RivalSweeper plan for the people who will use it. Each answer with data uses 1 call from your plan.

## Step 1: Create your OAuth client (once)

Google's admin consoles ask for a Client ID and a Client Secret. Run this once from any terminal to create them. Replace `Your company` with your company name; it's what your people see on the RivalSweeper sign-in screen.

```bash
curl -X POST https://mcp.rivalsweeper.com/oauth/register \
  -H "Content-Type: application/json" \
  -d '{"client_name":"Gemini Enterprise - Your company","redirect_uris":["https://vertexaisearch.cloud.google.com/oauth-redirect"],"token_endpoint_auth_method":"client_secret_basic"}'
```

The response includes `client_id` and `client_secret`. Copy both now: the secret is shown only once. We store only a hash of it. If you lose it, run the command again and use the new pair.

The Client ID and Secret identify your Gemini connection. They don't give anyone data by themselves: every person still signs in with their own RivalSweeper account.

## Step 2: Allow custom MCP servers (Gemini Enterprise only)

An organization policy admin does this in the Google Cloud console, under IAM & Admin > Organization Policies:

1. Find **Disable custom MCP server connector for Gemini Enterprise**, click **Manage policy**, choose **Override parent's policy**, add a rule with enforcement **Off**, and click **Set policy**. The status should read "Not enforced".
2. If your organization limits connector egress (**Restrict egress domains for data connectors**, `discoveryengine.managed.allowedEgressFqdns`), add `mcp.rivalsweeper.com` to its allowed values.

## Step 3: Add the MCP server

### Gemini Enterprise

1. In the Google Cloud console, open **Gemini Enterprise** > **Apps** and pick your app.
2. Go to **Connected data stores** > **New data store**, search for **Custom MCP Server** and click **Add MCP server**.
3. Under authentication, choose **OAuth 2.0** and fill in:

   | Field | Value |
   |---|---|
   | MCP Server URL | `https://mcp.rivalsweeper.com/mcp` |
   | Authorization URL | `https://mcp.rivalsweeper.com/oauth/authorize` |
   | Token URL | `https://mcp.rivalsweeper.com/oauth/token` |
   | Client ID | the `client_id` from step 1 |
   | Client Secret | the `client_secret` from step 1 |
   | Scopes | `signals:read` (read only, recommended) or `signals` (also lets people ask Gemini to add a rival or request missing data) |
   | Enable PKCE Support | **On** (required) |
   | Use HTTP Basic Authentication | leave it on (off also works) |

4. Click **Verify Auth** and sign in with your RivalSweeper account. Then click **Continue**.
5. Optionally add a description, click **Continue**, name the data connector (for example "RivalSweeper") and click **Create**.
6. Wait until the state changes from **Creating** to **Active**. Then open **Actions**, click **Reload custom actions**, select the actions you want and click **Enable actions**. All RivalSweeper actions read data, except two that send a request to RivalSweeper: `request_new_brand_monitoring` (ask us to track a new rival) and `request_missing_data_signal` (report missing data).

### Gemini Team

1. Sign in to gemini.admin.google.com and go to **Library** > **Connectors** > **Add MCP Server**.
2. Name: `RivalSweeper`. Server URL: `https://mcp.rivalsweeper.com/mcp`.
3. Choose **OAuth 2.0** and fill in the same Client ID, Client secret, Authorization URL, Token URL and Scopes as in the table above. Turn on **Enable PKCE Support**.
4. Click **Verify**, sign in with your RivalSweeper account in the pop-up, wait for "Verified", then click **Create**.

## Step 4: Your people use it

Each person opens the Gemini Enterprise (or Gemini Team) web app and asks about a competitor, for example "What did my competitors change this week?". The first time, Gemini asks them to sign in to RivalSweeper. They sign in with their own RivalSweeper account and can tick "Read only".

## To remove it

Delete the data store (Gemini Enterprise) or turn off the connector (Gemini Team). To end one person's access, deactivate their user in RivalSweeper.

## Troubleshooting

- **"PKCE code_challenge is required"**: turn on **Enable PKCE Support**.
- **`invalid_client`**: the Client Secret doesn't match the Client ID. Paste them again, or create a new pair (step 1).
- **"redirect_uri does not match"**: the client from step 1 must have exactly `https://vertexaisearch.cloud.google.com/oauth-redirect`.
- **No data for a brand**: the person's company must track that brand in RivalSweeper. Newly added brands can take up to 24 hours.

Questions: support@rivalsweeper.com

## Sources (Google's own documentation)

- Gemini Enterprise, set up a custom MCP server: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server
- Override the custom MCP server constraint: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/override-constraint-for-custom-mcp-data-stores
- Allowed egress domains for data connectors: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/configure-allowed-egress-fqdns
- Gemini Team, add a custom MCP server: https://docs.cloud.google.com/gemini-enterprise/client/team/admin/custom-mcp-server
