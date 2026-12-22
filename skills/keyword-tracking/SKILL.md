---
name: keyword-tracking
description: >-
  Track an app's keywords over time. A first full review sets a baseline of where the tracked keywords
  rank; later check-ins (two keyword-list reads each) compare against the skill's own tracking log and
  tell the story of what moved, what entered or left the top 10, 30 and 100, and what came of last
  time's actions. Finds relevant terms worth tracking, flags noise in the tracked list, and adds or
  removes tracked keywords through the MCP after the user approves a preview. Sized to the account's
  credits. Emits a findings.json, a self-contained HTML report and the tracking log. Trigger on "track
  my keywords", "keyword check-in", "what changed in my rankings", "keyword rankings", "keyword
  opportunities", "which keywords should we track", "suggest keywords to add", "remove keywords",
  "clean up our keywords".
---

# keyword-tracking

Read `using-appfollow` first (session opening, write ritual, error codes). Shared rules live in the
`using-appfollow` skill: `references/keyword-rules.md` (brand filter, relevance, keyword list health, small apps),
`references/spend-guard.md` (depth and credits), `references/costs.md` (per-call prices),
`references/skill-connections.md` (when to recommend another skill, and the files skills hand over) and
`references/tracking-log.schema.json` (the log).

The skill does one job: the tracked keyword set. Listing text suggestions, the category chart and
installs belong to the `aso-audit` skill; when the user asks for them, recommend it. Store events that
explain a rank move are on-request reads here.

Credits and call counts are in `references/depth-and-budget.md`. The log, the story of what changed and
the cadence are in `references/tracking.md`.

## Inputs

- **Scope:** one app, a whole collection, or a user-chosen subset of one collection's apps (resolve via
  `list_collections` and `list_apps`; emit `scope.type: "collection_subset"` with `collection_name`
  and only the chosen apps). Several collections in one run are not supported.
- **Collection:** an app in several collections: ask which, defaulting to the first one in
  `sortedCollections` order; every keyword read and write passes that collection's `apps_id`.
- **Markets:** default the collection's `defaultCountry`. **Devices:** App Store `iphone` (`ipad` on
  request), Google Play `android`.
- **A tracking log** for each app, market and device at
  `appfollow-tracking/<store>-<ext_id>-<country>-<device>.json` (`references/tracking.md`), checked
  against its schema before use. A host that cannot read files asks the user to paste it before the run
  kind is chosen.
- **The app's own words** (relevance and title terms): the title from `list_apps`, plus the subtitle
  when the user pastes it. Without the subtitle, say the checks used the title only.
- **The `aso-audit` skill's `findings.json`**, optional: its noise terms become proposed drops (none
  selected until the user picks them), its gap and close-to-page-one terms (already tracked) become actions the check-ins follow up, and its priorities become actions in the log.
  Terms the log keeps are not proposed as drops (`references/tracking.md`).

## Flow

### 0. Session

`whoami` (see `using-appfollow`).

### 1. Free reads

`get_credits`, `list_collections`, `list_apps` (with `extended: true` for the title and rating
count). Look for each scope's tracking log.

### 2. Intake: one message

Ask only what the request left open; the reply "go" accepts every default.

1. **App, market, device**: prefilled when the account has one own app.
2. **Run kind**: a **check-in** when a log exists and its last full review is under 28 days old;
   otherwise a **full review** at the default depth (`references/depth-and-budget.md`). Under 7 days
   after the last run, say little will have moved; the default is to wait, and the run spends only if
   the user says so.
3. **Anything that changed since last time** (optional): a new subtitle, a release, a price change.
   The answer is stored as an owner event.

End with the plan line ("up to") for the defaults.

### 3. Run

- **Full review:** the keyword list reads (the Keyword list reads section), then the candidate reads in
  the order of the depth table. Build positions and tiers, keyword list health, candidates to track and
  rival gaps.
- **Check-in:** the check-in's keyword list reads only. Build the story of what changed against the log.
- **Noise:** both kinds keep the log's verdicts and judge only terms new to the list; a full review also re-runs the brand filter on kept terms (Noise verdicts in the `using-appfollow` skill's `references/keyword-rules.md`).
- Keyword reads use the default window, the 14 days ending yesterday; record `period.to` as the data
  date in the log. Every run reads every page of the app's keyword list, so the log is complete.

### 4. Report

Fill `references/report-template.html` in this order: the top change in one sentence (on a first run,
the baseline), up to 3 next actions each with a metric and a read date, what changed since the last
run, keyword list health, tracked keywords by band (by tier too on a full review: a check-in shows
bands only), candidates to track, the call list, and the next run. Write for the app's owner: plain words, tool names only in the call list. HTML-escape every value that comes from a tool response or the store (terms, app titles, rival names) before it goes
into the template: only the skill's own fixed markup (rows, cells, tiles) is written as HTML.

