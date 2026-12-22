---
name: aso-audit
description: >-
  Read-only ASO audit of one app on the App Store or Google Play, per market — eight scored checks
  (listing fill, top terms in the text, terms close to page one, keyword gaps against search rivals,
  search presence, category and featuring, rating health, installs by source), a pass, watch or fix
  count out of 8 for each market, up to three dated priorities with draft listing text, and a call list
  that ties every credit spent to a check.
  Sized to the account's credits, with the cost stated before the first paid call. Emits a structured
  findings.json plus a self-contained HTML report. Trigger on "ASO audit", "ASO report", "audit my
  store listing", "what should I fix first", "why aren't we getting installs".
---

# aso-audit

Read `using-appfollow` first (session opening, error codes, findings format).

The audit answers *what should this app change first in its store listing, and how will we know it
worked*. It reads only. It calls no write tool and no `*_preview`, so it never changes a listing, a
tracked keyword set or a collection; tracking work goes to the `search` and `competitors` skills, and
keyword edits to the `keyword-tracking` skill.

Credits and call counts live in `references/depth-and-budget.md`; inputs, thresholds and report rules
live in `references/checks.md`. Read both before the intake.

Shared rules live in the `using-appfollow` skill: `references/keyword-rules.md` (brand filter, relevance, keyword list health, small apps),
`references/spend-guard.md` (depth and credits), `references/costs.md` (per-call prices),
`references/skill-connections.md` (when to recommend another skill, and the files skills hand over) and
`references/tracking-log.schema.json` (the keyword tracking log).

## Flow

### 0. Session

`whoami` (see `using-appfollow`).

### 1. Free reads, before any question

All free (0 credits): `get_credits` (`available` = monthly allowance, `remaining`, `is_overdraft`,
`overdraft_value`), `list_collections` (each collection's `countries`, `defaultCountry`,
`collectionCode`), and `list_apps` with `extended: true` for each collection (title, current rating
and rating count; the competitor rows give the names the competitor-name filter needs).

### 2. Target app

- **Own apps** are `list_apps` rows with `isCompetitor: false` that are not archived. One own app on the
  App Store or Google Play: prefilled. Several: the intake's first question, as a numbered list (title,
  store, collection).
- **Collection.** It gives `apps_id`, `collectionCode`, the markets configured (`countries`) and the
  rivals whose category ranks and ratings can be read. An app in several collections: ask which, defaulting to the first one in
  `sortedCollections` order.
- **Store code.** `list_apps` gives the long name; calls take the short code (`itunes` = `as`,
  `googleplay` = `gp`).
- **Untracked app.** No own app, or the user means an app in no collection: ask for its name or store
  link. Only C1 and C5 run, at the cost in
  `references/depth-and-budget.md`, stated at the top of the report. Offer the `search` skill to track
  it.

### 3. Intake: one message

Ask only what the request left open. The reply "go" accepts every default.

1. **App and store** — only when the account has more than one own app.
2. **Markets** — default: the collection's `defaultCountry`. A global request, several markets, or a
   market outside the collection follow `references/depth-and-budget.md`, and the markets are settled
   before the first paid call.
3. **Depth** — default from the allowance and balance (`references/depth-and-budget.md`). Show each
   depth with its credits per market and its check count; a depth the balance cannot cover is shown as
   not affordable, with the shortfall. In overdraft, say so and say the run adds to it.

Optional items, each with its default:

4. **Goal** — more search installs (default), why rankings or installs dropped, comparison with rivals,
   or preparing a metadata update. The goal orders the report sections and the priorities; it never
   changes the calls. For a metadata update, ask for the listing paste.
5. **Rivals by name, and a paste of the listing text** — the Google Play short description, the App
   Store keyword field. Default: none.
6. **Store console** — is App Store Connect or Play Console connected to AppFollow: yes, no, or not
   sure (default)? Ask only when the depth is Standard or Deep.
7. **A tracking log** from the `keyword-tracking` skill, for the app and market, at
   `appfollow-tracking/<store>-<ext_id>-<country>-<device>.json` in the working folder (short store
   code, country in lower case), or pasted on a host that cannot read files. Default: none. With a log,
   the report shows how the main terms moved since its last run and lists its open actions
   (`references/checks.md`, keyword rules).

Once the app and markets are known, if not even the cheapest run they allow fits the balance,
stop: state the balance, that run's cost and https://appfollow.io/pricing,
and make no paid call.

End the message with the plan line for the defaults: the most paid calls and credits it can take,
as "up to" (`references/depth-and-budget.md`). If the reply changes the plan, state the new line and
wait for "go" before the first paid call.

### 4. Run

- **Spend guard.** Follow `references/depth-and-budget.md` exactly: the order of reads, a free
  `get_credits` before each market, each date-range read and the AI review summary, never a call above
  the balance, and a partial report on a credit error.
- **Markets** run one after another, in the user's order.
- **Inputs and scores** follow `references/checks.md`: main terms (never a brand term), search
  rivals, the keyword rules, listing text, the ratings window, then C1 to C8. The keyword rules are
  the `using-appfollow` skill's `references/keyword-rules.md` (competitor-name filter, relevance, keyword list
  health, small apps).
- **Errors.** A refused call never fails the audit (the `using-appfollow` universal rail): the checks
  it feeds are "not run", with the error code verbatim. Rival keyword reads cover any search rival; rival
  category ranks and ratings, only rivals in the collection.

### 5. Report

