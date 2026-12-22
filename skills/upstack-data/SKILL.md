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
- `query_funnel` for events, sessions or people at each step of a funnel.
- `query_channel_details` or `query_ads` for ad accounts, campaigns, ad sets or ads and their metrics.

Call `list_measures` and `list_filters` when you need measure ids or filter fields. Dates are `YYYY-MM-DD`, both ends included, and read in UTC unless a `timezone` is passed.

To create or change a dashboard, use `list_dashboard_views`, `get_dashboard_view`, `list_dashboard_widget_types`, `get_dashboard_defaults`, `build_dashboard_view`, `edit_dashboard_view`, `copy_dashboard_view`, `undo_dashboard_view_edit`, `delete_dashboard_view` or `set_default_dashboard_view` as appropriate. Write tools can overwrite or delete views; confirm before a destructive edit. Lay a dashboard out by the composition guide at the end of this skill, and fix every warning a build or edit returns before you reply.

To share a dashboard publicly, use `get_dashboard_view_share` and `share_dashboard_view`. They work only if the user allowed public share links when connecting. Ask before making a link anyone can open, and show the link exactly as returned: it isn't shown again.

Do not invent metrics, certifications, customer counts or funding. If a tool returns an error, report it and, for product feedback, use `submit_feedback` only when the user asks.

# Dashboard composition guide

A board answers one request for one reader. Decide both before adding widgets.

## Order

1. Headline: 4 or 6 sparklines in one row, the numbers the reader checks first.
2. Why: charts three to a row that explain the headline.
3. Where: one table of channels, campaigns or products.
4. Detail: 2 or 3 smaller widgets, such as a top list, a funnel or a split.

Use 8 to 14 widgets in 3 to 5 sections, and never more than 16. A request with several questions gets a section for each. More than that is a second board.

The first screen of a laptop shows about 13 rows. Put the headline row and one full row of charts there.

## Board settings

A new board opens at full width, compact, on the last 30 days compared with the 30 days before. Change these only when the reader asks for it.

## Rows

- The board has 24 columns. The widths on a row add up to 24: 6 x 4, 4 x 6, 8 + 8 + 8, 12 + 12 or 16 + 8.
- Widgets on a row share one height.
- A narrow widget never sits alone. Widen it, or move it next to another.
- Headline tiles are 3 rows, charts and rankings 5, tables 7 or 8.

## Sizes

Columns x rows, the default first. Leave the size out of an edit to get the default, or set `columns` and `rows` in `placement`.