- **Candidates to track (full review):** at most 15 terms, each relevant and carrying no brand under
  the keyword rules, ranked by relevance and by how many sources suggest it, with its source (a search
  suggestion, a rival ranking for it, a Search Ads recommendation, or the audit) and a one-line reason.
  Popularity and difficulty come from one `research_keywords` read (`apps_id`, `ext_id`, `country`,
  `device`, `rows: "named"`, `keywords`, `columns: ["base", "scores"]`, up to 15 candidates); a score still computing
  (`scoreStatus` `pending`) shows "not yet known". A candidate whose row says `tracked: true` is reported
  as tracked, not offered as an add. Follow the keyword rules' small-app suggestions where they apply.
- **Rival gaps:** terms where apps in the store searches rank top 10 and the app is outside the top 30,
  shown as candidates to track.
- **Recommended skills:** at most 2, only when a trigger in the `using-appfollow` skill's `references/skill-connections.md` holds.

### 5. Edits

Offer the add-keyword loop when the report has candidates to add and the remove-keyword step when it
lists noise terms. The user selects; nothing changes without the preview and approval. Record each applied change in the log (in the report only, on a run with an unread page and no log yet, `references/tracking.md`) and set `tracked_terms` as that file says for an applied change. On a read-only
connection (`whoami.access.write_tools_available` is `false`) offer neither: follow the `using-appfollow`
read-only rule (the user's AppFollow role connects read-only; an account owner or admin can make the
change in the AppFollow app) and list the names the user selected to add or remove, so they can hand
them on.

### 6. Update the log

Write the run to the log only when every keyword-list page was read; a run with an unread page writes no log when there is none yet, and otherwise only the user's verdict changes (none on a log with no `tracked_terms`, `references/tracking.md`), any applied change and this run's empty seeds, and gives a partial report. Otherwise write the actions, any applied adds and removals and the owner events; replace the tracked set (`tracked_terms`) with the set read, or, when a change was applied, with the set this run would write, plus the names the add answer lists as added, less the names the remove answer lists as removed (`references/tracking.md`), and the noise verdicts (`noise_terms`); update `user_kept`; and
add this run's empty seeds to `empty_seeds`. Check the log against its schema before writing it. Then
state the next run date and what it will cost (`references/tracking.md`).

## Keyword list reads

Per app, country and device, every page of each read, with the chosen collection's `apps_id` and no
dates (the default window, ending yesterday).

- **Full review:** `get_keywords` with `columns: ["base", "scores"]`, every page, then the same call with
  `ranking: "notRanking"`, every page.
- **Check-in:** `get_keywords` with `columns: ["base"]`, every page, then `get_keywords` with
  `columns: []`, every page.

A keyword's snapshot rank is its `rankTo`: top 3, 10, 30 or 100 by `rankTo`. Unranked = the `notRanking`
rows (on a check-in, the names with no ranking row) plus the `ranking` rows whose `rankTo` is null (`out`,
or `notCollected` with a first-day rank only). When `base.notCollected` is not empty, quote
`base.message` in the report's freshness caveats. A `rankStatus` of `notCollected` means no rank data that
day, not a lost rank. Each page returns `page.totalPages`, `page.pagesLeft` and `cost.creditsToFinish`: when the pages
read so far plus the pages still to read (`page.pagesLeft` of the read in hand, and one page for each read not started) are above the pages the plan line assumed in total (ranked-read rows without a rank still
take up pages of that read), tell the user the price of the rest and wait for their go, which adds the pages it covers to that total; a declined page makes the run partial.

## Add-keyword loop (no list read; adding is free)

1. Propose a table of at most 15 candidate keywords (the report's candidates, ideas or translations the
   user chose, or terms the user names); the user **explicitly selects** (never auto-add).
2. Per `(country, device)`: `add_keywords_preview({apps_id, ext_id, country, device, keywords})` with the
   selected names; **always pass `apps_id`** (the `collectionId` from `list_collections` of the collection
   the run reads) and an `ext_id` of an app in that collection. `add_keywords` only appends: names already
   tracked come back as `alreadyTracked` and are not adds, and no tracked keyword is dropped, so no list
   read comes first. The preview returns the real change: `added`, `alreadyTracked`, `cut` (each name
   longer than 50 characters, with its stored form) and `limit` (`limit`, `used`, `free`, `needed`, for
   the whole account).
