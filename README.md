<p align="center">
  <img src="assets/logo.png" alt="Upstack Data" width="96" height="96">
</p>

<h1 align="center">Upstack Data MCP server</h1>

<p align="center">Ad tracking and attribution for online commerce.</p>

<p align="center">
  <a href="https://cursor.com/install-mcp?name=upstack-data&config=eyJ1cmwiOiJodHRwczovL2FwaS51cHN0YWNrZGF0YS5jb20vYXV0aC9tY3AifQ%3D%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add to Cursor" height="32"></a>
  <a href="https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522upstack-data%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.upstackdata.com%252Fauth%252Fmcp%2522%257D"><img src="https://img.shields.io/badge/VS_Code-Install_server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white" alt="Install in VS Code" height="32"></a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.upstackdata/upstack-data"><img src="https://glama.ai/mcp/connectors/com.upstackdata/upstack-data/badges/score.svg" alt="Upstack Data MCP connector"></a>
</p>

This is the official MCP server for [Upstack Data](https://www.upstackdata.com). Upstack Data does server-side tracking, identity resolution and multi-touch attribution for Shopify and DTC brands, and forwards deduplicated conversions to Meta, Google, TikTok and Klaviyo.

The server lets an AI app such as Claude, ChatGPT or Cursor read your store's Upstack data and work with your dashboards. Ask which channels and campaigns drove orders, how cohorts retain, where shoppers drop out of a funnel, or have it build a dashboard for you.

This repository holds the documentation and registry files for the hosted server. The server itself runs at Upstack; there is nothing to install or run locally.

## What do I need?

- An Upstack Data account with your store connected. New accounts get a 21-day free trial with no credit card. See [pricing](https://www.upstackdata.com/pricing).
- Owner or admin access to the store in Upstack.
- An AI app that supports remote MCP servers over Streamable HTTP with OAuth.

## What is the server URL?

```
https://api.upstackdata.com/auth/mcp
```

| | |
|---|---|
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 with PKCE (S256). Dynamic client registration and client ID metadata documents are supported. |
| Authorization server | `https://api.upstackdata.com/auth` |
| JWKS | `https://api.upstackdata.com/auth/.well-known/jwks.json` |
| Official MCP Registry | `com.upstackdata/upstack-data` (version 1.0.0) |

## How does sign-in work?

You don't need an API key. When you add the server:

1. Your AI app opens an Upstack sign-in page in your browser.
2. Sign in with your Upstack login.
3. Pick the store or stores to connect (up to 10). To let the AI app make public share links to your dashboards, tick that option. It's off unless you tick it.
4. Approve. Your browser returns to the AI app, and the Upstack tools are ready.

The connection can read your store's analytics, costs and dashboards, and can edit dashboards. It can make public share links only if you ticked that option. To change it, connect again. To disconnect, remove the server in your AI app.

## How do I add it to Claude?

### Claude (claude.ai and the Claude Desktop app)

1. Go to **Customize → Connectors**.
2. Click **+ Add**, then **Add custom connector**.
3. Enter `Upstack Data` as the name and `https://api.upstackdata.com/auth/mcp` as the URL.
4. Under authentication, choose **Sign in now**, then sign in to Upstack.

On Team and Enterprise plans, an owner adds it first under **Organization settings → Connectors → Add → Custom → Web**. Members then click **Connect** next to it in **Customize → Connectors**.

### Claude Code

```bash
claude mcp add --transport http upstack-data https://api.upstackdata.com/auth/mcp
```

Add `--scope user` to use it in every project. Then run `/mcp` inside Claude Code, pick `upstack-data` and sign in.

## How do I add it to Cursor?

Click **Add to Cursor** at the top of this page, or open this link in a browser where Cursor is installed:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=upstack-data&config=eyJ1cmwiOiJodHRwczovL2FwaS51cHN0YWNrZGF0YS5jb20vYXV0aC9tY3AifQ==
```

Or add it to `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "upstack-data": {
      "url": "https://api.upstackdata.com/auth/mcp"
    }
  }
}
```

Cursor asks you to sign in the first time it connects.

## How do I add it to VS Code?

Click **Install in VS Code** at the top of this page. Or run **MCP: Add Server** from the Command Palette, choose **HTTP** and enter `https://api.upstackdata.com/auth/mcp`.

To add it by file, put this in `.mcp.json` at the root of your workspace:

```json
{
  "mcpServers": {
    "upstack-data": {
      "type": "http",
      "url": "https://api.upstackdata.com/auth/mcp"
    }
  }
}
```

Older setups that use `.vscode/mcp.json` take the same entry under a top-level `"servers"` key instead of `"mcpServers"`. VS Code opens a browser to sign in the first time it connects.

