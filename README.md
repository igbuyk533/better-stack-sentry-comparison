# Better Stack vs Sentry: What Each Plan Costs, How Hard Migration Is, and Which One Fits Your Team (Free Tier Compared Line by Line)

Sentry is still the deeper error tracker. Issue grouping, Suspect Commits, continuous profiling, and an AI agent that ships fixes as pull requests are things Better Stack does not match. Better Stack's case is breadth and price shape: logs with SQL, metrics, traces, uptime checks, on-call paging, and status pages on one bill, metered by data volume rather than headcount.

The entry prices sit $1 apart. Better Stack's Nano telemetry bundle is **$25/month billed yearly** ($30 monthly). Sentry's Team plan is **$26/month billed annually**. Which one you should buy depends on what you'd otherwise pay for a third and fourth tool, how many exceptions you actually throw, and whether your team can move without re-instrumenting anything.

> **Quick pick.** Application exceptions only, team already on Sentry, nobody carries a pager: stay on Sentry. Throwing more than 5,000 errors a month, or want uptime checks and a status page inside the same account as your error tracking: Better Stack's free plan covers 100,000 exceptions a month and Nano is the first paid step. 👉 [Compare Better Stack's plans and open a free account](https://betterstack.com/?ref=b-kaxc)

## Better Stack's plans and what each one is for

Better Stack splits billing into two meters: telemetry volume (logs, traces, metrics, errors, replays) and a license for each person who can be paged. Everyone else on the team costs nothing.

| Plan | What's included | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| Free (personal projects) | 100,000 exceptions/mo, 5,000 session replays, 30 GB metrics, 3 GB each of logs, traces and web events kept 3 days, 10 monitors + 10 heartbeats, 1 status page | $0 | Free | [Start free](https://betterstack.com/?ref=b-kaxc) |
| Nano (telemetry bundle) | 40 GB each of logs, traces and metrics, 30-day log retention | $25/mo yearly, $30/mo monthly | Annual or monthly | [Price Nano](https://betterstack.com/?ref=b-kaxc) |
| Responder | On-call schedules, unlimited phone/SMS/push alerts, iOS and Android apps, basic Slack and Teams alerts, 10 monitors + 10 heartbeats per license | $29 per responder/mo yearly, listed at $34 monthly | Annual or monthly | [Price Responder seats](https://betterstack.com/?ref=b-kaxc) |
| Slack & Teams incident workflows | Channel-per-incident and thread-per-incident workflows | $9 per responder/mo | Monthly | [Add incident workflows](https://betterstack.com/?ref=b-kaxc) |
| AI SRE | Token-metered incident investigation in Slack, Teams or an MCP client | $5 per million tokens, model rates vary | Usage | [See AI SRE](https://betterstack.com/?ref=b-kaxc) |

Usage beyond a bundle is metered. Errors cost **$0.000050 each**, so 5 million exceptions in a month is $250 with no per-seat fee. Logs are priced per gigabyte by data region: **$0.10/GB ingest plus $0.05/GB/month retention in Europe**, $0.15 plus $0.08 in the United States, $0.35 plus $0.18 in Singapore. Monitors and add-ons have their own line items: 50 extra monitors are $25/month ($21 yearly), 10 extra heartbeats $20/month ($17 yearly), an extra status page $15/month ($12 yearly), Okta or Azure SSO $5 per user per month (Google SSO is included), and audit logs or bring-your-own-bucket storage $250/month ($208 yearly).

The gap nobody mentions in the marketing tables: the same log volume costs roughly 50% more hosted in the US than in Europe. A 500 GB/month log pipeline is $50 of ingest in Europe and $75 in the US before retention.

## Sentry's plans, for reference

Sentry meters per event type on top of a plan fee, and its free plan is limited to one user.

| Plan | What's included | Price | Billing |
| --- | --- | --- | --- |
| Developer | 1 user, 5,000 errors, 5M spans, 50 replays, 5 GB logs, 5 GB application metrics, 10 dashboards, 1 uptime and 1 cron monitor, 30-day lookback | $0 | Free, no time limit |
| Team | Unlimited users, 50,000 errors/mo, 20 custom dashboards, up to 90-day lookback | $26/mo | Billed annually |
| Business | Unlimited dashboards, 1,000 metric monitors, enterprise quota management, SAML and SCIM (priced separately), sampled retention beyond 90 days | $80/mo | Billed annually |
| Seer (AI debugger) | Root-cause analysis on issues, pull requests with fixes, unit tests, pre-merge AI code review | $40 per active contributor/mo until December 8, 2026, then usage-based credits | Add-on to a paid plan |

Overages run $0.50/GB for logs (5 GB included), $1.00 per additional uptime monitor, $0.78 per cron monitor on pay-as-you-go, and roughly $3.75 per 1,000 session replays. Extra errors run about $29 per 100,000 on Team and about $87 per 100,000 on Business, so the cheaper plan is usually the better buy unless you actually need the enterprise controls.

**Seer's price changes in three days.** From December 8, 2026, Sentry moves Seer from $40 per active contributor per month to usage-based credits managed through a Seer Wallet with a daily spend limit and an on/off switch. Anyone evaluating this week should price both models rather than assume the contributor number holds.

## The free tiers decide more purchases than the paid ones

This is where the two products diverge most, and where most comparison articles wave a hand.

|  | Better Stack Free | Sentry Developer |
| --- | --- | --- |
| Errors per month | 100,000 exceptions | 5,000 errors |
| Session replays | 5,000 | 50 |
| Logs | 3 GB, kept 3 days | 5 GB |
| Tracing | 3 GB of traces, kept 3 days | 5M spans |
| Metrics | 30 GB | 5 GB application metrics |
| History | 3 days for logs and traces | 30-day lookback |
| Uptime | 10 monitors + 10 heartbeats + 1 status page | 1 uptime and 1 cron monitor |
| Users | Not per-seat | 1 user |

Read the two columns as different products. Better Stack gives you 20 times the error budget and a monitoring stack you can point at a side project this afternoon, but keeps logs and traces for three days, which means a bug reported on Monday for something that happened Friday is already gone. Sentry gives you a month of history and 5 million spans for tracing, then caps errors at 5,000 a month and locks the free plan to a single user, so it works for a solo developer and not for a team.

## Migrating from Sentry is a DSN change, with three exceptions

Better Stack accepts Sentry SDK payloads natively. You keep the SDK your app already ships, keep the same call sites, and point the DSN at Better Stack. No re-instrumentation, no new client library.

Three things need actual attention:

- **Next.js builds.** Repoint the build plugin's `SENTRY_URL` at Better Stack's sourcemap host and set `BETTER_STACK_API_TOKEN` as the CI secret. Errors flow without that step; readable stack traces don't.
- **Go services.** `sentry-go` pointed at Better Stack works out of the box, but if you want an exception tied to a Better Stack OpenTelemetry span, inject `trace_id` and `span_id` inside `BeforeSend` yourself.
- **Native mobile.** Better Stack's source map support covers JavaScript/TypeScript and React Native Expo/Hermes uploads up to 50,000 files or 4 GiB uncompressed per upload. It does not accept iOS dSYMs, Android ProGuard/R8 mappings, or obfuscated Dart symbol files. If you ship native iOS or Android, keep a second tool for those crashes.

👉 [Point your existing Sentry SDK at Better Stack error tracking](https://betterstack.com/?ref=b-kaxc)

## What five people on call actually cost

Better Stack quotes $145/month for a team of five responders ($29 × 5 on annual billing). Sentry has no paging product to sell you, so the equivalent stack is Sentry's plan plus PagerDuty at $245 to $415 a month for the same five people, plus a status page tool on top. That comparison is the whole argument for Better Stack in one line: you are not choosing between two error trackers, you are choosing between one vendor and four.

The AI line items invert the math for a different kind of team. Seer at $40 per active contributor per month costs a 15-developer team **$600/month on top of their Sentry plan**. Better Stack's AI SRE for five responders is **$145/month** and includes the platform underneath. The catch is what the two agents do. Seer reads a stack trace, opens a pull request, and writes the unit test. Better Stack's AI SRE reads the eBPF service map, traces, logs, and recent deploys, forms a hypothesis about why checkout latency tripled, and walks the responder through it in Slack.

👉 [Price Better Stack responders and telemetry together](https://betterstack.com/?ref=b-kaxc)

## Where Sentry is still the better buy

Three capabilities are worth paying for, and Better Stack does not have them.

**Continuous profiling.** Sentry produces function-level CPU profiles from production, so a slow endpoint resolves to a specific function and line. Better Stack's eBPF collector sees network calls, database queries, and HTTP traffic at the kernel level without code changes, which is excellent for service maps and terrible for answering "which function is slow." It does not profile inside the process.

**Issue grouping.** Sentry evaluates fingerprint, then normalized in-app stack frames, then exception type and value, then a parameterized message, while isolating application frames from framework noise. Built-in rules suppress Next.js chunk-load and React hydration noise, server-side stack trace rules apply without a redeploy, and a transformer embedding model merges stack variants that differ only cosmetically. Suspect Commits ties an issue to the pull request that introduced it. Sentry reports its grouping update cut duplicate issues by about 20%. Better Stack handles the same job through a Vector Remap Language pipeline that hashes the call stack, exception type, and a normalized message, and it respects Sentry's `fingerprint` arrays. It is inspectable and version-controllable through Terraform, which platform teams tend to like, but it is not doing semantic clustering.

**HIPAA.** Sentry offers a BAA. Better Stack does not support HIPAA, so anything touching protected health information ends the comparison there.

## The limits that appear after you buy

Sentry's log storage keeps 30 days of data, but the query window is 7 days on Developer, 14 on Team, and 30 on Business. Paying for storage you cannot query is a common surprise. Spike Protection covers errors, spans, and attachments; it does not cover logs, session replays, or application metrics, and issues you mark as Ignored still count against your quota unless you delete and discard them, add an inbound filter, or rate-limit the DSN. Per-project spend allocation is Enterprise-only.

On the Better Stack side, the three-day log and trace retention on the free plan ends most week-over-week debugging. eBPF collection requires Linux hosts. Session Replay has no published bundle-size or Total Blocking Time benchmarks comparable to what Sentry publishes, so if you run a heavy interactive frontend, measure INP and TBT in staging before turning it on for everyone. And the AI SRE investigates incidents; it does not write unit tests or review pull requests before merge.

Compliance splits cleanly. Better Stack publishes SOC 2 Type II and GDPR compliance and hosts in ISO 27001 certified data centers. Sentry publishes SOC 2, offers HIPAA BAAs, and lists ISO 27001 on its Enterprise tier. Check both trust pages against your own contract requirements rather than a comparison table.

## Which one to buy

- **Solo developer or a two-person project debugging app exceptions:** Sentry Developer, free, 30 days of history.
- **A team already on Sentry that uses continuous profiling or Seer's PR fixes:** stay on Sentry. Moving costs you the one capability you actually use.
- **More than 5,000 errors a month and no pager process yet:** Better Stack free, then Nano at $25/month billed yearly.
- **Anyone carrying a phone for on-call:** Better Stack Responder at $29 per responder per month yearly beats Sentry plus PagerDuty plus a status page on total cost, and by a wide margin.
- **Shipping native iOS, Android, or obfuscated Flutter:** keep Sentry for those crashes regardless of what you do with logs and paging.
- **Healthcare data:** Sentry, because Better Stack has no BAA.

Two things to confirm before you enter a card. Check the current Nano allowance and free-tier metrics figure on the pricing page, since bundled volumes change. And work out which region your logs will live in, because the same gigabytes cost 50% more in the US than in Europe and that difference compounds at volume.

👉 [Start on Better Stack's free tier and size the bundle from your real log volume](https://betterstack.com/?ref=b-kaxc)
