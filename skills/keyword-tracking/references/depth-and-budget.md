# Depth and budget

The depth table, the check-in and the writes keep their figures in this file; the on-request reads state
theirs in `SKILL.md`. Per-call prices come from the `using-appfollow` skill's `references/costs.md`. The
default depth, step-down, overdraft, plan line and balance reads follow the `using-appfollow` skill's
`references/spend-guard.md`.

## Check-in

A check-in costs 24 credits for each app, country and device: two keyword-list reads (`get_keywords` with
`columns: ["base"]`, then with `columns: []`), compared against the tracking log. Each further page of either read costs 12
credits; the plan line takes the pages from the last run's ranked and tracked counts (see Pages below).

## Full review

The first run, then about monthly, or when the user asks. Calls for **one app, country and device**, in
the order they run:

| Read | Tool | Quick | Standard | Deep | Feeds |
|---|---|---|---|---|---|
| Keyword list: ranked terms | `get_keywords` (`base`, `scores`) | 1 | 1 | 1 | Positions, tiers, list health, the story |
| Keyword list: unranked terms | `get_keywords` (`base`, `scores`), `ranking: "notRanking"` | 1 | 1 | 1 | Tiers, list health |
| Search suggestions, one seed term each | `aso_search_suggestions` | 3 | 5 | 10 | Candidates |
| Store search, one term each | `aso_search_results` | 3 | 5 | 10 | Candidates, rival gaps |
| Search Ads recommendations, App Store only | `aso_search_ads_recommendations` | — | 0 to 1 | 0 to 1 | Candidates |
| Candidates' popularity and difficulty | `research_keywords` (`base`, `scores`), `rows: "named"` | 0 to 1 | 0 to 1 | 0 to 1 | Candidates |
| **Paid calls** | | 8 to 9 | 12 to 14 | 22 to 24 | |
| **Credits** | | 120 to 144 | 168 to 204 | 288 to 324 | |

- **Seeds.** One or two words each, never a longer phrase: store suggestions answer short stems, and a
  long tracked phrase usually returns nothing. A word of the app's own name is never a seed. In order:
  the app's title words outside its own name, named ignored words aside (the `using-appfollow` skill's `references/keyword-rules.md`),
  then words from its best-ranked relevant terms (ties: more popular first, then alphabetical) that
  carry no brand; a term carrying the app's own name carries a brand. Terms and ranks come from the list's ranked rows:
  best-ranked is the lowest `rankTo`, more popular the higher `popularity`. From each such term take its
  first word that is not a named ignored word or a word of the app's own name. When that word is already
  a seed, take it with the next word that is not a named ignored word instead; when there is no such
  next word, or that pair is a seed too, skip the term. A seed in the log's `empty_seeds` is not used, unless it is a word of the
  app's title: move on to the next term. Add to `empty_seeds` each seed whose suggestions come back empty (not a tool
  error), except a word of the app's title, which is always tried again. For "Lumoqi Meditation & Sleep": "meditation" and "sleep" from the title, "lumoqi" skipped as
  the app's own name, "breathing" from "breathing exercises", and from "sleep stories", with "sleep"
  already a seed, "sleep stories". With fewer good seeds than the depth allows, use fewer: an unspent
  read is not a gap.
- **Searches.** The candidates most relevant to the app, so the report shows which apps rank for them
  and where this app stands. With fewer candidates than the depth allows, use fewer.
- **Pages.** The table and plan lines assume one page of each read. A further page adds 24 credits on a
  full review and 12 on a check-in. Pages follow each read: 100 ranked rows, 50 unranked rows or 1,000
  names a page, and a read's `page.totalPages` gives its count and `page.pagesLeft` the pages after the current one. The plan line takes the pages from the
  last run's counts: a check-in ⌈ranked / 100⌉ + ⌈tracked / 1,000⌉, a full review
  ⌈ranked / 100⌉ + ⌈(tracked − ranked) / 50⌉, one of each on a first run. Pages can change between runs, and ranked-read rows without a rank still take up pages of that read: when the pages read so far plus the pages still to read (`page.pagesLeft` of the read in hand, and one page for each read not started)
  are above the pages the plan line assumed in total, state the price of the rest
  (`cost.creditsToFinish`) and wait for the user's go, which adds the pages it covers to that total; a declined page makes the run partial.
- **Plan line.** For one app, country and device: "Quick: up to 9 paid calls, up to 144 credits",
  "Standard: up to 14 paid calls, up to 204 credits", "Deep: up to 24 paid calls, up to 324 credits".
  A scope of several apps, markets or devices multiplies this.

## Edits

Adding keywords is free: the preview and the write cost nothing, and no list read comes first. A removal
costs 24 credits per confirmed `remove_keywords` call of up to 100 names; its preview and `get_credits`
are free. State the price before the first removal.
