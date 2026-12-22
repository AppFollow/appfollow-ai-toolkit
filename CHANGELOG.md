# Changelog

All notable changes to this project are documented here. Format follows Keep a Changelog; versions
follow SemVer.

## [Unreleased]

### Added

- `get_reviews_filter_values` lists the distinct app versions, device OS versions or device names of the reviews of one
  collection or one app over a period, for 12 credits a call.

## [2.0.1] - 2026-12-15

The first release of the 2.0 line. Breaking: `aso-analysis` is now `keyword-tracking`.

### Skills

- `keyword-tracking` replaces `aso-analysis`: a baseline full review, check-ins against its own
  tracking log, candidates to track, and adding and removing tracked keywords after a preview. A
  full review costs up to 144, 204 or 324 credits (Quick, Standard, Deep) for one app, country and
  device with one page of each keyword list read, plus 24 for each further page; a check-in costs 24
  credits plus 12 for each further page.
- Moving to it: the `/aso-analysis` command points to `/keyword-tracking` for now, and MCP hosts see
  only `keyword-tracking`. If you installed the skills with `npx`, delete the old `aso-analysis`
  folder: re-running the install does not remove it.
- The tracker lists noise terms and removes only the ones you select, after a free preview, at 24
  credits a call. It checks your balance first.
- Adding keywords is free and previewed first; nothing already tracked is dropped.
- On request, `keyword-tracking` also reads keyword ideas, translations into another country's
  language, day-by-day ranks, search downloads, listing changes, in-app events, featuring and custom
  listings, each with its price told first.
- `keyword-tracking` keeps your noise verdicts between runs, and your own call on a term always
  wins. Rival app names are caught by their full title, and a damaged tracking log is backed up
  before any repair.
- `aso-audit` skill and `/aso-audit` command: a read-only audit of one app per market, with eight
  scored checks, up to three dated priorities and draft listing text. A run costs up to 96, 180 or
  480 credits a market (Quick, Standard, Deep). Its keyword gaps read search rivals outside your
  collection too.
- Category rank, installs by source and listing text suggestions moved from the old ASO report to
  `aso-audit`.

### Keywords and ASO

- `research_keywords` in the tool map, read-only list, cost list and tool allowlist (12 credits a
  page, 24 with difficulty and effectiveness): keyword ideas on request and your candidates' scores
  in `keyword-tracking`, a competitor's keywords on request in `competitors`, and rivals outside
  your collection in `aso-audit`.
- `localize_keywords` in the tool map, read-only list, cost list and tool allowlist (48 credits a
  call of up to 50 tracked keywords; it writes nothing): used on request by `keyword-tracking`.

### Other

- The tool map no longer calls itself the complete set of server tools: the server also has tools it
  does not list, such as its AI Topics tools.
- Runs on an account with an MCP usage limit are sized to the lower of the credit balance and the
  remaining amount of that limit.

## [1.5.0] - 2026-12-12

### Added

