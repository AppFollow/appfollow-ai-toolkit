# Read-only tools

If your MCP host lets you allow specific tools, these are the ones that only read — no write, no
confirmation token minted. See your host's own documentation for how to apply an allowlist; this
toolkit does not set one for you.

| Tool | Purpose |
|---|---|
| `whoami` | identity / session check |
| `get_server_info` | deployed build sha + liveness |
| `get_credits` | remaining credit balance |
| `list_collections` | list the account's collections |
| `list_apps` | list tracked apps |
| `get_reviews` | paged raw reviews (one collection per call, or one app in it) |
| `get_reviews_summary` | numeric review aggregate |
| `get_reviews_filter_values` | distinct values of one review filter (app versions, device versions, device names) |
| `get_feedback_hub_feed` | paged Feedback Hub items (Steam, Reddit, custom sources) |
| `get_feedback_hub_extra_keys` | extra key paths of Feedback Hub items |
| `get_reviews_ai_summary` | AI bullet summary of reviews |
| `reviews_semantic` | per-review tags + sentiment |
| `list_reply_agents` | reply agents of the account |
| `get_agents_performance` | the Agent Performance export as JSON |
| `get_agents_kpi` | one agent KPI with the previous period |
| `get_agents_breakdown` | one agent breakdown or series |
| `get_automation_performance` | automation rule reports |
| `get_ratings_history` | daily/total ratings series |
| `get_gp_console_ratings` | Google Play Console ratings |
| `get_rankings` | category rank |
| `get_keywords` | ranks, scores, search downloads or names of the tracked keywords |
| `get_keyword_rank_history` | daily ranks of named tracked keywords |
| `research_keywords` | ranks and scores of named, recommended or another app's keywords |
| `localize_keywords` | translations of tracked keywords into another country's language, with popularity and difficulty there |
| `list_keywords` | retiring: use `get_keywords` |
| `aso_search_results` | SERP results / own card |
| `aso_search_suggestions` | keyword suggestions |
| `aso_search_ads_recommendations` | Search Ads recommendations (App Store) |
| `aso_featured_apps` | deprecated: answers `TOOL_DEPRECATED`, use `get_app_featuring` |
| `get_listing_changes` | store listing changes of tracked apps |
| `get_in_app_events` | in-app events of tracked apps |
| `get_app_featuring` | store featuring of tracked apps |
| `get_custom_listing_changes` | custom store listing changes of tracked Google Play apps |
| `get_custom_listings` | the current custom listings of one app |
| `get_aso_report_app_store` | App Store ASO report |
| `get_aso_report_gdc_google_play` | Google Play ASO report |

## Not on this list

The eight `*_preview` tools mint a live confirmation token that authorizes a write; the eight write
tools (`add_app`, `remove_app`, `add_collection`, `add_keywords`, `remove_keywords`,
`reply_to_review`, `report_review_concern`, `import_reviews`) consume that token and perform the
write. Neither half is read-only. `edit_keywords` and its preview are deprecated and answer
`TOOL_DEPRECATED`. `submit_feedback` writes feedback. Purposes and arguments are in
`references/tool-map.md`, prices in `references/costs.md`.
