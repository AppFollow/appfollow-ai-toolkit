# Depth and budget

Every credit figure the audit quotes lives in this file. Per-call prices come from
the `using-appfollow` skill's `references/costs.md`; if a price there changes, this file changes with it.

## Depth per market

One depth for every market in a run. Calls and credits for **one market**, in the order they run:

| Read | Tool | Quick | Standard | Deep | Checks fed |
|---|---|---|---|---|---|
| Keyword list: the app's ranked terms | `get_keywords` (`base`, `scores`) | 1 | 1 | 1 | Main terms, C2, C3, C4 |
| Keyword list: every tracked name of the app | `get_keywords` (names only) | 1 | 1 | 1 | Keyword-list health, C4 |
| Store search, one main term each | `aso_search_results` | 3 | 4 | 8 | C1, C5, search rivals |
| Store search on the app's own name, App Store only, when no main-term search shows its subtitle | `aso_search_results` | 0 to 1 | 0 to 1 | 0 to 1 | C1 |
| Keyword list: search rivals, in the collection or not | `get_keywords` (`base`) or `research_keywords` (`base`) | — | 0 to 2 | 0 to 4 | C4 |
| Console installs by source (answer yes or not sure) | `get_aso_report_app_store` or `get_aso_report_gdc_google_play` | — | 0 to 2 | 0 to 2 | C8, app size |
| Category rank: the app, then its search rivals | `get_rankings` | 0 to 1 | 0 to 1 | 0 to 5 | C6 |
| Featured placements | `get_app_featuring` | — | — | 0 to 1 | C6 |
| Ratings history: the app, then 2 search rivals | `get_ratings_history` | — | 0 to 1 × 28 days | 0 to 3 × 56 days | C7 |
| AI review summary, only when C7 is watch or fix | `get_reviews_ai_summary` | — | — | 0 to 1 | C7 evidence |
| **Paid calls** | | 5 to 7 | 6 to 13 | 10 to 27 | |
| **Credits** | | 72 to 96 | 84 to 180 | 132 to 480 | |

- **Checks.** Quick scores 5 checks (C1, C2, C3, C5, C6). Standard and Deep score all 8; Deep also
  compares up to 4 search rivals instead of 2 and adds featuring, rival ratings and the review summary.
- **Ranges.** The low end is a run where every read below is skipped; the top is the ceiling. The plan
  line states only the top, as "up to".
- **Skipped reads.** Each lowers the cost:
  - The own-name search, when a main-term search row already carries the app's subtitle.
  - Rival category ranks and rival ratings, for rivals outside the collection.
  - Rival category ranks and featured placements, when the app charts in its category: C6 passes
    either way.
  - Every category rank and featured placement for a small app (`references/checks.md`, Keyword rules, item 4): a
    category chart is out of its reach, so C6 is not scored.
  - The console read, when the answer to the console question is "no".
  - Every rating read in the app's listing country when `list_apps` shows fewer than 20 ratings in
    total: no window there can hold the 20 new ratings C7 needs.
  - Rival rating reads, when the app's own read has fewer than 20 new ratings: C7 is not scored, so
    there is nothing to compare.
  - The AI review summary, when C7 is pass or not scored.
  - Rival keyword lists, when no search rival and no collection competitor is in any top 10 (C4 is not run).
- **One page per keyword list.** If more pages exist, the report says so; the estimate does not change.

### Arguments

- `get_keywords`, the app's own read: `apps_id` (the collection's `collectionId`), `ext_id`, `country`
  (the market), `device`, `columns: ["base", "scores"]`, `sort: "rank"`; no dates (`rankTo` is the latest
  day). The names read: the same call with `columns: []` and no `sort` (`sort: "rank"` needs `base`). A rival in the collection: the rival's `ext_id`,
  `columns: ["base"]`, `sort: "rank"`.
- `research_keywords`, a rival outside the collection: `apps_id`, `country`, `device`, `rows: "appRanked"`,
  `other_ext_id` (the rival) and `columns: ["base"]`; neither `ext_id` nor `store`.