## How do I add it to Windsurf?

Windsurf's MCP docs now point to Devin Desktop, which reads `~/.config/devin/mcp_config.json` (on Windows, `%APPDATA%\devin\mcp_config.json`):

```json
{
  "mcpServers": {
    "upstack-data": {
      "url": "https://api.upstackdata.com/auth/mcp",
      "transport": "http"
    }
  }
}
```

It asks you to sign in the first time you use a tool.

## How do I add it to ChatGPT?

1. Go to [chatgpt.com/plugins](https://chatgpt.com/plugins) and click **+**.
2. Click **Add custom MCP server**.
3. Enter `Upstack Data` as the name and `https://api.upstackdata.com/auth/mcp` as the **Server URL**.
4. Choose **OAuth** for authentication.
5. Check **I understand and want to continue**, then click **Create as a plugin**.
6. Install it, sign in, and type **@** in a conversation to use it.

Custom MCP servers are available on ChatGPT Business, Enterprise and Edu on the web. On Business, only admins and owners can add one.

## How do I add it to Gemini CLI?

```bash
gemini mcp add --transport http upstack-data https://api.upstackdata.com/auth/mcp
```

Add `-s user` to use it in every project. Or add it to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "upstack-data": {
      "httpUrl": "https://api.upstackdata.com/auth/mcp"
    }
  }
}
```

Then run `/mcp auth upstack-data` and sign in.

## What tools does it have?

If you connected more than one store, call `list_stores` first and pass `storeId` to the tools that take it. The dashboard tools, `query_funnel`, `list_dashboard_widget_types` and `get_dashboard_defaults` take no `storeId` and work on the first store you connected.

Dates are `YYYY-MM-DD`, both ends included, and read in UTC unless you pass `timezone`.

| Tool | What it does | Required inputs | Optional inputs | Access |
|---|---|---|---|---|
| `list_stores` | Lists the stores on this connection, first connected store first. | | | Read |
| `get_account` | Returns the store's account name, owners, admins and plan. | | `storeId` | Read |
| `list_measures` | Finds measure ids for the query tools, by keyword or category. | | `search`, `category`, `detail`, `storeId` | Read |
| `list_filters` | Lists the filter fields the query tools accept, with types and operators. | | `search`, `detail`, `storeId` | Read |
| `query_metrics` | Measures over time, split by up to 5 dimensions, with change versus a comparison period. | `measures`, `granularity`, `dateStart`, `dateEnd` | `dimensions`, `filter`, `compareStart`, `compareEnd`, `timezone`, `currency`, `storeId` | Read |
| `query_attribution` | Credits orders or events to UTM sources, campaigns, ad sets or ads under an attribution model, lookback window and cash or accrual accounting. `comparisons` adds up to 2 more models, each with its own window and accounting, to the same rows. `breakdown` `product` splits report rows by product (or one product by variant), with the rows' `rowKey` and `drillKeys` from the report. | `dimension`, `dateStart`, `dateEnd`, `model`, `window` | `accountingMode`, `comparisons`, `measures`, `valueSource`, `conversionEvent`, `orderSettings`, `ltvFirstOrder`, `filter`, `page`, `pageSize`, `breakdown`, `rows`, `productKey`, `breakdownLimit`, `breakdownOffset`, `timezone`, `currency`, `storeId` | Read |
| `query_cohorts` | Groups customers by first-order period, with revenue, retention, margin or lifetime value in each later period. | `measures`, `granularity`, `dateStart`, `dateEnd` | `filter`, `timezone`, `currency`, `storeId` | Read |
| `query_funnel` | Counts events, sessions or people at each of 2 to 8 event steps, as totals, a trend, or time to convert. | `steps`, `dateStart`, `dateEnd` | `splitBy`, `splitValues`, `splitLimit`, `link`, `stepOrder`, `windowDays`, `view`, `trendGranularity`, `timeToConvert`, `filter`, `timezone` | Read |
| `query_channel_details` | Lists ad accounts, campaigns, ad sets or ads, with their metrics when you give measures and dates. | `granularity` | `dimensions`, `dateStart`, `dateEnd`, `measures`, `filter`, `limit`, `offset`, `sortBy`, `sortDirection`, `timezone`, `currency`, `storeId` | Read |
| `query_ads` | Lists ads across platforms with their campaign and ad set, with ad-platform metrics when you give measures and dates. | | `measures`, `dateStart`, `dateEnd`, `compareDateStart`, `compareDateEnd`, `filter`, `limit`, `offset`, `sortBy`, `sortDirection`, `timezone`, `currency`, `storeId` | Read |
| `get_order_settings` | Returns which orders count (pending, voided, exclusions) and how refunds are dated. Pass it to `query_attribution` to match the web app. | | `storeId` | Read |
| `get_reporting_targets` | Returns the store's targets per measure and period. | | `storeId` | Read |
| `get_costs` | Returns the store's cost settings: product cost override, order, gateway, shipping, variable and fixed costs. | | `type`, `storeId` | Read |
| `search_products` | Searches products by title, SKU or variant and returns their ids. | | `query`, `pageSize`, `cursor`, `storeId` | Read |
| `get_product_cost` | Returns the cost breakdown for one product variant. | `productId`, `variantId` | `storeId` | Read |
| `list_dashboard_views` | Lists saved dashboard views. | | `type`, `storeId` | Read |
| `get_dashboard_view` | Returns one dashboard view with its widgets, measures and settings. | `dashboardViewId` | `storeId` | Read |
| `list_dashboard_widget_types` | Lists every widget type with its inputs, styles, sizes and display options. | | | Read |
| `get_dashboard_defaults` | Returns the view that opens first for each kind of board. | | | Read |
| `list_column_presets` | Lists the store's saved column presets for the Attribution table, in menu order. | `table` | `storeId` | Read |
| `save_column_preset` | Adds a column preset, or with `columnPresetId` renames it, replaces its columns or moves it. | | `columnPresetId`, `table`, `name`, `columns`, `order`, `storeId` | Write |
| `delete_column_preset` | Deletes a column preset from everyone's columns menu. Can't be undone. | `columnPresetId` | `storeId` | Write, can overwrite |
| `build_dashboard_view` | Creates a dashboard view and adds its sections and widgets in one call. With `type` `attribution_view` it saves an Attribution report view. | `name`, `edits` | `type`, `view` | Write |
| `edit_dashboard_view` | Applies up to 50 edits to a view: add, move, resize or remove widgets and sections, and change board settings, including its name, description, favourite and list position. All apply or none do. Attribution tables take a model, window, accounting, up to 2 comparisons and a product breakdown. On an Attribution report view, `set_view` also saves the report's level, value source, conversion event, drilldown and breakdown. | `dashboardViewId`, `edits` | | Write, can overwrite |
| `undo_dashboard_view_edit` | Reverts the last agent change to a view, one step per call. | `dashboardViewId` | | Write, can overwrite |
| `copy_dashboard_view` | Saves a copy of a view as a new view. | `dashboardViewId` | `name` | Write |
| `delete_dashboard_view` | Deletes a view and all its widgets. This can't be undone. | `dashboardViewId` | | Write, can overwrite |
| `set_default_dashboard_view` | Makes a view the one that opens first for its kind of board. | `dashboardViewId` | `type` | Write, can overwrite |
| `get_dashboard_view_share` | Returns a view's public share link status, who made it and its settings. Never the link itself. Needs the public share links option. | `dashboardViewId` | | Read |
| `share_dashboard_view` | Turns a view's public share link on or off, gives it a new link, or changes its expiry, what visitors can change and its locked filters. The link is shown once. Passwords are set in Upstack, not here. Needs the public share links option. | `dashboardViewId`, `action` | `settings` | Write, can overwrite |
| `submit_feedback` | Sends a bug report, feature request or feedback to the Upstack team. A report you ask for is saved as a draft you review and send yourself. | `type`, `title`, `description`, `reportedBy` | `expected`, `actual`, `steps`, `toolName`, `errorMessage`, `storeId` | Write |

"Read" tools carry `readOnlyHint: true`. "Write, can overwrite" tools carry `destructiveHint: true`.

## What can I ask?

- "Which channel drove the most first-time purchases in the last 30 days?"
- "Show ROAS by Meta campaign for last month, last click with a 7-day window."
- "How does 90-day lifetime value compare across monthly customer cohorts this year?"
- "Where do shoppers drop off between viewing a product, adding to cart and buying this week? Split it by device."
- "Build me a dashboard with revenue, orders, ad spend and ROAS for the last 7 days."

## Where do I get help?

- Docs: [docs.upstackdata.com](https://docs.upstackdata.com)
- Pricing: [upstackdata.com/pricing](https://www.upstackdata.com/pricing)
- Privacy policy: [upstackdata.com/privacy](https://www.upstackdata.com/privacy)
- Terms: [upstackdata.com/terms](https://www.upstackdata.com/terms)
- Support: success@upstackdata.com
- Security reports: see [SECURITY.md](SECURITY.md)

## License

The documentation and configuration in this repository are under the [MIT License](LICENSE). The Upstack Data service is covered by its [terms](https://www.upstackdata.com/terms).