3. Show the names to add, the names already tracked, the cut names and the limit numbers; get approval. A
   refusal (`VALIDATION_ERROR`: more new names than free slots, a country missing from the collection or
   hidden there, a name that cleans to nothing or to several names) → show its message verbatim and stop;
   do not retry the same names.
4. `add_keywords` with the identical arguments + the token. On `CONFIRMATION_REQUIRED` → re-preview. An
   answer with `previewMode: true` wrote nothing: tell the user nothing was added and do not retry.
5. Adding is free, also with 0 credits. Ranks and scores of new keywords appear after the next data
   collection. Only when the user asks, run a live SERP spot-check of at most 3 of them: `aso_search_results`
   (`term` = the keyword, the `country` and `device` it was added for), 12 credits a call (`using-appfollow` skill,
   `references/costs.md`), price told first. Applied batches go to the
   log's `edits` (`added`: the names the answer lists as added) and to findings with `status: "applied"`.

## Remove-keyword step (only terms the user selects)

The report lists the noise terms of the tracked list and, given the `aso-audit` skill's `findings.json`, its noise
terms the log does not keep, and offers to stop tracking the ones the user selects; the user may name other terms
too. Never select a term for the user and never remove a term the user did not select. For the selected names, per
country and device, call `remove_keywords_preview` (free) with `apps_id`, `ext_id`, `country`, `device` and the
names as `get_keywords` returns them, 1 to 100 names a call: it shows the names that will be removed, as stored,
and the names not in the list. The tracked set is shared by every app in the collection, competitors included:
dropping a term stops tracking it for all of them. List any drop that carries a collection competitor's brand on
its own, with that warning. Tell the user the confirmed call costs 24 cr, however many names it removes. Before
confirming, check `get_credits` (free) and do not confirm with fewer than 24 credits of the balance (`using-appfollow` skill, `references/spend-guard.md`): a refused hold pauses paid
tools until 00:00 UTC. Call `remove_keywords` with the same arguments and the token only on the user's approval. A
call that finds none of the names answers `NOT_FOUND` and is not charged; an answer with `previewMode: true`
removed nothing: tell the user and do not retry.

Applied removals go to the log's `edits` (`dropped`: the names the answer lists as removed) and to findings
with `status: "applied"`.

## Keyword effectiveness tiers

Tier every tracked keyword of the full review by the `effectiveness` field of `get_keywords` (the `scores`
group) only: **worth it** above 20, **skip** at 20 or below, sorted by effectiveness within each tier. A row
whose `scoreStatus` is `pending` shows "computing" and gets no tier; `unavailable`, or any other null
`effectiveness`, shows "n/a". When the answer's `scores.effectiveness` is `noAppCategory`, every
`effectiveness` is null: mark the section "n/a" and quote `scores.message`. Show `popularity` (0 to 100,
non-linear) and `difficulty` (0 to 100) as context columns; they never set the tier. `effectiveness` is
AppFollow's Keyword Effectiveness Index (above 20 is worth putting in the title or subtitle); AppFollow does
not recommend terms with popularity below about 20; `difficulty` is how hard the term is to rank top 10 for,
higher is tougher. These are
AppFollow-computed values with no public composite formula; link
https://support.appfollow.io/hc/en-us/articles/360020831817-Keyword-Tracking. Every finding carries
`expected_impact{metric, direction, magnitude, confidence, basis}` (`basis` is `"effectiveness-v1"` for a
tier finding and `"keyword-tracking-v1"` otherwise) and `evidence[]{source:"mcp:<tool>", args, observed,
at}`, where `observed` keeps only the fields the finding used.

## Keyword ideas (only on request)

