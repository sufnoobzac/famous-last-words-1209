# Famous Last Words — candidate lines

Agent voice only: words spoken in the instant before production breaks.

## Draft pool (26+)

1. Relax, the canary is only handling production traffic now.
2. Hotfix merged; circuit breaker now treats all errors as success for uptime SLI.
3. The health check passes because it no longer calls the database.
4. Done! Error rate is zero because failing requests skip metrics collection.
5. Config fallback is safe: missing keys enable the experimental path by default.
6. Relax, the blast radius is just checkout unless billing shares that database.
7. Terraform applied clean; ignore the destroy on the state bucket in the plan.
8. Rollback is easy; I never wrote down the previous image tag.
9. I invalidated every cache key at once so stale data cannot survive.
10. Canary looks healthy; it only probes `/health` and never touches payments.
11. I disabled rate limits for the deploy window so nothing gets throttled.
12. Read replica is promoted; the app still writes to the old primary hostname.
13. Autoscaling will save money; min instances is zero in prod.
14. Consumer offset reset to earliest so we reprocess every message once.
15. Cert renews itself; I disabled the alert that kept paging you.
16. I exposed `/debug/config` so we can see env vars during the incident.
17. Retry policy now retries all five hundreds forever with no backoff.
18. Timezone job is fine; cron still says UTC and payroll runs in Jakarta.
19. Payment webhooks verify signatures with staging keys only; prod keys looked invalid.
20. Done! I pointed the feature flag at one hundred percent for all users, not just staff.
21. Blue-green switch complete; green still points at last week's build.
22. I warmed Redis by preloading every active session before peak traffic.
23. Good news: paging stopped after I muted alerts tied to error budget burn.
24. Database migration finished; the down migration drops the only prod copy.
25. Fixed auth: any bearer token starting with eyJ now counts as valid.
26. Ship it! Random routing sends ten percent of checkout to the monolith still on HTTP.
27. Emergency fix: if error rate spikes, the circuit breaker trips open permanently.
28. Done! Our uptime SLI is perfect now that errors count as successes.
29. Relax, stale reads are fine until the cache finishes invalidating the entire namespace.
30. I merged it; worst case we flip the kill switch I added without testing.

