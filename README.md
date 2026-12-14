# poweroutagemap_gridfeed

SEO strategy, keyword research, and GridFeed realtime dashboard plan for the PowerOutageMap.live **delta event feed** (`outages-changes.json`).

**Goal:** Turn the unique 5-minute change/delta feed into organic traffic and engagement. English first, with clear paths to PT/ES later. Avoid thin duplicate pages.

## Unique Differentiator

Competitors (PowerOutage.us, MassOutage, PowerOutageTracker, PowerOutageMap.live map, etc.) primarily show **current** customer counts and static maps.

Our feed is different:
- Discrete **new** vs **restored** events
- Net deltas per 5-minute cycle
- Place / country / region rollups
- Cycle history (retained ~14 days for stable URLs)

This lets us own language around *changes*, *updates*, *restorations*, *what just happened*, and *progress* rather than competing head-on only for pure map queries.

PowerOutage.us still dominates high-volume terms, but event-driven and long-tail traffic is wide open, especially during storms and large regional events (e.g. Brazil Paraná spikes visible in the feed).

## Keyword Strategy (English First)

### High-Volume Core Terms (ride these with place/country pages + dashboard)
Approximate monthly volumes from SEMrush competitor data (PowerOutage.us):

| Keyword                  | Approx. Volume | Notes                          |
|--------------------------|----------------|--------------------------------|
| power outage             | 90,500        | Broad, high intent             |
| power outage map         | 60,500        | Map-focused                    |
| power outages            | 33,100        | Plural variant                 |
| map outages              | 27,100        |                                |
| poweroutage              | 12,100        | Brand-adjacent                 |
| power outages near me    | High (local)  | Very high conversion intent    |
| live power outages       | High          |                                |
| current power outages    | High          |                                |
| [state/city] power outage| High          | Place pages capture these      |
| is the power out in [place] | High       |                                |

Also strong: utility-specific (`[utility] outage`, `[utility] outage map`).

### Delta / Update / Restoration Terms (our edge)
These have lower absolute volume but far less competition and match the feed perfectly:

- power outage updates [region]
- new power outages today
- customers restored [place]
- power restored in [area]
- live grid feed
- outage changes
- biggest power outages today
- power restoration progress
- how many customers without power in [place]
- live power grid status [state/region]
- power outage cycle / history

### Strong Long-Tail Examples
- [region] power outage right now
- power restored in [place] today
- new power outages [country]
- [utility] outage updates
- is there a power outage near me
- power outage [city] [date]

### International Notes (for later language pages)
- **Brazil (PT):** falta de energia, apagão, falta de luz, apagão energia elétrica (spikes to 10k+ searches during events). High data volume in the feed (e.g. BR-PR).
- **Spain / Latin America (ES):** apagón, corte de luz, fallo de luz.
- **Ukraine / Europe:** power outage schedules, apagon, blackout (top yearly Trends in some markets).

### Page Targeting
- **Place / country / region pages**: Capture high-volume local + delta long-tails. Include recent delta history, current status summary, and links to live dashboard.
- **Cycle pages**: Titles like “Power outage changes – 2026-12-14 21:13 UTC”. Crawlable historical snapshots.
- **GridFeed dashboard**: Engagement, return visits, social shares, and support for the static pages. Less pure ranking target, more conversion and authority.
- **RSS + sitemap**: Already planned; keep updated.

Internal linking: dashboard → top places; place pages → current cycle; cycles → affected places.

## Social Media Bot (High Leverage)

Automated posting of major deltas drives traffic, crawl, and social proof quickly.

**Logic suggestions:**
- **Major individual posts**: `|delta| ≥ 8,000–10,000` customers **or** top 2–3 movers in a cycle.
  Example:  
  “⚡ +12.4k new out in [Place], [Country] · -45k restored elsewhere. Net -4.6k this 5-min window. Live GridFeed → [cycle or place link]”
- **Regional / time digests**: Morning/evening peaks or every 2–3 cycles. Summarize net by country + top 5 places, with UTC timestamp and direct links.
- Always link to the relevant cycle page, place page, or dashboard.
- Later expand to Portuguese for Brazil volume and Spanish.

Utilities like Toronto Hydro already do automated X alerts for large events; we can do it for any region in the feed.

## GridFeed Realtime Dashboard — Strategic Flagship

Yes — make this the main engagement surface (e.g. `/` or `/grid` or `/live`).

**Recommended contents:**
- Live event stream (filterable by type: new/restored, country, level)
- Location rollup / top movers cards
- Recent 5-min cycles with net delta
- Biggest absolute moves in the current window
- Clear links out to place, country, and cycle pages
- Live poll of the JSON feed

**Why it wins:**
- Engagement and return visits (people refresh during events)
- Natural destination for social posts and the bot
- Supports SEO pages via internal linking
- Differentiates: not just “who is out” but “what just changed”

Existing English foundation (event stream, locations, cycles, RSS, sitemap, hreflang) already supports this. The dashboard is the missing engagement layer.

## Priority Order
1. English GridFeed dashboard + strengthen place/country/cycle pages
2. Social bot (major deltas + digests)
3. Language versions (PT then ES) once volume is proven

## Data Source
Primary feed: `https://geocolour.b-cdn.net/poweroutage/outages-changes.json`  
(array of delta objects: `ts`, `type` (new/restored), `level` (region/county), `id`, `name`, `country`, `region`, `delta`, `message`)

## Next Steps
- Implement / expand GridFeed dashboard page
- Generate or refine static place/country/cycle pages with proper titles, meta, and internal links
- Build and schedule the social bot
- Monitor Search Console + Trends for emerging queries during events
- IndexNow / sitemap submission after publish

---

*Compiled from team research (SEMrush competitor volumes, Google Trends patterns in Ukraine/Spain/Brazil, feed structure analysis, and competitor landscape).*