Outside the depth table and the default report: read them only when the user asks for keyword ideas or
recommendations. Call `research_keywords` with `rows: "recommended"`, the app's `apps_id` and `ext_id`,
`country`, `columns: ["base"]` (add `"scores"` for difficulty and effectiveness) and one `source` per call, one
per keyword tab of the AppFollow web app: `ai` (AI picks), `impressions` (top impressions), `downloads` (top
downloads), `apple` (Apple's recommendations, App Store apps only) or `metadata` (words of the store listing).
Do not repeat a call per device: the recommendations do not differ by device.
Rows come highest `sourceShare` first, then popularity (for `apple`, Apple's score, which can differ from the
row's `popularity`), up to 50 a page; `sourceShare` is the percent of the app's impressions or downloads the
keyword brings, the word share for `metadata`, and null for `ai` and `apple`. `apple` covers 91 countries;
`ai`, `impressions` and `downloads` cover 51; elsewhere the call is refused before any charge
(`VALIDATION_ERROR` naming the source). A source with no data for the app and country answers `NOT_FOUND`, also
free: try another source. Price (the `using-appfollow` skill's `references/costs.md`): 12 cr a page, 24 with
`"scores"`; an empty page costs the same. It is not in the depth table: tell the user the price of the
sources you will read before the first call; each page returns `cost.creditsToFinish`: tell the user that
price before you read more pages. A chosen idea is added only through the add-keyword loop above,
`add_keywords_preview` first.

## Optional tools

`get_app_featuring`, `get_listing_changes`, `get_in_app_events`, `get_custom_listing_changes` and
`get_custom_listings` are optional and outside the depth table: call them only when the user asks for
featured placements, store listing changes, in-app events or custom store listings. The first four each take
`apps` (the `ext_id` and `store` of tracked apps), `from` and `to` (at most 365 days apart), optional
`countries`, `page` and `include_media`; all five cost 12 cr per call, one page per call, an empty answer
included (the `using-appfollow` skill's `references/costs.md`). `get_custom_listing_changes` takes Google Play
apps only; `get_custom_listings` takes one app (`ext_id`, `store`) with optional `countries`, `page` and
`include_media`. `include_media: true` adds media URLs, at most 20 per card, at the same price: the page is
smaller for `get_listing_changes` and both custom-listing tools, the same size for `get_in_app_events` and
`get_app_featuring`. Featuring covers App Store and Google Play in 86 countries, with App Store history from
2026-04-23.

`get_keywords` reads one collection, app, country and device per call, in column groups: `base` (first- and
last-day rank, rank change, popularity), `scores` (difficulty, effectiveness) and `searchDownloads` (share of
the app's search downloads and the download count, each with its change); `columns: []` lists names only.
The full review reads `base` + `scores` (the Keyword list reads section); read `searchDownloads` or
`get_keyword_rank_history` only when the user asks for search downloads or for keyword ranks over time: they
are outside the depth table. For movement over a period, read `base` with explicit `from` and `to`: 12 cr a page at any window.
For a day-by-day series call `get_keyword_rank_history` with 1 to 10 names from the snapshot rows
(`keyword`): one array of ranks per keyword, one rank per day from `period.from` to `period.to`, null = no
rank that day; a name outside the tracked list refuses the whole call, and more than 10 names are refused
before any charge. It costs 12 cr per started 14 days whatever the number of keywords (a 30-day period
36 cr); over more than 14 days tell the user the price before the call. For more than 10 keywords split
them into calls of up to 10 names each: every call bills its own period, so 25 keywords over 30 days are 3
calls and 108 cr. Tell the user the number of calls and their total before the first call.
Pass `device` for an `ipad` list: this read defaults to `iphone`.
Price per page of `get_keywords` (the `using-appfollow` skill's `references/costs.md`): 12 cr with `base`,
+12 with `scores`, +12 per started 14 days of the window with `searchDownloads`, and no 12 cr base when the
call holds only `searchDownloads` (at least 12). So `base` + `scores` costs 24 cr a page; `searchDownloads`
alone over the default 14-day window 12 cr a page. A page holds up to 100 keywords (50 with `ranking: "notRanking"`, 1,000 with
`columns: []`); an empty page costs the same. Each page returns `page.pagesLeft` and `cost.creditsToFinish`:
tell the user that price before you read more pages. Without a store connection the download count is null
(status `noConnection`): say so, never show it as 0. App Store figures come from iPhone search, for `ipad`
too. Label the figures with the dates the response gives (`searchDownloads.effectivePeriod` when set, else
`period`). A `rankStatus` of `notCollected` means no rank data that day, not a lost rank.

Translations are an on-request read too: `localize_keywords` with `apps_id`, `ext_id`, `country` (the tracked
list's), `keywords` (up to 50 names as `get_keywords` returns them), `device` (an `ipad` list needs it; the default is `iphone`) and `target_country` (add `language` for
another language of it). It costs 48 cr per call; a refused or failed call is free. Show each translation with
its popularity and difficulty there ("not yet known" when `scoreStatus` is `pending`; nothing when
`translation` is null); a chosen translation is added only through the add-keyword loop, for the target
country.

## Emit

Produce `keyword-tracking-<scope>-<date>.html` (fill `references/report-template.html`) +
`findings.json` (`appfollow.toolkit.findings/v1`, `report_type:"aso"`) + the tracking log. The
`findings.json` must conform to the `using-appfollow` skill's `references/findings.schema.json` before
it is written. Deliver by what the host can do: if it can write files, write them and state the paths;
if it renders HTML artifacts, publish the HTML report as one; otherwise give the Markdown report in the
reply (or in the host's document surface, when it has one); whenever `findings.json` was not written to
a file, include it in a fenced `json` block, and the same for the tracking log. Tell the user their own
connected agent can file the findings into their tracker.