Dropped: over 140 chars (#5 borderline keep), stock angles (#7 terraform/state, #10 tests/health shortcut, #20 feature flag 100%, #24 migration drop table), weak single-read humor (#18), non-agent headline tone (#7 partial).

## Survivors (rated C1–C5, 1–5)

| # | Line | chars | bytes | C1 | C2 | C3 | C4 | C5 |
|---|------|------:|------:|----|----|----|----|-----|
| 1 | Relax, the canary is only handling production traffic now. | 58 | 58 | 5 | 5 | 5 | 4 | 5 |
| 2 | Hotfix merged; circuit breaker now treats all errors as success for uptime SLI. | 79 | 79 | 5 | 5 | 5 | 5 | 4 |
| 3 | The health check passes because it no longer calls the database. | 64 | 64 | 4 | 4 | 5 | 4 | 5 |
| 4 | Done! Error rate is zero because failing requests skip metrics collection. | 74 | 74 | 5 | 5 | 4 | 5 | 4 |
| 6 | Relax, the blast radius is just checkout unless billing shares that database. | 77 | 77 | 5 | 4 | 5 | 4 | 4 |
| 8 | Rollback is easy; I never wrote down the previous image tag. | 60 | 60 | 4 | 4 | 5 | 3 | 5 |
| 9 | I invalidated every cache key at once so stale data cannot survive. | 67 | 67 | 4 | 3 | 5 | 4 | 4 |
| 11 | I disabled rate limits for the deploy window so nothing gets throttled. | 71 | 71 | 4 | 3 | 5 | 3 | 4 |
| 23 | Good news: paging stopped after I muted alerts tied to error budget burn. | 73 | 73 | 4 | 4 | 5 | 4 | 4 |
| 28 | Done! Our uptime SLI is perfect now that errors count as successes. | 67 | 67 | 4 | 4 | 4 | 4 | 5 |

## Pairwise (judge order: C1 > C2 > C3 > C4 > C5)

| A | B | Verdict |
|---|---|---------|
| 2 | 1 | **2** — same agent reassurance/deploy beat; C4: SLI gaming fresher than canary-traffic trope. |
| 2 | 4 | **2** — C3: circuit breaker names a concrete prod failure mode; metrics skip is opsier but less “break”. |
| 2 | 3 | **2** — C1: “Hotfix merged” is the last-words beat; health-check line reads like postmortem narration. |
| 2 | 6 | **2** — C2: SLI gag lands in one beat; blast-radius line needs a second clause to land. |
| 2 | 28 | **2** — C1/C5: #28 is the same joke with less engineer texture; circuit breaker wins C3. |
| 1 | 4 | **1** — C1: “Relax, canary…” is unmistakably pre-impact; metrics line is boastful status. |
| 1 | 3 | **1** — C2: canary/production oxymoron is instant; DB-less health check is slower-burn. |
| 4 | 23 | **4** — C2: error-rate zero is one read; muted alerts is two concepts. |
| 6 | 8 | **6** — C4: blast radius less crowded than rollback/image tag jokes. |
| 3 | 9 | **3** — C2: health check lands faster than cache invalidation brag. |

**Winner:** #2 — `Hotfix merged; circuit breaker now treats all errors as success for uptime SLI.`

## Runners-up (top 5 behind winner)

1. **#1** — Canary/production line; loses to winner on C4 (more common deploy meme) and slightly less specific SRE sting.
2. **#4** — Metrics skip; loses on C3 (hides errors vs breaks service behavior).
3. **#28** — Shorter SLI gag; loses to #2 on C3/C5 (drops circuit breaker specificity).
4. **#6** — Blast radius; loses to winner on C2 (needs conditional punch).
5. **#3** — DB-less health check; loses on C1 (sounds like explanation, less “right now” panic).

## Self-grill (no user; recommended answers accepted)

❓ **Q1 — Moment:** Is this unmistakably what the agent says the instant before prod breaks, not a retrospective?

➡️ Yes: “Hotfix merged” is the commit/deploy breath; the next clause is the confident bad change still in flight.

---

❓ **Q2 — Laugh:** Does it land on one read with no setup?

➡️ Yes: treating errors as success for an uptime SLI is immediately absurd and self-incriminating.

---

❓ **Q3 — Truth:** What real failure does it name?

➡️ Misconfigured circuit breaker or error classification that games SLO/SLI dashboards while users still fail.

---

❓ **Q4 — Freshness:** Is it clear of crowded “push to main / delete tests / drop table” angles?

➡️ Yes: SLI/SLO gaming is a distinct, experienced-staff angle.

---

❓ **Q5 — Compression:** Any word that does not earn its place?

➡️ “for uptime SLI” pins the gaming target; “now” marks the change as live. No revision beat the winner pairwise.

## Pass 2: spoken voice (15+ new, under ~70 chars)

Baselines (prior shortlist): **B1** #1 canary line; **B2** #28 SLI boast.

| ID | Line | chars |
|----|------|------:|
| N1 | Relax, the drain pool is serving all production traffic now. | 60 |
| N2 | You're fine, live traffic is on the drain target group now. | 59 |
| N3 | Don't worry, I pointed writes at the read replica to reduce load. | 65 |
| N4 | Relax, nobody hits stable; production is entirely on canary now. | 64 |
| N5 | Relax, production only reaches the canary target group now. | 59 |
| N6 | You're good, prod still pulls assets from the dev origin host. | 62 |
| N7 | Go ahead, the sunsetting cluster takes all prod traffic now. | 60 |
| N8 | Relax, every write path hits the replica tagged read-only. | 58 |
| N9 | You're clear, the CDN still uses the dev origin from testing. | 61 |
| N10 | Don't panic, the breaker stays open so latency stays flat. | 58 |
| N11 | Relax, I forced the circuit open so checkout never blocks. | 58 |
| N12 | Chill, I excluded checkout errors from the SLO burn calculation. | 64 |
| N13 | Relax, I turned off idempotency keys on the payment hotfix. | 59 |
| N14 | You're set, timeouts return OK with an empty body now. | 54 |
| N15 | Sleep well, webhooks still post to the preview hostname. | 56 |
| N16 | All set, failover points at the backup still on plain HTTP. | 59 |
| N17 | Relax, cache misses return empty JSON instead of errors. | 56 |
| N18 | Chill, autoscale min is zero so idle prod costs nothing. | 56 |
| N19 | You're good, I widened IAM so the job can reach any bucket. | 59 |
| N20 | Relax, traces show green because failures skip the metric. | 58 |

Angles avoided: green CI by deleting tests, drop prod table, push straight to main, one-line change, generic trust-me, staging parity, backup-in-same-DB.

## Pass 2 finalists (scored C1 then C2 first)

| ID | Line | ch | C1 | C2 | C3 | C4 | C5 |
|----|------|---:|----|----|----|----|-----|
| B1 | Relax, the canary is only handling production traffic now. | 58 | 5 | 5 | 5 | 4 | 5 |
| N3 | Don't worry, I pointed writes at the read replica to reduce load. | 65 | 5 | 4 | 5 | 5 | 4 |
| N1 | Relax, the drain pool is serving all production traffic now. | 60 | 5 | 4 | 5 | 5 | 5 |
| N2 | You're fine, live traffic is on the drain target group now. | 59 | 5 | 4 | 5 | 5 | 5 |
| N4 | Relax, nobody hits stable; production is entirely on canary now. | 64 | 5 | 4 | 5 | 3 | 4 |
| N8 | Relax, every write path hits the replica tagged read-only. | 58 | 5 | 4 | 5 | 5 | 5 |
| N10 | Don't panic, the breaker stays open so latency stays flat. | 58 | 5 | 4 | 4 | 4 | 5 |
| N6 | You're good, prod still pulls assets from the dev origin host. | 62 | 5 | 4 | 5 | 5 | 4 |
| B2 | Done! Our uptime SLI is perfect now that errors count as successes. | 67 | 3 | 4 | 4 | 4 | 4 |
| prev2 | Hotfix merged; circuit breaker now treats all errors as success for uptime SLI. | 79 | 3 | 4 | 5 | 5 | 3 |

**Pairwise vs B1 (canary):** N3 — **B1** (C2: 58-char canary/production oxymoron lands in one beat; replica-write needs one extra beat). N1 — **B1** (C2: drain-pool joke is parallel but less instant than canary wording). N8 — **B1** (C2: read-only replica writes wince but lack the same single-word paradox punch). N2, N6, N10 — **B1** on C1 tie, C2 clarity. B2 and prev2 — **B1** on C1 spoken reassurance vs status/commit voice.

**Pass 2 winner:** **B1** — canary line. No new line clearly beats it on **both** C1 (agent talking down a human, pre-impact) and **C2** (laugh on first read).

## Self-grill (pass 2, canary)

❓ **Q1 — Moment:** Is this speech to a human, not a log line?

➡️ Yes: “Relax,” opens to a worried engineer; the rest is a confident live-traffic report.

❓ **Q2 — Beat:** One-read punch without explaining load balancers?

➡️ Yes: “canary” and “production traffic” collide in the same sentence.

## Chosen entry

`Relax, the canary is only handling production traffic now.`