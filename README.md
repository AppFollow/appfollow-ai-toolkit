# AppFollow AI Toolkit

**Turn the live AppFollow MCP server into ready-made analyst workflows — for Claude Code and Codex.**

appfollow-ai-toolkit is a native plugin that connects to your AppFollow account over MCP and gives
your agent a set of guided workflows for app-store research and review analysis. No dashboards to
build, no queries to write — just ask, and the agent runs the workflow.

## What you can do with it

Find an app on the App Store or Google Play, dedupe it against what you already track, and — when your plan permits writes — add it to
AppFollow in a couple of turns — no manual search-and-copy-paste.

Ask for a **feedback report** on an app, a whole collection, or just a handful of apps you pick out
of a collection, and get back KPIs with period-over-period deltas, rating and sentiment trends,
anomaly callouts, and a ranked list of the top bugs and feature requests users are actually
mentioning — so you can see what people complain about without reading every review yourself.

Ask to **track your keywords** and the first run sets a baseline: where your tracked keywords rank,
which are worth it by AppFollow's effectiveness score, which tracked terms are noise, and which relevant
terms are worth tracking. Run it again each week and it compares with its own log, a file it keeps for
you, and tells you what moved, what entered or left the top 10, 30 and 100, and what came of last
time's changes. A check-in reads your keyword list twice, ranks and names: 24 credits for each app,
country and device, plus 12 for each further page. When you pick terms to add or remove, it applies
them through AppFollow after you approve a preview.

Ask for an **ASO audit** and get up to eight scored checks for each market — listing fill, top terms in the
text, terms close to page one, keyword gaps against search rivals, search presence, category and
featuring, rating health, installs by source — each marked pass, watch or fix, with the top finding
first, up to three dated priorities, draft listing text to edit, and a call list that ties every credit
spent to a check. It only reads, offers the depths and markets your credit balance covers, and states
the most it can cost before the first paid call.

Every report comes out as a self-contained HTML you can open and share, plus a structured findings
file your own tracker-connected agent can file as issues.

## What's inside

- **`using-appfollow`** — the shared discipline every other skill reads first: session setup, the
  preview-approve-confirm ritual for anything that writes data, and a common error vocabulary. You
  won't invoke it directly; the other skills do.
- **`search`** — find an app on the App Store / Google Play and start tracking it in AppFollow.
- **`feedback-analysis`** — the feedback report described above.
- **`keyword-tracking`** — keyword tracking as described above: a baseline, weekly check-ins from its own
  log, terms worth tracking, and adding or removing tracked keywords. It was called `aso-analysis`; the
  `/aso-analysis` command still points here for now.
- **`competitors`** — find an app's real competitors in one region from live store search results,
  add the chosen ones to tracking, and get a competitive audit: share of search, newly discovered
  rivals, category position, and 30-day rating velocity with a star breakdown.
- **`aso-audit`** — the ASO audit described above, at Quick, Standard or Deep depth per market.
- Thin slash commands (`/search`, `/feedback-analysis`, `/keyword-tracking`, `/competitors`, `/aso-audit`) that just
  point at the matching skill, plus one shared MCP connection (`.mcp.json`) to
  `https://mcp.appfollow.io/mcp` used by both hosts.

This toolkit ships **no bundled API client and no secrets**. Every tool call runs through the AppFollow
MCP server using your own OAuth-authenticated session, billed to your own workspace credits, and only
public MCP tools are ever referenced.

### Read-only tools (optional host allowlist)

If your MCP host lets you allow specific tools, [`references/read-only-tools.md`](./skills/using-appfollow/references/read-only-tools.md)
names the ones that only read. See your host's own documentation for how to apply an allowlist.

## Quick start

1. **Add the plugin** to your agent host from this repository (Claude Code: add it as a plugin
   marketplace source, then install `appfollow-ai-toolkit` from it; Codex: add it via the same
   repository using its own plugin config). The plugin bundles its skills and the `.mcp.json`
   AppFollow connection, so both hosts pick up the same MCP server automatically.

   ```
   /plugin marketplace add AppFollow/appfollow-ai-toolkit
   ```

   **Skills-only alternative (`npx`)** — if you would rather not install a plugin, or your host
   loads skills from disk instead of a marketplace, install just the skills:

   ```bash
   npx skills add https://github.com/AppFollow/appfollow-ai-toolkit --yes
   ```

   Re-run the command to pick up updates. This path installs the skills only — it does **not** bring
   the bundled MCP connection, so add the AppFollow MCP server (`https://mcp.appfollow.io/mcp`) to
   your host yourself, for example as a custom connector, before step 2.
2. **Authenticate** — the first AppFollow tool call opens your host's normal OAuth sign-in flow. All
   requests after that run under your own AppFollow account.
3. **Ask for a workflow**, either as plain language or a slash command, for example:
   - "Find our app on the App Store and start tracking it" / `/search <app name>`
   - "Build a feedback report for the last 30 days" / `/feedback-analysis <app or collection>`
   - "Track our keywords and tell me what changed" / `/keyword-tracking <app or collection>`
   - "Who are our competitors in this market?" / `/competitors <app> <country>`
   - "Run an ASO audit — what should we fix first?" / `/aso-audit <app> [markets]`

## License

[Apache-2.0](./LICENSE) © AppFollow. See [`NOTICE`](./NOTICE) for attribution.