- `list_reply_agents`, `get_agents_performance`, `get_agents_kpi`, `get_agents_breakdown` and `get_automation_performance` in the tool map, cost list (free, then 12 cr per started 14 days of the period), read-only list and tool allowlist; the feedback-analysis skill names them as optional on-request calls. The four agent tools answer the account owner and admins only. They need the Full agent performance plan feature (`agent_performance_full`).
- `get_custom_listing_changes` and `get_custom_listings` in the tool map, cost list (12 cr per call), read-only list and tool allowlist; the ASO skill names them as optional on-request calls outside the depth estimate.
- `add_keywords` and `remove_keywords`, with their previews, in the tool map, cost list (adding free; removing 24 cr per confirmed call, nothing removed = not charged) and tool allowlist. The ASO skill's add-keyword loop previews the real change with `add_keywords_preview` and adds with `add_keywords`: no list read and no whole-list replace; an answer with `previewMode: true` means nothing was written. A remove step runs only on the user's explicit request, after a `get_credits` check (a refused hold pauses paid tools until 00:00 UTC). `add_keywords` returns with new semantics: it adds names and never drops any; the tool of the same name live until 2026-10-04 replaced the whole set.
- `get_listing_changes`, `get_in_app_events` and `get_app_featuring` in the tool map, cost list (12 cr per call), read-only list and tool allowlist; the ASO skill names them as optional on-request calls outside the depth estimate. `TOOL_DEPRECATED` joins the error-code list of the shared skill.
- `import_reviews` in the tool map takes `target` (`custom_source` default, `feedback_hub`) and `platform_slug`: the Feedback Hub target uploads into the Feedback Hub, the default keeps the classic Reviews feed.
- `get_feedback_hub_feed` and `get_feedback_hub_extra_keys` in the tool map, cost list and read-only list; the feedback-analysis skill reads Feedback Hub sources (Steam, Reddit, custom and other entry-point sources) through them. The `import_reviews` row states that each review needs `ext_created_at` and that the custom-source app must already exist.
- `get_keywords` in the tool map, cost list and read-only list: an app's tracked keywords in column groups (`base`: first- and last-day rank, rank change and popularity; `scores`: difficulty and effectiveness; `searchDownloads`: per keyword its share of the app's search downloads and the download count, each with its change over the period; `[]`: names only), 12 credits a page (none when only `searchDownloads` is asked), 12 more with `scores`, and 12 more per started 14 days of the window with `searchDownloads`, for pages of up to 100 keywords (50 not ranking, 1,000 names only). The aso-analysis skill reads search downloads through it only when the user asks.
- `get_keyword_rank_history` in the tool map, cost list (12 cr per started 14 days of the period, 1 to 10 tracked keywords alike), read-only list and tool allowlist: the daily rank of named tracked keywords, one answer per call. The aso-analysis skill reads a day-by-day rank series through it only when the user asks, with up to 10 names from the snapshot rows, the price told before a call over more than 14 days, and a read of more than 10 keywords split into calls of up to 10 names, with the number of calls and their total told first.

### Changed

- `get_listing_changes`, `get_in_app_events`, `get_app_featuring`, `get_custom_listing_changes` and `get_custom_listings` take the optional `include_media` (tool map, ASO skill): media URLs, at most 20 per card, at the same 12 cr per call. Pages hold 4, 25, 20 and 15 cards and 15 rows; with `include_media` 3, 25, 20 and 5 cards and 5 rows. The cost list states these sizes.
- `edit_keywords` and `edit_keywords_preview` are marked deprecated in the tool map, the cost list and the tool allowlist: every call answers `TOOL_DEPRECATED`; use `add_keywords` or `remove_keywords`.
- The aso-analysis skill reads keyword ranks, popularity, difficulty and effectiveness through `get_keywords` (`columns: ["base", "scores"]`, then `ranking: "notRanking"`); it no longer calls `list_keywords`, which is retiring. One app, country and device at the default depth costs 324 cr on the App Store (was 288) and 312 cr on Google Play (was 276). The competitors skill names the free app lookup of `get_keywords`; the tool map, the read-only list and the cost list describe the `get_keywords` column groups and their price.
- The skills now work the same in any MCP host, not only as a Claude Code or Codex plugin. Tool
  names are written without a host prefix (match the names, whatever prefix your host adds), file
  references are relative to the skill that holds them, a reference into another skill names that
  skill and the file, and every skill description is plain text with no trailing line break. Reports
  are delivered by what the host can do: written to files, with the paths stated, when it can write
  files; published as an HTML artifact when it renders them; otherwise given as Markdown in the
  reply, with `findings.json` in a fenced block whenever it was not written to a file. The findings
  schema moved from `schemas/findings.schema.json` to
  `skills/using-appfollow/references/findings.schema.json`, unchanged. The optional satisfaction
  check moved into its own reference, read only when `submit_feedback` is among the session's tools,
  and a `session_id` is now generated and sent only in that case. The ASO report is a current
  snapshot: the skill no longer promises trends, and its estimate no longer budgets sampling of
  past dates. The tool map and cost list no longer list a metadata tool the server never
  offered, so the metadata ladder starts from the app's own search card, then what the user
  pastes.
  `INSUFFICIENT_CREDITS` guidance now gives the real reason it can be a false positive: once one
  call costs more than the balance, the gateway blocks credit-spending calls for the whole account.
  The competitor audit no longer lists `/competitors` among its trigger phrases and says what to ask
  for to re-run it instead of quoting a command.

