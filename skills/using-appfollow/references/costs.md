# Credit costs

Source: `docs.api.appfollow.io/reference/methods-cost-and-availability`.

**Unit convention:** `N cr` = credits per successful request. Qualifiers: `/page` (per 100-row page),
`/review`, `/reply`, `+ M cr / D days` (an extra period-scoped charge), `per started D days (min N)`
(a date-range read: N cr for each started D days of the range, at least N). `0 cr` means exactly
zero — free. Plan-tier availability (which plan can call a tool at all) is a **separate axis** from
cost — it is never folded into the cost cell; see the per-row notes instead.

| Tool | Cost | Notes |
|---|---|---|
| `whoami` | 0 cr | MCP session check, not billed |
| `get_server_info` | 0 cr | MCP session check, not billed |
| `get_credits` | 0 cr | MCP session check, not billed |
| `list_apps` | 0 cr | |
| `list_collections` | 0 cr | |
| `get_reviews` | 12 cr / page (100 reviews) | Free plan sees only the last 50 reviews (plan access, not a cost difference) |
| `get_feedback_hub_feed` | 12 cr / page (up to 100 items) | Feedback Hub sources (Steam, Reddit, custom); a workspace without them still pays |
| `get_feedback_hub_extra_keys` | 0 cr | |
| `get_reviews_summary` | 24 cr | two 12 cr review-metric reads, whatever the date range |
| `get_reviews_filter_values` | 12 cr | one read per call, whatever the dimension or the date range |
| `get_reviews_ai_summary` | 48 cr | |
| `reviews_semantic` | 48 cr | no paging: one call covers up to 100 reviews |
| `list_reply_agents` | 0 cr | owner and admins only; needs the Full agent performance plan feature (agent_performance_full) |
| `get_agents_performance` | 12 cr / started 14 days of the period (min 12) | the export table, one app or the workspace; owner and admins only; empty is charged; needs the Full agent performance plan feature (agent_performance_full) |
| `get_agents_kpi` | 12 cr / started 14 days of the period (min 12) | one KPI with the previous period; owner and admins only; empty is charged; needs the Full agent performance plan feature (agent_performance_full) |
| `get_agents_breakdown` | 12 cr / started 14 days of the period (min 12) | one breakdown or series; owner and admins only; empty is charged; needs the Full agent performance plan feature (agent_performance_full) |
| `get_automation_performance` | 12 cr / started 14 days of the period (min 12) | one automation report; any connection; empty is charged; needs the Full agent performance plan feature (agent_performance_full) |
| `get_ratings_history` | 12 cr per started 14 days (min 12) | |
| `get_gp_console_ratings` | 12 cr per started 14 days (min 12) | |
| `get_rankings` | 12 cr | |
| `get_keywords` | 12 cr / page (base: ranks, popularity, names), +12 with difficulty and effectiveness, +12 per started 14 days of search downloads; no base with only search downloads (min 12) | 100 keywords a page (50 not ranking, 1,000 names only); an empty page costs the same |
| `get_keyword_rank_history` | 12 cr / started 14 days of the period (1 to 10 tracked keywords) | one answer per call, no pages; a refused call is free |
| `research_keywords` | 12 cr / page (50 named or recommended keywords, 25 of another app); 24 with difficulty and effectiveness | an empty page costs the same |
| `localize_keywords` | 48 cr / call (up to 50 keywords of the tracked list) | a refused or failed call is free |
| `list_keywords` | 12 cr | one request = one app/country/device |
| `aso_search_results` | 12 cr | |
| `aso_search_suggestions` | 12 cr | |
| `aso_search_ads_recommendations` | 12 cr | App Store only |
| `aso_featured_apps` | 0 cr | deprecated: every call answers TOOL_DEPRECATED; use get_app_featuring |
| `get_listing_changes` | 12 cr | one page of 4 cards per call (3 with include_media); empty is charged |
| `get_in_app_events` | 12 cr | one page of 25 cards per call, with or without include_media; empty is charged |
| `get_app_featuring` | 12 cr | one page of 20 cards per call, with or without include_media; empty is charged |
| `get_custom_listing_changes` | 12 cr | one page of 15 cards per call (5 with include_media); empty is charged |
| `get_custom_listings` | 12 cr | one page of 15 rows per call (5 with include_media); empty is charged |
| `get_aso_report_app_store` | 12 cr | |
| `get_aso_report_gdc_google_play` | 12 cr | |
| `add_app` | 0 cr | |
| `remove_app` | 200 cr | |
| `add_collection` | 0 cr | |
| `edit_keywords`, `edit_keywords_preview` | 0 cr | deprecated: every call answers TOOL_DEPRECATED; use add_keywords or remove_keywords |
| `add_keywords` | 0 cr | |
| `remove_keywords` | 24 cr / confirmed call | nothing removed = not charged |
| `reply_to_review` | 3 cr / reply | |
| `report_review_concern` | 3 cr / review | |
| `import_reviews` | 0 cr | setup: free at the gateway |
| `add_app_preview`, `remove_app_preview`, `add_collection_preview`, `reply_to_review_preview`, `report_review_concern_preview`, `import_reviews_preview` | 0 cr | preview calls mint a confirmation token only, no upstream billed call |
| `add_keywords_preview`, `remove_keywords_preview` | 0 cr | free: returns the real change the confirmed call would make |
| `submit_feedback` | 0 cr | toolkit-level, no upstream call |
