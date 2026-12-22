# Spend guard

How a report skill sizes a run to the account's credits. A skill that offers depths (Quick, Standard,
Deep) keeps its own call table and costs in its own depth-and-budget reference, and follows the rules
here. Per-call prices are in `references/costs.md`.

When `get_credits` carries `activity_limits.mcp`, the balance is the lower of `remaining` and
`activity_limits.mcp.remaining` wherever this file says `remaining`. In overdraft (`is_overdraft` true) the account
`remaining` does not count: the balance is `activity_limits.mcp.remaining`, and with no MCP limit there is no balance to
check.

## Default depth

1. **From the allowance.** `get_credits.available` (the monthly allowance) below 1,000 gives Quick;
   1,000 to 39,999 gives Standard; 40,000 or more gives Deep.
2. **Step down to the balance.** While the top of the depth's cost for this run, as scoped, is above
   `remaining`, step down one depth. A run that stepped down says so in its closing note.
3. **Nothing fits.** Once the scope is known (app, markets, devices), if not even the cheapest run it
   allows fits `remaining`, make no paid call: state the balance,
   that run's cost and https://appfollow.io/pricing.
4. **Overdraft.** When `is_overdraft` is true, state `overdraft_value` and that the run adds to it, and continue.

In the intake, show every depth with its top cost ("up to"). A depth above `remaining` is shown as not affordable, with the shortfall: its top minus `remaining`.

## Spend guard

1. **Plan line.** Before the first paid call, state one line with the ceilings only, as "up to": the paid
   calls and the credits for the whole scope. Credits spent never exceed the top; a run that skips reads
   spends less, and the call list shows which.
2. **Order.** Single reads first, cheapest first, then date-range reads, cheapest first. A skill's call
   table lists its reads in the order they run.
3. **Balance reads.** Call `get_credits` (free) before each market and before each date-range read.
   Never send a call that costs more than `remaining`. Before a market, its top must
   fit, or it is not started.
4. **Stop, don't fail.** When the guard stops a call, or a credit error (`INSUFFICIENT_CREDITS`) arrives,
   send no more paid calls and deliver a partial report: every missing part is named with its reason,
   and every market not started is listed in the closing note.

## Several markets or apps

Settle the scope before the first paid call. No market named: ask, with the collection's `countries` as
candidates and its `defaultCountry` as the default.

1. **Fit check.** Each market (or app) at the top of the depth's cost, against `remaining`.
2. **Doesn't fit.** Show how many fit at each depth (`remaining` divided by each top, rounded down) and
   ask the user to rank them. Run the top ones that fit, in that order. The rest go in the closing note
   as "not run", with what they would cost.

## Closing note

After every run: what was not covered, the credits left this month (`remaining` from a `get_credits`
read after the run), and https://appfollow.io/pricing, with no price in currency. Offer the next depth
only for what it would add for this app.
