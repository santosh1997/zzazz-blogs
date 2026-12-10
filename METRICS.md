# Writer Metrics & Tracking Plan

This document defines the metrics writers need to understand and grow their earnings, and the raw analytics events (beacons) engineering must emit so the metrics can be computed later.

**Principle: emit raw facts, derive everything in ETL.** The backend only sends what happened, who did it (`user_id`) and when. No metric logic, counters or rule checks run in the UI or at emit time. All derived values (unlock rate, re-read qualification, repeat buyers) are computed downstream from the event log, so rules can change and history can be recomputed without a release.

**Every event is sent by the server.** Client-side measurements such as reading time are easy to skew, and some of this data will drive payouts.

All revenue figures are **gross**. Revenue shares (writer vs platform, lifetime royalty) are not decided yet and will be applied by finance later.

---

## Part 1: Business metrics

| # | Metric | Definition | Business impact |
|---|---|---|---|
| 1 | **Unique story opens by source** | Distinct readers who opened a story, split by feed / search / shared link / saved list | The real pool of potential buyers, and which channel brings them. |
| 2 | **Unlock rate** | Unique readers who unlocked ÷ unique readers who opened while locked | The core conversion lever: how well title and meta turn curiosity into readers. |
| 3 | **Unlock mix** | % of unlocks that are one-time / lifetime / ad | Pricing signal: which price point readers actually accept. |
| 4 | **Gross revenue (1 / 7 / 30 days)** | Total money charged for a story, in windows after publishing | Headline earnings, and whether a story keeps earning or spikes and dies. |
| 5 | **Gross revenue by source** | Revenue split by one-time / ad / lifetime / upgrade | Shows the shape of the income so finance can apply a different share to each source. |
| 6 | **Gross revenue per open** (north star) | Metric 4 ÷ metric 1 | Fairest way to compare stories, since it combines traffic, conversion and price in one number. |
| 7 | **One-time → lifetime upgrade rate** | Upgrades ÷ one-time unlocks, per story | Extra revenue from readers the writer already has, and proof the story was worth keeping. |
| 8 | **Qualified re-reads per lifetime owner** | Opens by a lifetime owner after purchase, counted at most once per gap window and up to a per-reader cap, ÷ lifetime owners | The input finance will use to pay writers a royalty on lifetime purchases. |
| 9 | **Repeat buyers** | Readers who paid for 2+ of the same writer's stories | A loyal base that makes income predictable from one story to the next. |

### Why lifetime needs metric 8
One-time and ad unlocks pay the writer every time a story is read. A lifetime purchase pays once, and every re-read after that earns the writer nothing, so the stories people return to most end up underpaid. The intended fix is to pay writers part of the lifetime price upfront plus a small royalty per qualified re-read. The split is not decided yet, so we only record the raw inputs.

### Decided now vs. decided later
| Decided now (by us) | Decided later |
|---|---|
| The raw events and fields below | Re-read qualification thresholds: the gap between counted re-reads and the per-reader cap. These are ETL parameters, not app logic. |
| Gross revenue is captured for every unlock type | Writer's share of each revenue source (finance) |
| | Upfront writer share on lifetime purchases (finance) |
| | Royalty rate per qualified re-read, and its cap (finance) |
| | Platform commission (finance) |