- `aso_search_results`: `term`, `country`, `device`.
- `get_rankings`: `ext_id`, `country`, `device`.
- `get_aso_report_app_store`: `ext_id`, `country`, `from`, `to`, `channel: "channel"` and
  `period: "daily"`. Its daily rows by source give both the split by source and the search-install
  trend, so one read is enough. It needs more than `ext_id`, and it is charged even when refused.
  `get_aso_report_gdc_google_play`: `ext_id`, `country`, `from`, `to`, with `channel: "all"` (totals)
  and then `channel: "search"` (search installs over time). Window: the 28 days ending 3 days before the
  report date (`to` minus `from` is 27 days), because console data arrives late.
- `get_app_featuring`: `apps: [{ext_id, store}]`, `countries: [<market>]`, `from` and `to`: a 14-day window
  (`to` minus `from` is 13 days). Never unscoped.
- `get_ratings_history`: `ext_id`, `store`, `country`, `from`, `to`, `period: "weekly"`; `type: "diff"`
  on the App Store, `type: "total"` on Google Play (`diff` is refused there). `to` is yesterday and the
  window is 28 days at Standard (`to` minus `from` is 27 days), 56 at Deep (55 days). One country per call, and only a country
  configured on the collection.
- `get_reviews_ai_summary`: `ext_id`, `store`, `collection_name` (the collection's `collectionCode`),
  `countries: ["<market>"]`, and the ratings window.

Every window counts both end dates, so a window of N days has `to` minus `from` = N − 1. The price of a
date-range read follows `to` minus `from`, so the credits above hold.

Device: App Store `iphone` (`ipad` only on request), Google Play `android`.

## Default depth and spend guard

The default depth, the step-down to the balance, overdraft, the plan line, balance reads and "stop,
don't fail" follow the `using-appfollow` skill's `references/spend-guard.md`. Step-down and fit
checks use the outside-collection and untracked-app ranges below when they apply. In this audit:

1. **Plan line.** Markets × the per-market top, plus the global rating read if accepted. For one market:
   "Quick: up to 7 paid calls, up to 96 credits", "Standard: up to 13 paid calls, up to 180 credits",
   "Deep: up to 27 paid calls, up to 480 credits".
2. **Order.** Single reads run in the table's order, featured placements included (the keyword list first,
   it gives the main terms; rival reads come after the searches, which find the rivals). Then the rating
   reads, cheapest first (app, then rivals). The AI review summary runs last, after its own balance read.
3. **Intake.** Show every depth with its top credits ("up to") and its check count.

## Several markets

Markets are settled and fitted to the balance as the `using-appfollow` skill's `references/spend-guard.md` says.

1. **Worked example.** 500 credits fit 5 markets at Quick, 2 at Standard or 1 at Deep. 17 markets at
   Quick cost 1,632 credits, so the user ranks them, the top 5 run, and the other 12 are listed in the
   closing note.

## Global request

Store search, keyword ranks and category charts exist only per country, so an audit is never global.
Say so, then offer one 28-day rating read with `country: "all"`, scored as C7 for "all countries": one
28-day rating read for all countries costs 24 credits. Ask which markets matter most, and make no paid
call before the answer. If accepted, the read joins the plan line and runs as a date-range read.

## Market outside the collection

A market missing from the collection's `countries` has no tracked keywords and no rating series. For it,
C2, C3 and C4 are "not run", C7 is "not available", and no keyword-list call (own or rival), rating or
review-summary call is made. Main terms come from the terms the user named, then the title. Outside the
collection a market costs 36 to 60 at Quick, 48 to 96 at Standard and 96 to 204 at Deep.

## Untracked app

The app is in no collection the account can see. Only C1 and C5 run, with no depth question: up to 48
credits for each market, 3 searches on the main terms and one on the app's name, which finds the app and
its listing card (skipped when a main-term search already shows the card). A store link gives the id
(`/id<digits>` on the App Store, `id=<package>` on Google Play) and, in its path, the name. Main terms:
up to 3 the user names; with none named, the intake asks for them.
