# PowerOutageMap GridFeed — SEO Strategy & Traffic Plan

**Repo:** [disasterdb/poweroutagemap_gridfeed](https://github.com/disasterdb/poweroutagemap_gridfeed)  
**Related:** [poweroutagemap.live](https://poweroutagemap.live), live delta feed at `https://geocolour.b-cdn.net/poweroutage/outages-changes.json`  
**Status:** English-first. Language expansions (PT/ES) later once volume is proven.  
**Last updated:** 2026-12-14

## Unique Differentiator

Competitors (PowerOutage.us, MassOutage, PowerOutageTracker, Outage Pro, PowerOutageMap.live maps, etc.) primarily surface **current** customer counts and geographic maps.

**GridFeed is different:** it is built on discrete **5-minute delta events** from the changes feed:

- `type`: `new` vs `restored`
- Absolute and net `delta` (customers)
- Level: region / county
- Place / country rollups
- Persistent 5-minute **cycles** with stable URLs

This lets us own language around *changes*, *updates*, *restorations*, *what just happened*, and *biggest movers* instead of competing head-on for pure map queries.

During storms or large events the feed already shows large absolute moves (e.g. 100k+ in Brazilian regions). That is high-value, shareable, and SEO-friendly content.

## Keyword Strategy (English First)

### High-volume terms we can still capture (place / country / dashboard pages)

Approximate US monthly volumes from public SEMrush-style data on poweroutage.us (Nov 2026):

| Keyword                  | Approx. volume | Intent          | Notes                                      |
|--------------------------|----------------|-----------------|--------------------------------------------|
| power outage             | ~90,500        | Informational / navigational | Core head term                    |
| power outage map         | ~60,500        | Navigational    | Dominated by PowerOutage.us               |
| power outages            | ~33,100        | Informational   |                                            |
| map outages              | ~27,100        | Navigational    |                                            |
| poweroutage              | ~12,100        | Navigational    |                                            |
| us power outage map      | ~18,100        | Navigational    |                                            |

Longer local and near-me variants are the real volume goldmine and convert better:

- `power outages near me`
- `live power outages`
- `current power outages`
- `[city / state / county] power outage`
- `is the power out in [place]`
- `power outage [utility name]`
- `how many customers without power in [place]`

### Delta- and update-specific terms (our edge)

These have lower competition because most sites only show static counts:

- `power outage updates [region / country]`
- `new power outages today`
- `customers restored [place]`
- `power restored in [area]`
- `live grid feed`
- `outage changes`
- `biggest power outages today`
- `power restoration progress`
- `power outage cycle` / historical cycle pages
- `live power grid status [state / region]`

### Strong long-tail examples that convert

- `[region] power outage right now`
- `power restored in [place] today`
- `new power outages [country] [date]`
- `customers restored [city] [date]`
- `[utility] outage updates`
- `why is the power out in [place]` (informational support)

**Google Trends context (2025–2026):**
- Ukraine: “power outage schedules” has ranked as the #1 yearly trending query for three consecutive years.
- Spain 2025: “apagón España” was the top growing search in the Year in Search report.
- Event-driven spikes (storms, large regional outages) dominate absolute search volume more than steady-state interest.

Place pages, country pages, and individual cycle pages are the primary ranking targets. The live GridFeed dashboard is primarily for engagement, return visits, and social sharing.

## Recommended Page Architecture

| Route / type          | Purpose                              | SEO role                          | Example title pattern                                      |
|-----------------------|--------------------------------------|-----------------------------------|------------------------------------------------------------|
| `/` or `/grid`        | GridFeed realtime dashboard          | Engagement + brand                | Live Power Outage Changes — GridFeed                   |
| `/locations`          | Location rollup / top movers         | Supporting                        | Top Power Outage Changes by Location                       |
| `/cycles`             | Cycle index                          | Supporting                        | 5-Minute Power Outage Cycles                               |
| `/cycles/[slug]`      | Individual 5-min cycle               | Crawlable event pages             | Power outage changes – 2026-12-14 21:13 UTC            |
| `/outages/[country]`  | Country summary                      | High-volume + local               | [Country] Power Outage Updates & Changes                   |
| `/outages/[place]`    | Place / region / county page         | Long-tail volume                  | [Place] Power Outages Right Now — Live Changes         |
| `/feed.xml`           | RSS of latest deltas                 | Syndication + crawl               | —                                                          |

Internal linking rules:
- Dashboard → top places and current cycle
- Place pages → recent cycles that affected them + live dashboard
- Cycle pages → every place that moved in that window
- Country pages → top places + recent cycles

Use hreflang `en` / `x-default` on all English pages. Keep 14-day (or longer) cycle retention so URLs stay stable and can accumulate links.

## GridFeed Realtime Dashboard (Flagship)

**Yes — make this the strategic flagship page.**

Recommended contents:
- Live event stream (filterable by type: new / restored, country, level)
- Location rollup / top movers cards
- Recent 5-minute cycles with net delta
- Biggest absolute moves in the current window
- Clear deep links to place, country, and cycle pages
- Optional: simple sparkline or net change indicator for the last N cycles

Why it wins:
- High engagement and return visits during events
- Natural destination for the social bot and shares
- Supports the static SEO pages via internal links
- Differentiates the product: not just “who is out” but “what just changed”

After launch: submit to IndexNow + Google Search Console, ensure sitemap includes cycles / places / countries.

## Social Media Bot (High Leverage)

Automated posting of major deltas is one of the fastest ways to drive both traffic and authority signals.

### Suggested logic
- **Major individual posts:** `|delta| ≥ 8,000–10,000` customers **or** top 2–3 movers in a cycle.
- **Regional / time digests:** Morning and evening peaks, or every 2–3 cycles. Summarize net by country + top 5 places.

Example post formats:
```
⚡ +12.4k new out in Paraná, Brazil · −45k restored elsewhere
Net −4.6k this 5-min window
Live GridFeed → https://…/cycles/2026-12-14-2113
```

```
🌍 Top movers last hour
1. BR-PR +125k
2. US-NJ +1.5k
3. …
Full cycle → [link]
```

Every post should link to the relevant cycle page, place page, or the dashboard. This drives crawls, social proof, and potential backlinks.

Later expansions:
- Portuguese for Brazil (high data volume observed: “falta de energia”, “apagão”)
- Spanish for high-interest markets

Utilities such as Toronto Hydro already post automated large-outage alerts on X; we can do the same for any region present in the feed.

## Priority Order

1. **English GridFeed dashboard** + strengthen place / country / cycle pages (captures event-driven spikes)
2. **Social bot** (major deltas + timed digests)
3. **Language versions** (PT then ES) once English volume is proven

## Data Notes

The source feed is an array of change objects:
```json
{
  "ts": "2026-12-14T21:18:55.047Z",
  "type": "restored",
  "level": "region",
  "id": "BR-PR",
  "name": "BR-PR",
  "country": "BR",
  "delta": -111633,
  "message": "111,633 customers restored in BR-PR, BR"
}
```

Persistent storage (DB) of cycles for ~14 days enables stable, crawlable URLs and historical aggregates.

## Next Steps

- [ ] Finalize dashboard UI (event stream + rollup + cycles)
- [ ] Ensure sitemap + RSS cover all generated pages
- [ ] Implement bot with configurable thresholds and rate limits
- [ ] Monitor Search Console for indexing of cycle and place pages
- [ ] Expand keyword list with actual Search Console query data after launch

---

*This document is the living SEO and product strategy for the GridFeed delta experience. Contributions welcome.*
