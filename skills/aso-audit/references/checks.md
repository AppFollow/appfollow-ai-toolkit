# Checks

How the audit builds its inputs, scores the eight checks, and writes the headline, priorities, proposed
text and closing note. Call counts and credits are in `references/depth-and-budget.md`.

## Inputs

### Main terms

1. **From the keyword list.** First, the app's lead title word as a one-word term, tracked or not,
   ranked or not: the first word of the title outside the app's own name and ignored words
   ("meditation" for "Lumoqi Meditation & Sleep"). Then the app's tracked terms ranked 1 to 30, most
   popular first (ties: better rank, then alphabetical), topped up with the most popular of its other
   ranked terms. Every main term is relevant and carries no brand (Keyword rules, below): leave out the app's
   own name and every term carrying the name of a competitor in the collection (the competitor-name filter). Quick takes 3, Standard 4, Deep 8.
   - **Before the searches** only the title, the pasted text and the collection's titles are known:
     main terms are picked with those. The subtitle and the search titles join from the searches on.
2. **Scored terms.** C5 scores the first 3 main terms, which every depth searches first. A term found
   to be another app's name (item 3) is left out and never replaced, so C5 is the same at every depth on
   the same data. The C5 finding lists the terms it scored. Standard and Deep search more terms to find
   search rivals; those are shown for context only.
3. **Another app's name.** After the searches, a main term whose #1 result is another app and that
   carries an obvious brand of that app (the keyword rules' match rule: its name, its full title, or its
   everyday-word brand part alone) is that app's name: "zorvex focus and sleep" when "Zorvex - Focus and
   Sleep" ranks #1, and "thistle focus and sleep" (its full title) when "Thistle - Focus and Sleep" ranks
   #1. It leaves C5, C3 and the count of search rivals, and the report names it: tracking another app's
   name brings traffic that does not convert. A term that matches no clause stays a search term:
   "thistle sleep sounds" when "Thistle - Focus and Sleep" ranks #1.
4. **Fallback.** Too few tracked terms, a market outside the collection, or an untracked app: the terms
   the user named, then words from the title outside the app's own name.
5. **Own listing card.** In the app's listing country (the country in its `list_apps` `appUrl`) the
   title comes from `list_apps`; in other markets the title comes from that market's card too. The App
   Store subtitle comes from the app's row in the first search whose row carries it; search rows carry
   it only for about the top 12. When no main-term search shows it, one search on the app's own name
   gets it. If that fails too, C1 uses only pasted text, or is "not run".

### Search rivals

1. **Definition.** An app other than the target that is in the top 10 for at least two searched main
   terms, not counting terms found to be another app's name. Rank them by how many main terms they are
   top 10 for, then by best position.
2. **Which are read.** Standard takes the 2 most frequent rivals, Deep takes 4, in the app's collection or
   outside it. Their keyword lists are read either way; category ranks and ratings only for rivals in the
   collection.
3. **Too few search rivals.** Fill the remaining places with the collection's competitors that are
   in the top 10 for the most main terms (at least one), ranked the same way. The report labels them
   "in your collection, top 10 for one of your terms".
4. **Named rivals.** A rival the user named joins the set when it appears in the run's search results.
   Otherwise it is listed as "not a search rival for these terms", with no extra call.
5. **None to read.** At Standard or Deep, with no search rival and no collection competitor in any top
   10, C4 is "not run". Offer the `competitors` skill to find and track rivals; the
   audit never adds an app itself.

### Keyword rules

The competitor-name filter, the relevance check, the term-in-the-text rule with its ignored words,
keyword list health and the small-app definition follow the `using-appfollow` skill's `references/keyword-rules.md`. In
this audit:

1. **Brands** also include every search rival. C3 uses only the brands every depth sees: the app's own
   name, the collection's competitors, and the #1 apps of the first 3 main terms.
2. **The filter** applies to main terms, C3, C4, the keyword-list noise count and every suggested word.
   C2 leaves out only the app's own name.
