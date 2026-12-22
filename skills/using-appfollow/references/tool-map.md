# Public MCP tool map

The AppFollow MCP tools available to this toolkit, by base name — a host may add its own prefix, so
match the names. The server also has tools not listed here, such as its AI Topics tools. Tool names are
validated for parity in CI. Credit costs live in `references/costs.md`.

## Service

| Tool | Purpose |
|---|---|
| `whoami` | identity / session check |
| `get_server_info` | deployed build sha + liveness |
| `get_credits` | remaining credit balance |

## Apps & collections

| Tool | Purpose |
|---|---|
| `list_collections` | list the account's collections — `collectionId` is the `apps_id` other tools take, `collectionCode` the `collection_name` that `get_reviews_ai_summary` takes |
| `list_apps` | list the apps of one collection (`apps_id` required; dedupe target) — `extId` is the `ext_id` other tools take |
| `add_collection` | create a collection (preview→confirm) |
| `add_collection_preview` | mint a confirmation token for `add_collection` |
| `add_app` | track an app in a collection — `store` (short code), `ext_id`, `apps_id`, `locale` (two-letter country code); optional `is_competitor` (default `false`: one of the user's own apps), `has_translation` (preview→confirm) |
| `add_app_preview` | mint a confirmation token for `add_app` |
| `remove_app` | remove an app from a collection — `store` (short code), `ext_id`, `apps_id`; the inverse of `add_app`, frees the app or competitor slot; the lookup includes archived apps, so it removes an archived app too; an app not in the collection fails with `NOT_FOUND` before any write and is not charged; show the user the `list_apps` row first, and for an archived app (not listed there) its `ext_id` and `store` (preview→confirm) |
| `remove_app_preview` | mint a confirmation token for `remove_app` |

`list_apps` reports `store` as the long name, while the `store` argument takes the short code
(`report_review_concern` alone takes the long name): `itunes` = `as`, `googleplay` = `gp`,
`microsoftstore` = `ms`, `amazon` = `am`, `macstore` = `mc`, `xstore` = `xs`, `samsung` = `sg`,
`trustpilot` = `tp`, `huaweiappgallery` = `hg`, `steam` = `st`. `add_app`, `remove_app`,
`get_ratings_history` and `reply_to_review` take all ten codes; `get_reviews_ai_summary` takes `as`,
`gp`, `ms`, `am`.

## Reviews

| Tool | Purpose |
|---|---|
| `get_reviews` | paged raw reviews of one collection (workspace) — `apps_id`, `from`, `to` required; `ext_id` narrows to one app (absent = the collection's own apps; its competitor apps are left out); optional `country`, `lang`, `q`, `rating`, `sort`, `limit` (1–100 per page); page by passing each `nextCursor` back as `cursor` until it is null or absent (evidence); optional `testing_feedback` for Google Play testing feedback — see the note below the table |
| `get_reviews_summary` | review count + average rating of one collection (absent `ext_id` = its own apps, as in `get_reviews`), each with `previous` (the preceding period of equal length) and `diff` — `apps_id` required, `ext_id` narrows to one app; optional `country`, `lang`, `from`, `to` (default the last 30 days); `total.value` sizes a `get_reviews` pull (review pages carry no total) |
| `get_reviews_filter_values` | the distinct values one review filter holds for one collection or one app in it — `apps_id`, `dimension` (`versions`, `device_versions` or `device_names`), `from`, `to` required (`from` before `to`); `ext_id` narrows to one app (absent = the collection's own apps, as in `get_reviews`); optional `country`, `lang`; the answer is `{result: [...]}`, sorted, a null entry first; no paging |
| `get_feedback_hub_feed` | paged Feedback Hub items (Steam reviews and discussions, subreddits, custom and other entry-point sources) of one collection or one app in it — `apps_id`, `from`, `to` required (`to` inclusive); optional `ext_id`, `q`, `lang`, `min_rating`/`max_rating`, `sentiment`, `semantic_tag_ids`, `tag_ids`, `extra_filters` (up to 10 `{path, op, value}` on `extra` fields), `shape` (`flat` default, `tree` with `children_limit`), `sort`, `limit` (1-100, default 50), `target_lang` (a BCP 47 tag for translated content); page by passing `page.cursor` back as `cursor` until it is null; store reviews stay on `get_reviews`; a collection without Feedback Hub sources returns an empty page that is still billed |
| `get_feedback_hub_extra_keys` | the `extra` key paths (with JSON types) the Feedback Hub items of a collection carry — `apps_id`, `from`, `to` required, optional `ext_id`; run it before an `extra_filters` filter |
| `get_reviews_ai_summary` | AI bullet summary of reviews |
| `reviews_semantic` | per-review tags + sentiment |
| `list_reply_agents` | the reply agents of the account (`id`, `name`, `type`, `user_id`, `is_deleted`; the ids of one `type` go as `agent_ids` to read that agent type), optional `include_deleted`, free, owner and admins only; needs the Full agent performance plan feature (`agent_performance_full`) |
| `get_agents_performance` | the Agent Performance export as JSON, one row per agent with activity and a `total`; `apps_id`, `from`, `to` required; optional `ext_id` (with `store`), `country`, `lang`, `agent_ids`; owner and admins only; needs the Full agent performance plan feature (`agent_performance_full`) |
| `get_agents_kpi` | one agent KPI with the previous period; `apps_id`, `from`, `to`, `metric` required; optional `ext_id` (with `store`), `country`, `lang`, one of `agent_id` or `agent_ids` (`agent_ids` not with the reply effect metric), `statuses` (with `reported`); owner and admins only; needs the Full agent performance plan feature (`agent_performance_full`) |
| `get_agents_breakdown` | one agent breakdown or series; `apps_id`, `from`, `to`, `report` required; optional `ext_id` (with `store`), `country`, `lang`, one of `agent_id` or `agent_ids`, `period`, `statuses`, `only_first_replies`; owner and admins only; needs the Full agent performance plan feature (`agent_performance_full`) |
| `get_automation_performance` | automation rule reports (KPI, replies and concerns by rule, two timelines); `apps_id`, `from`, `to`, `report` required; optional `period`; any connection; needs the Full agent performance plan feature (`agent_performance_full`) |
| `reply_to_review` | reply to a review — `apps_id`, `store`, `ext_id`, `review_id`, `answer_text`: `review_id` is the review's `reviewId` from `get_reviews`, `store` its `metaInformation.store` (preview→confirm) |
| `reply_to_review_preview` | mint a confirmation token for `reply_to_review` |
| `report_review_concern` | flag a review (preview→confirm) |
| `report_review_concern_preview` | mint a confirmation token for `report_review_concern` |
| `import_reviews` | import reviews into an existing source of the collection (preview→confirm) — `target` `custom_source` (default, the classic Reviews feed) or `feedback_hub` (the Feedback Hub, needs `platform_slug`); `ext_id` is the source app's `extId`, which must already exist; each review needs `ext_review_id`, `content_raw`, `ext_created_at` |
| `import_reviews_preview` | mint a confirmation token for `import_reviews` |

`get_reviews` takes an optional boolean `testing_feedback` (default `false`, Google Play only):

- For a Google Play app, `true` returns ONLY testing-feedback reviews — what testers left on a closed
  or open testing track, each arriving with `typeList: ["beta"]` — and `false` or absent returns ONLY
  public reviews. The two sets are disjoint: for that app one call never returns both, so reading both
  takes two calls.
- Other stores ignore the flag and always return their public reviews, so a workspace-wide `true` call
  mixes them in. Scope `true` calls with a Google Play `ext_id`.
- Requires the Google Play testing feedback plan feature and a Google Play Console connection with
  Testing feedback access. Without the connection the set is empty — no error.
- Same price per page either way (`references/costs.md`). `get_reviews_summary` does not take the
  flag: it counts public reviews only, so it never sizes a `true` pass.

## Ratings

| Tool | Purpose |
|---|---|
| `get_ratings_history` | public ratings series of one app — `ext_id` + `store` (short code) + `from` + `to`; one `country` per call (default `all`, worldwide); `period`, `type` (`total` cumulative or `diff` incremental — no `diff` for `gp`); the full series in one call, no paging |
| `get_gp_console_ratings` | Google Play Console ratings — `apps_id` + `ext_id` + `from` + `to` + `fields` (exactly one of `ratings`, `users`) |

`get_reviews`, `get_reviews_summary`, `get_ratings_history` and `get_gp_console_ratings` take
`YYYY-MM-DD` dates with `from` before `to` (`from` equal to `to` is refused). An `ext_id` on
`get_reviews` or `get_reviews_summary`, and every `get_gp_console_ratings` call, first looks the app up
in the collection. The lookup is free, and an `ext_id` that is not in that `apps_id` is `NOT_FOUND`
before any data call.

## ASO

| Tool | Purpose |
|---|---|
| `get_rankings` | category rank |
| `get_keywords` | one app's tracked keywords for one collection, country and device, in column groups — `base` (first- and last-day rank, rank change, popularity), `scores` (difficulty, effectiveness), `searchDownloads` (share of the app's search downloads and the download count, null without a store connection), `[]` = names only; `apps_id`, `ext_id`, `country`, `columns` required; optional `ranking` (with `base` or `scores`: `ranking`, the default, or `notRanking`), `store`, `device`, `from` + `to` (both or neither; default the 14 days ending yesterday), `sort`, `page`, `limit` (100 a page, 50 with `notRanking`, 1,000 names only) |
| `get_keyword_rank_history` | daily rank of 1 to 10 tracked keywords of one app for one collection, country and device, one array per keyword (one rank per day from `period.from` to `period.to`, null = no rank that day); `apps_id`, `ext_id`, `country`, `keywords` required; optional `store`, `device`, `from` + `to` (both or neither; default the 14 days ending yesterday); a name outside the tracked list refuses the call |
| `research_keywords` | keywords beyond the tracked list, in one country, one row set per call — `rows`: `named` (`keywords`, up to 50 names; each row says if it is `tracked`), `recommended` (`source`: `ai`, `impressions`, `downloads`, `apple` (App Store apps only) or `metadata`; `sourceShare` per row) or `appRanked` (`other_ext_id`: any App Store or Google Play app; its keywords ranked in the top 50 yesterday; no app lookup); `apps_id`, `country`, `rows`, `columns` (`base`, `scores`, or both) required; `named` and `recommended` need `ext_id`; `appRanked` sends neither `ext_id` nor `store` (the call refuses both); optional `store` (not with `appRanked`), `device`, `from` + `to`, `page`, `limit` (50 a page, 25 for `appRanked`) |
| `localize_keywords` | translates up to 50 keywords of one app's tracked list (one collection, country and device) into the language of `target_country`, each with its popularity and difficulty there; writes nothing (add a translation with `add_keywords`) — `apps_id`, `ext_id`, `country`, `keywords` (names of that list, as `get_keywords` returns them), `target_country` required; optional `store`, `device`, `language` (another language of `target_country`; default its first) |
| `list_keywords` | retiring: use `get_keywords` |
| `aso_search_results` | SERP results / own card |
| `aso_search_suggestions` | keyword suggestions |
| `aso_search_ads_recommendations` | Search Ads recommendations (App Store) |
| `aso_featured_apps` | deprecated: every call answers `TOOL_DEPRECATED`; use `get_app_featuring` |
| `get_listing_changes` | store listing changes of tracked apps over a period: `apps` (`ext_id` + `store`), `from`, `to`, optional `countries`, `fields`, `page`, `include_media` |
| `get_in_app_events` | in-app events of tracked apps over a period: `apps`, `from`, `to`, optional `countries`, `page`, `include_media` |
| `get_app_featuring` | store featuring of tracked apps over a period (App Store and Google Play): `apps`, `from`, `to`, optional `countries`, `page`, `include_media` |
| `get_custom_listing_changes` | custom store listing changes of tracked Google Play apps over a period: `apps` (`ext_id` + `store`), `from`, `to`, optional `countries`, `page`, `include_media` |
| `get_custom_listings` | the current custom listings of one app, Google Play custom store listings and App Store custom product pages: `ext_id`, `store`, optional `countries`, `page`, `include_media` |
| `get_aso_report_app_store` | App Store ASO report |
| `get_aso_report_gdc_google_play` | Google Play ASO report |
| `edit_keywords` | deprecated: every call answers `TOOL_DEPRECATED`; use `add_keywords` or `remove_keywords` |
| `edit_keywords_preview` | deprecated: every call answers `TOOL_DEPRECATED`; use `add_keywords` or `remove_keywords` |
| `add_keywords` | add keywords to the tracked list of one collection, country and device — `apps_id`, `ext_id`, `country`, `keywords` (1–100 names) required; optional `store`, `device`; names already tracked are skipped and nothing is dropped; each name is stored in lowercase and cut to 50 characters; free; refused above the plan keyword limit, for a country missing from the collection and for a hidden list (preview→confirm) |
| `add_keywords_preview` | the real change of `add_keywords`: names to add, names already tracked, cut names and the plan keyword limit (`limit`, `used`, `free`, `needed`); mints the confirmation token |
| `remove_keywords` | remove keywords from the tracked list of one collection, country and device — the same arguments, `keywords` as `get_keywords` returns them; 24 cr per confirmed call; a call that finds none of the names removes nothing and is not charged (preview→confirm) |
| `remove_keywords_preview` | the real change of `remove_keywords`: names removed as stored, names not in the list, the price; mints the confirmation token |

## Feedback

| Tool | Purpose |
|---|---|
| `submit_feedback` | send a 1–4 session-satisfaction score + optional comment(s) back to AppFollow; optional opt-in attachments — see `references/feedback.md` |