### Deprecated

- `aso_featured_apps` (allowlist, tool map, cost list now 0 cr, ASO skill): every call answers `TOOL_DEPRECATED`; use `get_app_featuring`.

## [1.4.0] - 2026-10-29

### Added

- The skills recognise a read-only connection (an account role other than owner or admin). They no
  longer offer or attempt writes there; they explain that an account owner or admin makes the change,
  and keep to the workspaces that connection can see.
- `remove_app` / `remove_app_preview`: remove an app from a collection (the inverse of `add_app`,
  200 credits, preview→confirm). The competitors skill now offers it when a rival was added by
  mistake, instead of warning that removal is impossible. The search skill shows how to undo a
  wrong add.

### Changed

- Credit costs follow the action-based prices: setup tools are free, adding an app is free,
  removing one costs 200, a list, report or rankings read costs 12, a date-range read costs 12
  for each started 14 days, the
  reviews summary costs 24 (two 12-credit reads, whatever the date range), replying to or
  reporting a review costs 3, and AI work on a batch costs 48. The cost list, the aso-analysis
  estimate and the search skill show the new prices.

## [1.3.0] - 2026-10-21

### Added

- Google Play testing feedback on request: `get_reviews` takes an optional `testing_feedback` flag.
  For a Google Play app, `true` returns only reviews left on a closed or open testing track and
  `false` or absent only public reviews — never both in one call for that app; other stores ignore
  the flag and keep returning their public reviews, so a `true` call is scoped to one Google Play app
  with `ext_id`. The feedback report pulls it as a separate pass, one Google Play app at a time, when
  asked. It needs the app's Google Play Console connected to AppFollow; without that the pass comes
  back empty, not as an error.

### Changed

- The Codex plugin listing now shows a short tagline ("App reviews, ratings & ASO") and links to
  the AppFollow support site, matching the support link the Claude plugin manifest already carried.
- The keyword write pair is now `edit_keywords` / `edit_keywords_preview` (was `add_keywords` /
  `add_keywords_preview`) and is documented as replacing the tracked keyword set for one
  collection, country and device. The aso-analysis add-keyword loop now sends the current set plus
  the selected candidates, so existing keywords are never dropped.
- Workflows follow the new contracts of the eight MCP tools that moved to AppFollow's public API v3
  (`list_collections`, `list_apps`, `add_app`, `get_reviews`, `get_reviews_summary`,
  `get_ratings_history`, `get_gp_console_ratings`, `reply_to_review`). Review reads and summaries take
  the collection's `apps_id` (`collectionId` from `list_collections`), with `ext_id` to narrow to one
  app, so the feedback report pulls a whole collection's reviews in one paged call instead of one loop
  per app, and review pages follow `nextCursor` (passed back as `cursor`) instead of page numbers.
  `get_ratings_history` needs no collection lookup: it takes `ext_id`, the short `store` code and one
  `country` (default `all`, worldwide) and returns the full series in one call, with no `limit`.
  `get_gp_console_ratings` takes `apps_id` + `ext_id`, `reply_to_review` takes `apps_id` + `store`, and
  `add_app` takes ten short store codes plus `is_competitor` / `has_translation` — the competitor audit
  now adds rivals with `is_competitor: true`, so a rival counts as a competitor, not as one of the
  user's own apps. `list_apps` reports the long store name; the tool map lists the short code each one
  maps to. The competitor audit's new-ratings read (incremental average and star split) is App Store
  only: `get_ratings_history` has no incremental series for Google Play.