3. **Relevance** applies to main terms, C3, C4 and the noise count. Before the searches, main terms are
   judged from the title, any pasted text and the collection's titles.
4. **App size.** The console read runs before the category read, so the size is known in time. For a
   small app, C6 is "not scored" (a category chart is out of its reach) and its reads are skipped; app
   size also shapes the priorities and the proposed text.
5. **A tracking log.** When the user passes a log from the `keyword-tracking` skill, show how the main
   terms moved since its last run next to C5, use its owner events to explain changes, list its open
   actions with what happened since, and add this audit's priorities to the log as actions. Only the user
   marks an action done or dropped. The hand-over rules are in the `using-appfollow` skill's `references/skill-connections.md`.
   For the noise count, take the log's noise verdicts: keep the log's verdict for every term in
   `tracked_terms` (neither the competitor-name filter nor the relevance check runs on them), and judge
   only terms not in it, with both. The rules are under Noise verdicts in the `using-appfollow` skill's
   `references/keyword-rules.md`.
   When the log fails the `using-appfollow` skill's `references/tracking-log.schema.json`, use nothing from it, write
   nothing to it, and give this audit's actions in a fenced `json` block.

### Listing text

1. **Sources.** Title and App Store subtitle come from the own listing card. The Google Play short
   description and the App Store keyword field come only from a user paste.
2. **Second field.** The App Store subtitle or the Google Play short description. When it is not
   available, C1 is "not run", and C2 and C3 use the text that is available and say so.
3. **Keyword field.** When the App Store keyword field was not pasted, say once that C2 and C3 checked
   the title and subtitle only.

### Ratings window

1. **App Store.** The new-ratings series (`type: "diff"`): each weekly row gives the count of new
   ratings (`starsTotal`) and its split by star (`stars`).
2. **Google Play.** The cumulative series (`type: "total"`): new ratings per week are the differences
   between consecutive rows, star by star; the first row is the baseline.
3. **Window.** 28 days at Standard and 56 at Deep (`to` minus `from` is 27 and 55 days), read by week. Remove a
   last partial week. Average of new ratings = the sum of star × count over the window divided by the
   count; share of 1 and 2 stars = their count over the total.
4. **Too few ratings to read.** In the app's listing country, fewer than 20 ratings in total
   (`list_apps`, free) means C7 is "not enough data" with no rating read, at every depth, Quick
   included.

## Scored checks

Each check is pass, watch or fix, with its evidence: what was read, and the data date. When conditions
overlap, the worst state wins, unless a note below replaces a check's thresholds. The thresholds are a
first version and may be tuned.