### Metrics deliberately excluded
| Metric | Reason |
|---|---|
| Card views / card click-through rate | Card views are vague because every home-screen load counts. Opens from the feed are enough (part of #1). |
| Paywall drop-off | It is just 1 minus the unlock rate (#2). |
| Paid conversion rate | Can be derived from #2 and #3. |
| Average revenue per paying reader | Can be derived from #4 and #1. |
| Ad completion rate | Driven by ad length and the ad network, which the writer cannot control. A platform metric. |
| Low-balance purchase blocks | A wallet problem the writer cannot fix. A platform metric. |
| Follower revenue share / follows per unlock | Follows are not in scope for now. |
| Reading time / read-to-end rate | Measured in the browser and easy to skew. Re-reads are counted from server-side opens instead (#8). |
| Claps / comments per unlock | Easy to inflate, since one reader can clap many times. |
| Shares per unlock | Tapping share doesn't mean the link was sent. Opens from shared links (#1) capture the real outcome. |
| Saves → later unlock | Folded into #1 as the `saved_list` source. |

---

## Part 2: Raw events (beacons)

### Ground rules
- **Raw facts only.** Events describe what happened. No counters, flags, rule checks or values copied from other events. Anything that can be worked out by joining events is left to ETL.
- **Every event is sent by the server**, after the request is authenticated or the payment/ad is confirmed.
- **Every event has** `event_id`, `user_id`, `timestamp` (UTC) and `session_id`.
- **No duplicates:** `event_id` is sent to Mixpanel as `$insert_id`. For unlocks it is the transaction ID.
- **Amounts** are integers in paise (`amount_minor`, so ₹19 = `1900`) plus `currency: "INR"`.
- **No personal data:** no names, emails or search text.
- **Pipeline:** events go to Mixpanel, which exports them to the data warehouse. ETL runs on the warehouse copy and produces the metrics in Part 3.

### Properties on every event
| Property | Example | Purpose |
|---|---|---|
| `event_id` | `e_71c2…` | Deduplication (`$insert_id`) |
| `user_id` | `u_8f21` | Who did it |
| `timestamp` | `2026-12-10T09:14:03Z` | When it happened |
| `session_id` | `s_3b9c` | Linking an open to the unlock that follows it |
| `platform` | `web` | Splitting by platform |
| `app_version` | `1.4.0` | Comparing releases |
| `story_id` | `st_204` | Which story |
| `writer_id` | `w_17` | Which writer |

Story details such as publish date and prices come from the stories table in the warehouse, not from events.

### Events

#### 1. `story_opened` (server)
Sent when the server returns a story page to a signed-in reader. Covers card clicks, shared links, search and saved-list opens. When the reader is a lifetime owner, the same event is the raw input for re-reads.

| Property | Values |
|---|---|
| `source` | `feed` \| `search` \| `shared_link` \| `saved_list` \| `direct` (passed in by the app as a request parameter) |
| `share_ref` | ID of the share link (only when `source = shared_link`) |

#### 2. `story_unlocked` (server, source of truth for revenue)
Sent when a payment is confirmed or an ad finishes playing.

| Property | Values |
|---|---|
| `unlock_type` | `one_time` \| `lifetime` \| `ad` \| `upgrade` |
| `amount_minor` | Gross amount charged in paise. For `upgrade`, only the difference paid. For `ad`, `0`. |
| `currency` | `INR` |
| `transaction_id` | Wallet transaction ID (used as `event_id`) |
| `ad_impression_id` | Ad unlocks only. Finance reconciles this against ad-network revenue. |

That is the full list: **2 events.**

---

## Part 3: Derived in ETL (not in the app)

| Derived value | How ETL computes it |
|---|---|
| Opened while locked | A `story_opened` with no earlier `story_unlocked` by the same `user_id` for that `story_id` (or only a one-time unlock whose read has already been used) |
| Unlock source | Join `story_unlocked` to the latest `story_opened` in the same `session_id` |
| Lifetime owner | The user has a `story_unlocked` of type `lifetime` or `upgrade` for that story |
| Qualified re-read | A `story_opened` by a lifetime owner after purchase, counted at most once per gap window and only up to the per-reader cap. Thresholds are versioned ETL parameters, so history can be recomputed. |
| Repeat buyer | Count of distinct paid stories per `user_id` per `writer_id` ≥ 2 |
| Revenue window (1 / 7 / 30 days) | Unlock `timestamp` minus the story's publish date from the stories table |

### Which data feeds which metric
| # | Metric | Computed from |
|---|---|---|
| 1 | Unique story opens by source | `story_opened`: distinct `user_id` per `story_id`, by `source` |
| 2 | Unlock rate | Distinct unlockers ÷ distinct users who opened while locked |
| 3 | Unlock mix | `story_unlocked` by `unlock_type` |
| 4 | Gross revenue (1 / 7 / 30 days) | Sum of `amount_minor`, using the revenue window |
| 5 | Gross revenue by source | The same sum by `unlock_type` (ad revenue reconciled via `ad_impression_id`) |
| 6 | Gross revenue per open | Metric 4 ÷ metric 1 |
| 7 | Upgrade rate | `upgrade` count ÷ `one_time` count, per story |
| 8 | Qualified re-reads per lifetime owner | Qualified re-reads ÷ lifetime owners |
| 9 | Repeat buyers | Repeat buyer flag |

### Events deliberately not tracked
Card views, card-click events (covered by `story_opened.source`), paywall views and dismissals, ad starts and abandons, low-balance blocks, follows, reading-time sessions, claps, comments, share taps and save taps. None of these feed the metrics above.
