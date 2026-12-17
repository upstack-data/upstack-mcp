---
name: upstack-data
description: Query Upstack Data attribution, metrics, funnels, cohorts and dashboards for a connected Shopify or DTC store. Use when the user asks which channels or campaigns drove orders, how cohorts retain, where shoppers drop off, or wants a dashboard built.
---

If the Upstack Data server is not connected, ask the user to connect it in Integrations and sign in with OAuth. No API key is required.

If more than one store is connected, call `list_stores` first and pass `storeId` to the tools that take it. Dashboard tools, `query_funnel`, `list_dashboard_widget_types` and `get_dashboard_defaults` take no `storeId` and work on the first store connected.

Use the query tools that match the question:

- `query_metrics` for measures over time, split by dimensions, with an optional comparison period.
- `query_attribution` for crediting orders or events to UTM sources, campaigns, ad sets or ads.
- `query_cohorts` for customers grouped by first-order period, including revenue, retention, margin or lifetime value.
- `query_funnel` for sessions or people reaching each step of a funnel.
- `query_channel_details` or `query_ads` for ad accounts, campaigns, ad sets or ads and their metrics.

Call `list_measures` and `list_filters` when you need measure ids or filter fields. Dates are `YYYY-MM-DD`, both ends included, and read in UTC unless a `timezone` is passed.

To create or change a dashboard, use `list_dashboard_views`, `get_dashboard_view`, `list_dashboard_widget_types`, `get_dashboard_defaults`, `build_dashboard_view`, `edit_dashboard_view`, `copy_dashboard_view`, `undo_dashboard_view_edit`, `delete_dashboard_view` or `set_default_dashboard_view` as appropriate. Write tools can overwrite or delete views; confirm before a destructive edit.

To share a dashboard publicly, use `get_dashboard_view_share` and `share_dashboard_view`. They work only if the user allowed public share links when connecting. Ask before making a link anyone can open, and show the link exactly as returned: it isn't shown again.

Do not invent metrics, certifications, customer counts or funding. If a tool returns an error, report it and, for product feedback, use `submit_feedback` only when the user asks.