| Check | Measure | Pass | Watch | Fix | Depths |
|---|---|---|---|---|---|
| C1 Listing fill | Characters used against store limits: App Store title 30 and subtitle 30, Google Play title 30 and short description 80 | Both fields at 80% of the limit or more | Any field below 80% | Second field empty, or title under 20 characters | All (not run without the second field) |
| C2 Top-10 terms in the text | Share of terms ranked 1 to 10, other than the app's own name, that are in the text | 50% or more | 25% up to 50% | Under 25%, or no term other than the app's own name ranked 1 to 10 | All |
| C3 Close to page one | Terms ranked 11 to 30 with effectiveness above 20 (popularity 20 or more for a row with no effectiveness; see the note), not in the text, after the competitor-name filter and the relevance check | 0 terms | 1 or 2 terms | 3 or more terms | All |
| C4 Keyword gaps | Terms with popularity 20 or more where a search rival ranks 1 to 10 and the app ranks 31 or lower or has no rank, after the competitor-name filter and the relevance check | 0 to 2 gaps | 3 to 9 gaps | 10 or more gaps | Standard, Deep (not run with no rival to read) |
| C5 Search presence | Share of the scored main terms (3, fewer when one is another app's name) where the app is in the top 10. Rivals' shares are shown for comparison only | Half or more | At least one term, under half | No term | All |
| C6 Category and featuring | The app's category chart position for the device, plus featured placements at Deep | Charting, or featured in the window | Not charting and not featured | Deep only: not charting while a search rival charts in the same category | All. Small app: "not scored" |
| C7 Rating health | Average of new ratings and the share of 1 and 2 stars in the window | Average 4.5 or more and 1 to 2 stars at 10% or less | Every other case | Average under 4.0, 1 to 2 stars above 20%, or a burst | Standard, Deep; Quick only for "not enough data" from the free rating count. Fewer than 20 new ratings: "not enough data", not scored |
| C8 Installs by source | Installs from store search in the last 14 days of the window against the 14 days before, from the store console | Down less than 20%, flat or up | Down 20% to under 50%, or totals only with no search split | Down 50% or more, or not connected (no console call is made) | Standard, Deep. Fewer than 50 search impressions in the earlier 14 days: "not enough data", not scored |

Notes per check:

- **C1.** 80% of the limit is 24 characters for a 30-character field and 64 for the short description.
  "Empty" means known empty: the user says so or pastes it empty. A card with no second field is "not
  available", so C1 is "not run" and the intake's paste item is the fix.
- **C2.** The app's own name always sits in its title, so it says nothing about keyword coverage. A term
  is the app's own name when it carries it under the keyword rules' own-name rule, spaced or joined
  ("lumoqi", "lumoqi app", "lumoqi meditation & sleep"); every such term leaves C2.
- **C3.** Effectiveness comes from the `scores` group. A row whose `scoreStatus` is `pending` or
  `unavailable`, and every row when `scores.effectiveness` is `noAppCategory`, is judged by popularity 20
  or more; the report says why and quotes `scores.message` when there is one.
- **C4.** Read rival ranks from their keyword lists. An app term counts as unranked when it is a tracked
  name with no ranking row, a ranking row whose `rankTo` is null, or ranked 31 or lower. A name with no row while the ranked read has more pages is left out, and the report says so. Gaps count only
  terms the app tracks, whichever way the rival was read: a rival's term outside the app's tracked list
  is not a gap.
- **C6.** An empty `get_rankings` list means not charting. "Same category": the rival's `list_apps`
  genre equals the app's. When the app charts, C6 passes, so the rival ranks and featured placements
  are not read.
- **C7.** A burst is one week with at least 5 times the median weekly count in the window, where 90% or
  more of its ratings have the same star value: score fix and say the series needs checking before any
  read of rating health. At Deep, C7 moves down one state (pass to watch, watch to fix) when the app's
  new-rating average is 0.3 stars or more below the mean of the 2 rivals' averages; a rival with fewer
  than 20 new ratings or with a burst week is left out, the report says why, and with none left the
  comparison is "not compared". The AI review summary is evidence for C7 and never changes its state.
- **C8.** The answer "no": fix, and no console call. "Yes" or "not sure": make the console read.
  `FEATURE_DISABLED` or `ACCESS_DENIED` from the console read means not connected: fix (on Google Play,
  skip the second read). Any other error: "not run", with its code. The window is the 28 days ending 3
  days before the report date, because console data arrives late. A date with no rows counts as 0; rows that stop before the window ends mean
  the data is behind: "not enough data". Compare the last 14 days with the 14 before. With fewer than
  20 search installs in the earlier 14 days, installs alone are too few to read, and this rule replaces
  C8's thresholds in the table: watch when search
  impressions fell 20% or more, fix only when they did and search installs fell by half or more too,
  otherwise pass. Fewer than 50 search impressions in the earlier 14 days: "not enough data". Totals
  with no search split are watch. Being connected is never a pass by itself.
- **Global read.** The all-countries rating read is scored as C7 for "all countries" and nothing else.

States that do not score: "not run" (the depth or an input does not cover it), "not available" (C7 in a
market outside the collection), "not enough data" (too few ratings for C7, too few search impressions
for C8), "not scored" (C6 for a small app).
Each names its reason.

## Headline

1. **Count.** One line per market: "P pass · W watch · F fix · N not scored, of 8 checks". The count is
   always out of 8, so runs at different depths compare; "not scored" covers not run, not available and
   not enough data. Several markets: one headline each, no total. The global read gets its own "all
   countries" line.
2. **Top finding.** Under each market's count, one plain sentence, the first that applies:
   - a fall in search traffic (C8 at fix for a drop), naming each measure that fell: "Search impressions
     fell 49% and search installs fell from 8 to 1 between the first and the last 14 days.";
   - every tracked one-word title term outside the top 100: "You rank outside the top 100 for
     "meditation" and "sleep", the words your title is built for.";
   - otherwise the problem behind the first priority.

## Report wording

The report is written for the app's owner.

- **Check names.** Listing fill, Top terms in the text, Close to page one, Keyword gaps, Search
  presence, Category and featuring, Rating health, Installs by source. The codes C1 to C8 appear only in
  `findings.json`.
- **Evidence.** Name what was read and when: "Store search "sleep sounds", 2026-10-30", "Keyword list,
  2026-10-29". Tool names appear only in the call list.
- **Terms.** Say "your top search terms" for the main terms. Define search rivals once, at first use:
  "apps in the top 10 for at least two of your top search terms". Explain effectiveness once:
  "AppFollow's 0 to 100 score of how worthwhile a term is for your title or subtitle".
- **Search presence.** For each term: the app's rank, the top 3 apps, and any app from the collection in
  the top 10. The full top 10 goes in the findings evidence, not the report.
- **Keyword list.** Coverage, the title terms with their ranks, and the noise count with examples.
- **Call list.** Near the end, before the closing note. Arguments name apps by title, not by id.

## KPIs

Always present.

1. **Main KPI.** Organic search installs when C8 has data, with both 14-day halves; otherwise search
   presence (C5).
2. **Misleading KPIs, flagged every time:**
   - Total ranked keywords: counts terms nobody searches for and ranks nobody sees.
   - Conversion rate without installs: a rate moves when traffic falls, so it can rise as installs drop.
   - Rank without installs: a rank on a term with little traffic brings no installs.
   - Popularity read as install volume: popularity is a relative, non-linear 0 to 100 score.

## Priorities

1. **Source.** Up to three, from checks at fix, then at watch, plus the keyword-list and ratings
   priorities below. Fewer of these give fewer priorities. None: no priorities, and the report says to
   re-run on the report date plus 28 days.
2. **Order.** A fall in search traffic (C8 at fix for a drop) comes first: every other change is read
   against it. Then the keyword list when it is poor, then the ratings priority for a small app (item
   3). These three take at most two places, so one place is left for a listing change when there is
   one. Then state (fix before watch), then the goal's check order, then C1 to C8.

   | Goal | Checks first |
   |---|---|
   | More search installs (default) | C3, C4, C2, C5 |
   | Why rankings or installs dropped | C7, C6, C8 |
   | Comparison with rivals | C4, C5 |
   | Preparing a metadata update | C1, C2, C3 |

3. **Small app.** C6 is not scored, so it is never a priority. When C7 is "not enough
   data" for too few ratings, getting ratings is a priority (order: item 2): rating health means nothing
   before then. Its element is the rating prompt, its metric the count of new ratings in the
   window, aiming for 20. Suggested words from keyword gaps follow the small-app suggestions in
   the `using-appfollow` skill's `references/keyword-rules.md`.
4. **Keyword list.** When the list is poor (keyword list health in the keyword rules), cleaning it
   takes one of the three places: remove the noise terms. Its element is the tracked keywords in
   AppFollow, its metric the noise count. The `keyword-tracking` skill makes the change: it takes this
   audit's `findings.json`, proposes the noise terms as drops, except terms the tracking log keeps, and
   applies only what the owner selects. The audit itself
   changes nothing.
5. **One reason, one priority.** When C2 is fix only because no term other than the app's own name
   ranks 1 to 10, it joins C5's priority instead of taking a place of its own.
6. **Content.** Each priority names the listing element, the change (the words to add, or the step to
   take), the metric (the check's measure), the read date (the report date plus 28 days), and its market
   or markets. When a listing priority's own terms give no word to add, its change points to the words
   in the proposed text. One check in the same state in several markets is one priority naming each market.

   | Check | Listing element |
   |---|---|
   | C1, C2, C5 | Title and subtitle (App Store) or short description (Google Play) |
   | C3, C4 | Subtitle and keyword field (App Store) or short description (Google Play) |
   | C6 | Category choice and featuring requests |
   | C7 | Rating prompt and review replies |
   | C8 | Store console connection in AppFollow; for a drop, the top search terms' ranks and the last listing change |
   | Keyword list | Tracked keywords in AppFollow |

7. **No rival names.** Suggested text never carries a competitor's name or brand term, or an ignored
   word.

## Proposed text

Every report ends its priorities with draft listing text built from them.

1. **Fields.** App Store: title (30), subtitle (30), and the words to add to the keyword field (100,
   comma-separated, no spaces). Google Play: title (30) and short description (80).
2. **Keep.** The app's own name in the title, every word that backs a term ranked 1 to 10, and the
   product words: the words of the current title and subtitle that say what the app is or does
   ("journal", "timer"). A word of the app's own text is never dropped for matching a rival's brand.
3. **Second field.** People read it, so it stays a natural phrase that says what the app does, and
   none of its current words is removed.
   - App Store subtitle: add one word only when it fits within 30 characters and still reads
     naturally. Every other word goes to the keyword field.
   - Google Play short description: add at most two words within 80 characters. Other words are listed
     for the full description, which Google Play also searches.
4. **Add.** Words from close-to-page-one terms first, then keyword gaps, then top search terms outside
   the top 10, then the app's own tracked terms ranked 31 to 100 with popularity 20 or more (from the
   keyword list every depth reads). Each comes from a relevant term. Never a word already in another
   field, a rival's name or an ignored word.
5. **Counts.** Show each field's character count. Without a paste of the keyword field, list only the
   words to add and say to merge them with the current field within 100 characters.
6. **Draft.** The owner edits it before use; the audit changes nothing in the store.

## Closing note

After every run. It lists the checks and markets not covered and the credits left this month
(`remaining` from a `get_credits` read after the run), links https://appfollow.io/pricing, and quotes no
price in currency.

- **Next depth.** Offer it only for what it would add for this app, with its top cost per market ("up
  to"). Never offer rating health when the app has fewer than 20 ratings in total. Never offer keyword
  gaps when no rival could be read: say to track rivals first instead.
- **Nothing to add.** When the next depth would add nothing for this app, or the run was Deep, say so
  and offer no depth.
- **Recommended skills.** At most 2, each only when its trigger in
  the `using-appfollow` skill's `references/skill-connections.md` holds, with the reason in this report's numbers.

## Re-audit

When the user supplies a previous `findings.json`, as a file or pasted, match each finding by store, app
id (`ext_id`), market and check id. Show every check whose state changed, old state to new, including
a change to or from a state that does not score ("not enough data" to fix). A check absent from either
run is "not compared". The comparison makes no paid call.

## Data quirks

- **An unranked term is not zero demand.** It is a tracked name with no rank on the window's first or
  last day (outside about the top 100); the names read gives it no scores.
- **An empty category rank is an answer.** The app does not chart there.
- **Google Play search stops at about 24 to 30 apps.** Write "not in the top N", never "unranked".
- **The last day or week of a series can be partial.** Drop it before any sum.
- **Popularity is AppFollow's own non-linear scale.** Never read it as installs and never compare it
  with another vendor's score; ranks compare across tools, scores do not.
- **Same brand is not the same app.** Match apps by `ext_id`, per store and market.
- **Competitor names stay out of suggested text.** A rival's name or brand term in a title, subtitle or
  keyword field risks rejection and brings traffic that does not convert.
