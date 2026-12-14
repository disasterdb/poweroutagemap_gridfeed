# PowerOutageMap Grid Feed

**Repo:** [disasterdb/poweroutagemap_gridfeed](https://github.com/disasterdb/poweroutagemap_gridfeed)
**Product:** a section of [PowerOutageMap.live](https://poweroutagemap.live), not its own site.
**Source scan:** `https://geocolour.b-cdn.net/poweroutage/outages-changes.json`
**Status:** English edition built. Portuguese and Spanish later, after English volume is real.
**Last updated:** 2026-12-14

Grid Feed answers “what just changed, and is power coming back?”
The map answers “who is still out?” Those two intents do not share titles.

## Keyword split

| Intent | PowerOutageMap.live owns | Grid Feed owns |
| --- | --- | --- |
| Head question | Where is power out right now? | What just changed, and is it coming back? |
| Modifiers | map, near me, current outages, customers without power | updates, newly out, restored, last 24 hours, this week, RSS, alerts |
| Utility | `[utility] outage map`, `[utility] outage status` | region change log linked from the utility, not a fake utility delta |
| Cross-link | “See latest restorations on Grid Feed” | “View the live map” |

Do not rank Grid Feed pages for “power outage map.” PowerOutage.us already owns that cluster (~60.5k monthly for “power outage map,” ~90.5k for “power outage,” Nov 2026 SEMrush-style figures). Grid Feed takes the update and restoration queries those map pages do not answer.

### Queries this section is written for

- live power outage updates
- new power outages right now
- power restored today / power restored in [place]
- power outage updates in the last 24 hours
- power outage updates this week
- power outage updates by county and region
- power outage updates in [place]
- power outage RSS feed / live power outage alerts

“Restored” always means a drop in customers out. It is not a bill, and the feed has no estimated restoration time. Pair the word with outage, customers, or the place so it does not attract billing searches.

Planned outages and public-safety shutoffs are not in the delta file. Do not publish those pages until the feed has that field.

## What shipped

Menu on the PowerOutageMap wordmark:

| Group | Page | Title pattern |
| --- | --- | --- |
| Live | `/` | Live power outage updates |
| Real time | `/newly-out` | New power outages right now |
| Real time | `/restored` | Power restored today |
| Window | `/window/24h` | Power outage updates in the last 24 hours |
| Window | `/window/7d` | Power outage updates this week |
| Place | `/locations` | Power outage updates by county and region |
| Place | `/outages/[country]` | Power outage updates in [country] |
| Place | `/outages/[country]/[region]/[place]` | Power outage updates in [place] |
| Utility | `/utility` | Utility power outage updates |
| Alerts | `/rss` and `/feed.xml` | Power outage RSS feed |
| Archive | `/cycles`, `/cycles/[slug]` | 5-minute cycle pages |

Also live: `sitemap.xml`, `robots.txt`, hreflang `en` and `x-default`, 14-day retention of deltas, and a live summary sentence on country and place pages (newly out, restored, net, then a link to the live map).

The utility page does not invent a utility name on a delta. It pairs each directory page with that region’s change log:

| Utility map | Region updates |
| --- | --- |
| [Hydro One](https://poweroutagemap.live/utility/hydro-one) | Ontario |
| [Alectra](https://poweroutagemap.live/utility/alectra-utilities) | Ontario |
| [BC Hydro](https://poweroutagemap.live/utility/bc-hydro) | British Columbia |
| [Hydro-Québec](https://poweroutagemap.live/utility/hydro-quebec) | Quebec |
| [PG&E](https://poweroutagemap.live/utility/pge) | California |
| [Con Edison](https://poweroutagemap.live/utility/con-edison) | New York |
| [Oncor](https://poweroutagemap.live/utility/oncor) | Texas |
| [UK Power Networks](https://poweroutagemap.live/utility/uk-power-networks) | United Kingdom |
| [Energex](https://poweroutagemap.live/utility/energex) | Queensland |
| [Ausgrid](https://poweroutagemap.live/utility/ausgrid) | New South Wales |
| [ESB Networks](https://poweroutagemap.live/utility/esb-networks) | Ireland |

The full directory stays at [poweroutagemap.live/utilities](https://poweroutagemap.live/utilities).

## Data

Each scan item is a place or region move. There is no utility, cause, planned flag, or restoration time.

```json
{
  "ts": "2026-12-14T22:03:54.354Z",
  "type": "new",
  "level": "county",
  "id": "BR:BR-PR:capitao leonidas marques",
  "name": "Capitao Leonidas Marques",
  "region": "BR-PR",
  "country": "BR",
  "delta": 1265,
  "message": "1,265 new customers out in Capitao Leonidas Marques, BR-PR"
}
```

`type` is `new` or `restored`. `level` is `county` or `region`. `delta` is signed. Stored cycles keep stable URLs for 14 days.

## Not built yet

- Social posts for large moves (about 8–10k customers, or the top few in a cycle) and morning/evening digests. Every post links to the cycle or place page.
- A utility field on the delta, which is what would allow real “[utility] power outage updates” pages.
- Planned work and PSPS.
- Portuguese, then Spanish, as separate pages with their own URLs. No thin translated copies of the English pages.
- IndexNow and Search Console once this section is on the PowerOutageMap domain.
