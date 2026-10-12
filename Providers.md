# Providers

All data sources are **read-only** — the integration only fetches prices,
never submits anything back.

| Provider | What it gives you | Coverage |
|---|---|---|
| **Gas Wizard** (Affordable Energy) | Daily forecast: today's price + tomorrow's predicted price | 49 cities -- every gaswizard.ca forecast page with data (verified Oct 2026) |
| **CityNews** | Daily price-change forecast from CityNews articles; Calgary and Halifax report the current average price (Calgary via a GasBuddy widget, Halifax via static regular+diesel tables) | `toronto`, `ottawa`, `kitchener`, `calgary`, `halifax` |

> The CityNews city list is verified at install/upgrade time: cities whose
> site has no gas-prices page (e.g. Edmonton, Vancouver, Montreal, Winnipeg
> as of Oct 2026) are automatically excluded from the dropdown. Halifax's
> page uses a non-standard slug (`halifax-nova-scotia-gas-diesel-prices/`)
> and reports current prices plus diesel -- no forecast.
>
> The Gas Wizard city list is built the same way, live from gaswizard.ca's
> sitemap (alphabetical, 49 cities as of Oct 2026). **Burnaby** is the only
> sitemap page without forecast data, so it is excluded automatically -- if
> its page ever gains data, or gaswizard.ca adds new cities, they appear on
> their own after a reinstall or upgrade. No need to file an issue asking
> for a city to be added.
>
> **Request politeness:** the integration only ever *reads* from sources.
> The city list is cached for a week, so sitemap + verification requests run
> rarely; only not-yet-verified cities are probed (usually just Burnaby --
> a single request), sharing one connection with a 1-second gap between
> probes. Price fetches are cached (15 minutes by default, adjustable per
> entry), a manual refresh fetches once per provider, and a failed fetch is
> not retried for 60 seconds.
| **GasBuddy** | Live per-station prices, per fuel grade | Any station ID GasBuddy knows |

## Units

Everything is in **cents per litre (¢/L)** — the number on Canadian pumps.
GasBuddy's API already reports ¢/L, so the value is passed through raw;
the `¢/L` unit label carries the meaning.

## Finding a GasBuddy station ID

1. Open https://www.gasbuddy.com/gaspricemap
2. Click a station's price bubble, then through to its page
3. The ID is the number at the end of the URL
   (`.../station/205748` → `205748`)

Enter one or more IDs comma-separated, pick fuel grades (Regular, Midgrade,
Premium, Diesel) — one sensor per (station, grade).

## Refresh behaviour

- Forecast providers poll every 4 h (cache threshold 240 min default);
  GasBuddy every 30 min.
- Failed fetch + cached data → GasBuddy keeps showing the last known value
  with `stale: True`; forecast providers show `unknown` (never stale forecasts).
- Rate limiting (HTTP 429 / 403) is tracked separately from generic failures;
  the Update status sensor suggests raising the cache threshold when
  automatic polls get throttled.