Fill `references/report-template.html`, in this order, so what to do comes before the evidence for it:
header (app, store, markets, depth, credits spent), the headline and top finding for each market, the
priorities (one list, each tagged with its markets), the proposed text for each market, the check table,
the keyword-gap, close-to-page-one, search-presence, keyword-list, rating and installs sections, the KPIs, the
re-audit changes when a previous findings file was given, the call list, and the closing note. Word it
for the app's owner, per "Report wording" in `references/checks.md`. HTML-escape every value that comes from a tool response or the store (app titles, terms, rival names, listing text) before it goes
into the template: only the skill's own fixed markup (rows, cells, state spans, tiles) is written as HTML.

- **Call list.** Every paid call: tool, arguments, credits, and the check it fed. Its sum is the credits
  spent and never exceeds the plan line's top.
- **Evidence.** Every number in a check row names what was read and the data date it came from.
  Missing data is written "not available", never estimated.

## Hand-offs

Recommend another skill only when a trigger in the `using-appfollow` skill's `references/skill-connections.md` holds, at most 2 per
report, with the reason in this report's numbers and the cost:

- untracked app: the `search` skill tracks it;
- search rivals outside the collection: the `competitors` skill tracks them, so their category ranks and
  ratings can be read;
- a poor keyword list, every tracked title term outside the top 100, keyword gaps or close-to-page-one
  terms at fix, or a priority on C2, C3, C4 or C5 (its metric is keyword ranks): the `keyword-tracking` skill. Given this
  audit's `findings.json`, it proposes the noise terms as drops for the user to pick, except terms the
  tracking log keeps, and follows the gap and close-to-page-one terms and the priorities up at each
  check-in.

The audit itself never adds an app, a keyword or a collection. It never writes to the tracking log
except to add its priorities as actions, with ids `aa-<n>` (n one more than the highest number with that
prefix, 1 when there is none); only the user marks an action done or dropped. Check the log against
the `using-appfollow` skill's `references/tracking-log.schema.json` before writing it.

## Emit

Produce `aso-audit-<app-slug>-<date>.html` (fill `references/report-template.html`) + `findings.json`
(`appfollow.toolkit.findings/v1`, `report_type: "aso_audit"`). The `findings.json` must conform to the `using-appfollow` skill's `references/findings.schema.json` before it is written. Deliver by what the
host can do: if it can write files, write them and state the paths; if it renders HTML artifacts,
publish the HTML report as one; otherwise give the Markdown report in the reply (or in the host's
document surface, when it has one); whenever `findings.json` was not written to a file, include it in a
fenced `json` block. When a tracking log was given, write it back with this audit's priorities added,
or, when it was pasted, give it in a fenced `json` block to save. Tell the user their own connected
agent can file the findings into their tracker.

**Findings shape.** `scope` holds the target app only (`type: "app"`); search rivals go in the top-level
`competitors` block. One finding per check per market:

- `type: "aso-audit-check"`, `check_id` (`C1` to `C8`), `state` (`pass`, `watch`, `fix`, `not_run`,
  `not_available`, `not_enough_data`, `not_scored`), `store`, `ext_id`, `market` (two-letter code, `all` for the
  global read), `depth` (`quick`, `standard`, `deep`).
- `severity`: fix is `high`, watch is `medium`, anything else `info`. `status: "proposed"`.
- `dedup_key`: `<store>:<ext_id>:<market>:<check_id>`, the key a re-audit matches on.
- `evidence[]{source:"mcp:<tool>", args, observed, at}` for each call the check read. `observed`
  holds only the fields the check used, never a raw response: some responses carry request details
  that do not belong in a file the user shares. The C5 finding's `observed` lists the terms scored, and
  the C3 and C4 findings' `observed.terms` list their terms.
- **For the `keyword-tracking` skill:** one finding for each market (`type: "aso-audit-keyword-list"`,
  `store`, `ext_id`, `market`, `dedup_key` `<store>:<ext_id>:<market>:keyword-list`, `severity: "high"` when the list is poor,
  `severity: "info"` when it is not poor), with `observed.noise_terms` (the full noise list),
  `observed.title_terms` and the coverage, and one `type: "aso-audit-priority"` finding for each priority and each market it names, with `store`, `ext_id`, `market`, `element`, `change`, `metric` and `read_on`. A priority finding's `dedup_key` is
  `<store>:<ext_id>:<market>:priority:<source>`, where `<source>` is the check it comes from (`C1` to
  `C8`) or `keyword-list`; its severity follows the source check's state (fix `high`, watch `medium`,
  `high` for a poor keyword list, `medium` for the ratings priority (C7 not enough data)), with `status: "proposed"`. These fields are the hand-over
  the `using-appfollow` skill's `references/skill-connections.md` describes.

`coverage.credits_spent_estimate` is the call list's sum.

```json
{
  "report_type": "aso_audit",
  "scope": { "type": "app", "apps": [ { "store": "as", "ext_id": "...", "title": "..." } ] },
  "competitors": [ { "store": "as", "ext_id": "...", "title": "...", "country": "us", "device": "iphone", "tracked_before_run": true } ],
  "findings": [ { "id": "us-C5", "type": "aso-audit-check", "check_id": "C5", "state": "watch", "store": "as", "ext_id": "...", "market": "us", "depth": "quick", "severity": "medium", "status": "proposed", "dedup_key": "as:...:us:C5", "title": "...", "description": "..." } ]
}
```