| Widget | Best for | Sizes | Avoid | A dimension |
|---|---|---|---|---|
| kpi | One number whose trend means nothing. | 4x2, 6x2 | More than 3 rows: the rest is empty. |  |
| sparkline | A headline number with its trend, 4 or 6 to a row. | 4x3, 6x3 | 2 rows: the line disappears. |  |
| line | One metric over time. | 8x5, 12x5, 24x6 | Under 5 rows: the axes disappear. | One series per value. |
| bar | One metric per period, or ranked by a dimension. | 8x5, 12x5, 24x6 | Under 5 rows: the axes disappear. | One bar per value, largest first. |
| area | One metric over time, stacked when split. | 8x5, 12x5, 24x6 | Under 5 rows: the axes disappear. | One series per value. |
| dimensionTable | Two metrics over time with a figure for each. | 8x5, 12x5, 12x7 | Full width, unless it is the only chart on its row. |  |
| dualLine | An amount against a rate, such as spend and ROAS. | 8x5, 12x5, 12x7 | Full width, unless it is the only chart on its row. |  |
| combo | Two amounts together, such as revenue as bars and spend as a line. | 8x5, 12x5, 12x7 | Full width, unless it is the only chart on its row. |  |
| indexed | Whether two metrics of different sizes move together. | 8x5, 12x5, 12x7 | Full width, unless it is the only chart on its row. |  |
| ratio | One metric divided by another over time. | 8x5, 12x5 | 7 rows: three value cards leave little room for the line. |  |
| periodCompare | Two metrics against the period before. | 8x5, 12x5, 12x7 | Full width, unless it is the only chart on its row. |  |
| cumulative | Running totals across the period. | 8x5, 12x5, 12x7 | Full width, unless it is the only chart on its row. |  |
| correlation | How one metric changes as another does. | 8x5, 12x5, 12x7 | Full width, unless it is the only chart on its row. | One point per value. |
| heatmap | When something happens: day of week by hour. | 24x8 | Half width for hours, or under 8 rows: hours or Sunday are cut off. | Two dimensions make the rows and columns. |
| treemap | Shares of many values at once. | 12x5, 12x7 |  | One tile per value. |
| attributionTable | Sources, campaigns, ad sets and ads with spend and attributed results. One per board: readers switch level on the table. | 24x8, 24x10 | Products, and anything narrower than 24 columns. | The level it opens on. |
| table | Several metrics for each product, country, customer type or period. | 24x7, 12x7 | More than 4 metrics at half width. | One row per value. Unset: one row per period. |
| dailyTable | Two metrics day by day. | 12x6, 12x9 | 5 rows: only two days fit. |  |
| funnel | How many people reach each step. | 8x6, 12x7 | Under 6 rows: no headline. More than 5 steps under 12 columns: no headline, one line per step. `chart.showDetails` under 24x10: the table scrolls. |  |
| funnelTable | Step counts and rates, split by a field such as device. | 24x6 |  |  |
| timeToConvert | How long people take between two steps. | 12x8 | Leaving `funnel.time` out: the widget stays empty without the two steps. |  |
| sessionList | The sessions behind a funnel. | 24x10 | Adding it to a board: boards don't draw it yet. Clicking a step of a funnel opens its sessions. |  |
| pie | Shares of a total in up to 6 parts. | 8x5, 12x5 | Under 5 rows: the key drops values. | One slice per value. |
| gauge | One number against a target. | 4x5, 6x5 | Anything wider than 8 columns. |  |
| podium | The top 3 products, with pictures. | 8x5, 12x5 | Under 5 rows: pictures are cropped. | What is ranked. |
| text | One line of context at the top of a board. | 24x1 | Explaining a widget that a better title would explain. |  |
| banner | One notice at the top of a board. | 24x1 | The middle of a board. |  |
| group | Widgets that belong together inside a section. | 24x14 | Using it where a section would do. |  |
| divider | A line or heading between rows. | 24x1 | Splitting topics: use a section. |  |
| spacer | Empty space on purpose. | 4x3 | Filling a gap: widen a widget. |  |
| topList | A ranking by one metric, such as top products. | 8x5, 12x5, 8x7 |  | What is ranked. |
| progress | One metric against a goal for the period. | 8x3 | Leaving the goal unset. |  |
| shareBar | A split of 2 to 5 parts in little space, such as new and returning. | 8x4, 12x4 | 3 rows: the labels disappear. | One part per value. |
| keyFigures | Several small numbers on one line. | 24x2 | Repeating the headline tiles. |  |
| alert | A message that shows when a metric crosses a limit. | 12x2, 24x2 |  |  |
| insight | A short written finding with up to a few figures. | 12x3 | Findings that go out of date with the next day of data. |  |
| tabs | Views of one subject the reader switches between. | 12x7 | Hiding a number the reader needs first. |  |
| metricMix | Shares made of separate metrics, such as cost lines. | 8x5, 12x5 | Under 5 rows: the key drops values. |  |
| statusList | Checks that pass or fail against a limit. | 8x5 |  |  |
| statement | A profit and loss statement. One per board. | 24x17 | Putting it next to another widget. |  |
| map | Where live visitors are. | 16x10 |  |  |
| recordList | Single orders, customers or conversions. | 24x7, 12x7 |  |  |
| eventList | Events as they arrive, beside a map. | 8x10 |  |  |

## Choosing

- Rank products with topList or table and dimension product. An attributionTable lists sources, campaigns and ads, never products.
- Use one attributionTable per board. Readers switch Source, Campaign, Ad set and Ad on the table.
- Don't show a measure twice in a section.
- Use one colour per metric family. Red and green mean bad and good.
- Ad sources are named Meta Ads and Google Ads in filters. Look up other values with the filter values list.

## Words

- A title is 1 to 4 words and names the metric: "New customer CPA".
- At 4 columns a title has room for 16 characters.
- A section title is 1 to 3 words.

## Before you finish

1. Fix every warning in the result: `arrange_row` sets a row's widths, `resize_widget` a height, `update_widget` a title.
2. Read the data of each filtered widget. An empty one has a wrong filter value.
