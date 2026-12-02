# Notification delivery policy

Detection, analysis, durable recording and external delivery are separate. An
SMTP acceptance receipt alone does not establish acceptable message volume.

- A watchdog cycle retains all findings and queues one concise operational
  summary, at most once per rolling 24 hours. Raw diagnostics stay local.
- All SMTP entry points share a persistent, per-recipient rolling budget.
  The default is five admissions per 24 hours. Concurrent or uncertain attempts
  consume a slot. Accepted and uncertain identities remain protected after the
  budget window ends.
- `event.email_enabled` controls email without stopping monitoring.
  `event.email_mode` accepts `all` (compatibility), `daily_and_signals`, `daily_and_risk`, `daily`,
  or `off`. `event.email_daily_cap` is an operational user preference, not a
  market signal. These settings use the existing CLI/API config interface.
- `daily_and_risk` allows one dated daily summary and new observed price risk
  or high-severity risk news. Cosmetic rewrites of the same risk condition do
  not create new urgent messages. Ordinary news and maintenance items are
  summarized. A cheap fallback summary is queued during local hour 11 if no
  daily report has been admitted. No LLM call is needed for this fallback.
- Choose `daily_and_signals` for proactive opportunities as well as risk alerts. A verified price move
  on a watched asset, a sourced high-severity opportunity report or a qualified committee result
  can request a timely review. A holding's cost review additionally needs a current native price
  and a qualified cost in matching units. A futures/FX proxy cannot establish a bank purchase price.
  The rolling cap, daily summary slot, deduplication and channel controls still apply. Holdings
  outside the target list can receive market notices. To include verified positive holdings in an
  account’s automatic analysis scope, set the Boolean field `analyze_held_positions: true` in its
  `memory/strategy.md` frontmatter. The default scope covers configured targets. The event
  enable switch, severity threshold and existing analysis budget still apply. A disabled or
  cooling email channel does not prevent an authorized signal from reaching that budget.
  New market causes use the configured event recall window for fresh analysis independently of
  channel expiry. Generated plan alerts are rechecked against the same account’s current plan
  and its sealed parent before delivery or dispatch.
  Publishing an approved Bank of Taiwan quote in the active instance immediately checks review
  plans, user price alerts and qualified below-cost opportunities. A quote published to an
  explicit alternate data directory is available to that directory's own scanner. Publication and scanning
  share the same quote and reuse an existing approved opportunity request for that quote.
  The review window still ends when the bound quote expires or the qualifying condition
  ceases to hold. When one quote crosses both plan levels, they can share a review. A later
  crossing keeps its own review.
  Next-posting plans use the Bank of Taiwan product hours and the holiday calendar published by
  the analysis cutoff. A plan up to the next session's opening has no eligible review window.
  An independently approved completed-session tape can cover the first scheduled session after
  a long holiday. That approval binds the calendar sources and ends at the scheduled close.
  Each trigger still needs a separately approved, current two-sided posting.
  An independently completed review can cover the exact scoped posting and plan trigger.
  An originating request that already owns the review keeps its own completion and notice.
  A new verified below-cost crossing can request a revision during the general analysis
  cooldown. The daily budget and pending risk reviews still take priority. When a market
  opportunity already covers the same posting, it uses one analysis request and keeps its
  original public evidence and expiry.
  For a bank gold position tracked through `GC=F`, a generated plan can monitor
  `futures_fx_cny_per_gram`. A fresh gold futures price and USD/CNY rate must jointly
  confirm the converted reference price before the service queues an internal review.
  The bank's subscription and redemption quotes and fees are separate inputs to any
  customer execution or after-cost comparison. Older thresholds keep their original meaning.
  Newly retrieved news carries its reported publication and retrieval clocks.
- A deferred message has not been delivered. Its original content and retry
  state remain in the outbox. Old or undated reports cannot consume today's
  daily slot. Replacement notices inherit the original expiry.
- Market notices omit account quantities and PnL. Old queued notices are
  sanitized before delivery. Replacement channels do not resend an accepted,
  uncertain or in-flight original channel.

For an account requesting both types of alert, choose `openinvest config --set event.email_mode daily_and_signals` and enable `event.risk_alerts_enabled` for its risk channel. Ordinary news stays in the summary. The new mode is used for the local replay; the live account keeps its saved settings until configured there.

Other examples: `openinvest config --set event.email_mode daily_and_risk` and
`openinvest config --set event.email_enabled false`. This never changes a
committee verdict, trading authority or a learning qualification.

### Activation of new size-free proactive holder notices

Manual queries can display a qualified direction while the order size remains unknown.
Automatic distribution of this *new* notice starts in shadow for every ledger, symbol and
use. Existing qualified committee notices keep their original policy. The prospective
scorer is read-only. A passing model response or a passing backtest cannot activate a channel.

On the server, use the actual account's `INVEST_HOME`. These commands operate only on
the new direction-distribution gate:

```sh
python -m openinvest.services.holder_direction_release status --data-root "$INVEST_HOME" --symbol YOUR_SYMBOL --objective protection
python -m openinvest.services.holder_direction_release identity --data-root "$INVEST_HOME" --symbol YOUR_SYMBOL --objective protection
python -m openinvest.services.holder_direction_release enable --data-root "$INVEST_HOME" --symbol YOUR_SYMBOL --objective protection --bundle /private/reviewed-release.json
python -m openinvest.services.holder_direction_release disable --data-root "$INVEST_HOME" --symbol YOUR_SYMBOL --objective protection
```

Use `growth` for increasing exposure and `protection` for reducing exposure. The dossier
has four keys: the preregistered `protocol`, the prospective scorer's complete `score`, a
`release` manifest, and three `reviews`. The manifest contains the exact `identity`
output plus `author`, `protocol_sha256`, `score_sha256` and `final_dataset_sha256`.
All digests use the repository's canonical JSON digest. A host client’s self-reported CIO or verifier model cannot activate automatic notices. The in-force backend model and code,
the outbox scope, instrument, objective, final-set reservation and matching prospective
candidate registration must match. Both the prediction and action results must pass.
Each independent data, statistics and engineering reviewer records `role`, `reviewer`,
`release_sha256`, `conclusion: passed` and an empty `open_blockers` list. The three
reviewers and candidate author must be distinct.

The administrative eligibility registry must already authorize advice use for the
content-addressed `release:holder_notices:<release digest>` with the exact parents
`protocol:<protocol digest>`, `evaluation:<score digest>`, `dataset:<final dataset digest>`
and all `review:<review digest>` records. Registration, independent review and
approval happen before activation. The activation command cannot create these grants.
A model change, code or configuration drift, a missing parent, revocation or disable
stops the new channel. Queued directions are checked at each recipient attempt.
No execution, learning, sizing or publication authorization is issued by this switch.