## [1.2.1] - 2026-10-08

### Added

- README Quick start now names both install paths as copy-pasteable commands: the plugin
  marketplace source and the skills-only `npx skills add …` install, with a note that the latter
  does not bring the bundled MCP connection.
- The plugin listing now carries an icon, documentation, support, privacy and terms links, and
  names the MCP server it connects to; `SECURITY.md` gained a **Credentials** section stating that
  the toolkit reads no token or API key.

### Fixed

- The shipped icon and logo were a corrupt PNG that no viewer could decode. Both are now the
  official 512×512 AppFollow mark.

## [1.2.0] - 2026-09-08

### Added

- `get_server_info` in the tool map, the read-only list and the credit-cost table. The MCP server
  has always served it on the public pod (deployed build sha plus liveness, free, no arguments);
  this toolkit simply never named it, so a host-side read-only allowlist built from
  `read-only-tools.md` silently excluded it.
- New `competitors` skill (`/competitors`): finds an app's real competitors in one region on either
  or both stores from live store search, adds the chosen ones to tracking, and reports share of
  search, not-yet-tracked rivals, category position, and 30-day rating velocity with a star
  breakdown — as a self-contained HTML report plus a `report_type: "competitors"` findings file.

### Fixed

- The `session_id` rule in `SKILL.md` said to pass `session_id` on **every** tool call, but
  `get_server_info` takes no arguments at all -- a compliant caller would have sent it an invalid
  arg. Added an explicit exemption.

## [1.1.0] - 2026-08-03

### Changed

- Reviews guidance aligned with the MCP `get_reviews` contract: the tool is per-app
  (`ext_id` required — `collection_name` is no longer accepted); a collection is gathered by
  looping `list_apps`'s ext_ids, and paging stops when `reviews.page.next` is null.

## [1.0.1] - 2026-08-01

### Fixed

- Codex marketplace descriptor (`.agents/plugins/marketplace.json`): plugin `source` used the
  git/URL form `{"source": "url", "url": "./"}`, which Codex rejects for a plugin living in this
  same repo. Now the local-path form `{"source": "local", "path": "./"}`.

## [1.0.0] - 2026-07-15

First stable release of the **AppFollow AI Toolkit** — a Claude Code + Codex plugin that turns the
public AppFollow MCP server into ready-made analyst workflows. Everything runs on the user's own
OAuth-authenticated MCP session and workspace credits; there is no bundled API client and no secrets,
and only public MCP tools are ever referenced.

What's included:

- **Skills** — `using-appfollow` (always-loaded discipline: session opening, a single
  20%-of-remaining credit gate, the preview → approval → confirm write ritual, the shared error-code
  vocabulary, and the optional feedback flow); `search` (find and start tracking apps);
  `aso-analysis` (keyword report tiered by AppFollow's real effectiveness score, an interactive
  add-keyword loop, and metadata suggestions); `feedback-analysis` (review KPIs with deltas, rating
  and sentiment trends, anomaly callouts, and ranked bugs + feature requests).
- **Output** — each report emits a structured `findings.json` plus a self-contained HTML and Markdown
  report; the user's own connected tracker agent can file the findings.
- **Packaging** — Claude Code and Codex plugin manifests with thin slash commands and a shared
  `.mcp.json` connection to the AppFollow MCP server. The plugin displays as "AppFollow AI Toolkit"
  in both UIs.
- **Licensing** — Apache-2.0.

The skills, the `findings.json` output contract, and the plugin manifests are stable from here: a
breaking change to any of them is a MAJOR version, never a MINOR or PATCH.
