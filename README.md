# The Commercial Partition of the United States

*Wing III · The American Ground · The War Room Atlas · 1800–2020*

**[▶ Open the live visualization](https://ashbybrewer.github.io/commercial-partition/)**

A gravity model carves the republic into metro city-states — spheres, satellites, tribute.

## What you're looking at

What if you mapped America not by state lines but by economic gravity? A gravity model (population × proximity, consistently metro-defined across time) partitions the continent into commercial empires — New York's sphere, Chicago's, Atlanta's, Houston's — expanding, colliding, and annexing one another across two centuries.

## How to explore

Scrub the timeline to watch the spheres carve and re-carve the map. Toggle layers for spheres, satellites, and flows; click a metro for its dossier.

## Sourced vs. modeled

Every figure on the board is labeled for what it is. Archival and census-derived numbers carry **SOURCED**; constructed indices, interpolations, and forecasts carry **MODELED**. The line is never blurred.

## Build

The entire piece is one self-contained `index.html` — React 18 and all data inlined, only fonts load from a CDN. No servers, no API keys, no install. Open it anywhere, it runs forever.

The original JSX source lives in `src/`. To rebuild from source, use the esbuild pipeline in [war-room-atlas](https://github.com/ashbybrewer/war-room-atlas):

```
node build/build.mjs src/<file>.jsx
```

## Authorship

Designed and directed by **William Brewer** (Nashville, Tennessee). Built in collaboration with AI (Anthropic's Claude). The research direction, historical judgment, error-catching, and product decisions are the human contribution — the framing says so honestly, because that honesty is the point.

Part of [**The War Room Atlas**](https://github.com/ashbybrewer/war-room-atlas) — interactive instruments for reading power.

Licensed MIT — free to use, adapt, and teach with.
