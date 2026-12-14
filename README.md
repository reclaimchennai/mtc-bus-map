# Chennai MTC bus map — live buses, observed traffic, open timetables

The code and data behind **[mtc.reclaimchennai.city](https://mtc.reclaimchennai.city)**: every MTC
bus route on one map, every live bus moving on it, how fast buses are actually moving road by
road, and the next bus at every stop. The GTFS feeds built from the same source are published in
[reclaimchennai/ChennaiGTFS](https://github.com/reclaimchennai/ChennaiGTFS/tree/chennai-one-feeds/data/chennai-one)
(MTC buses, CMRL Metro, Southern Railway suburban + MRTS).

Routes, stops and timetables come from **Chennai One**, the CUMTA multimodal app, rebuilt on
MTC's own stop patterns where they differ. Live buses come from two public sources read by our
server at a polite rate: **MTC's commuter site** (mtcbusits.in: which trip each bus is on, and its
stop-by-stop times) and **Chalo** (the MTC app's feed: fresher positions). The map and dashboard
read our copy, so visitors never call either service. Fares are MTC's own published stage table.

## What is on the map

| | |
|---|---|
| **Routes** | 970 MTC services over 3,713 scheduled workings, each road-matched (OSRM over OpenStreetMap). Tap a line for its workings, stops and timings. |
| **Departures by hour** | Two 12-hour dials per working: day (6 am–6 pm) and night (6 pm–6 am). |
| **Live buses** | Every bus the MTC app is tracking, as a 3D model in its real livery — Switch EiV12 electric AC (red) and non-AC (cyan/purple), standard-floor diesel (sky blue), diesel AC, premium — glowing while it moves, a snowflake over AC buses, passengers behind the glass at the estimated crowd level. Drawn on a WebGL layer, only for buses in view. Between GPS fixes each bus moves along its route on estimated stop times (its distance to each stop at city bus speed); it never leaves before it must and is never drawn going backwards. |
| **Live arrivals** | Every stop card lists the tracked buses due in the next 90 minutes; low-floor buses carry a wheelchair ramp pill. Tap a next stop on a bus card to fly there. |
| **Watching a route** | While a rider has a bus or a route open, the page tells the server once a minute (`POST /api/watch`, route number only) and polls every 10 s; the collector polls watched routes every 30 s instead of once a cycle, at most 16 route variants at once, so the extra load on the source is capped however many riders watch. |
| **Rider reports** | A Report button on bus and stop cards: how full, on time or not, did the ramp work — a few taps, no typing. Served by `server/report_api.py` (`server/mtc-reports.sh`); fixed answers only, no free text, IP addresses never stored. |
| **Crowding (estimated)** | MTC publishes no hourly ticket counts; crowding is CMRL's hourly ticket profile (when Chennai travels) against how many buses each working runs that hour. Labelled as an estimate everywhere. |
| **Dashboard** | [`/db`](https://mtc.reclaimchennai.city/db/): buses on the road by hour, observed speeds, slowest corridors, bus bunching by hour / route / place, crowding, the day's roster, fares. Rebuilt hourly from the archive (`server/db_build.py`). |
| **Traffic (observed)** | Bus speed per stop-to-stop road segment from the live fleet's GPS — last hour, or typical by hour over the past week. Not a timetable estimate. |

## Layout

```
web/       the app as served (MapLibre GL, no build step); it loads ../assets/busmap/
  index.html app.js        route explorer
  live.js                  live buses + live arrivals
  traffic.js               observed-speed layer
  buses.js iso.js          livery artwork and the 3D bus models (canvas, no image files)
  db/index.html            the dashboard (data.json is generated on the server)
  data/                    routes, stops, timings, fares, segment geometry (see below)
  bus3d/                   the 3D bus models' sprite atlas (models, atlas.json, atlas@1x/@2x)
  pwa/                     home-screen icons (apple-touch-icon, 192, 512, maskable, icon.svg)
  sw.js manifest.webmanifest   installable app (service worker, manifest)
  delta.js                 an unused copy of assets/busmap/delta.js; the page loads that one
assets/busmap/  shared by the city bus maps: card styles, cables, the feed's delta decoding,
                the picked-bus effect
  busmap.css busmap.js     card styles, and the shared chrome (search, layers, locate, hour dials)
  cables.js selfx.js       card cables, the picked-bus effect
  delta.js                 the live feed: the whole file once, then only what changed
server/    runs on the web host
  mtcits_collector.py      live buses from MTC's commuter site, direction by direction (trip,
                           stop times, GPS), merged with Chalo's fresher positions; writes
                           live/vehicles.json, archives every fix (mtc-its.service)
  chalo_poller.py          Chalo's positions in a process of its own, over kept-alive connections,
                           buses MTC has no fresh fix for first (mtc-chalo-poller.service)
  chalo_collector.py       the earlier Chalo-only collector; its matching code is shared
  mtcits_depots.py         where buses park at night (depots.json): a bus standing there is not
                           on its trip
  live_collector.py        the same from Chennai One (used until 20 Oct 2026; needs a session)
  travel_model.py          learned time per metre per stop pair and hour -> live/model.json,
                           live/dwell.json (every 3 h); the collector's ETAs (--model)
  nowcast.py               ETAs from that model plus live probes from the rest of the fleet
  backtest.py              train on one day, predict positions 30 s-20 min ahead on the next
  live_speeds.py           per-segment speed medians -> live/speeds.json (every 10 min)
  daily_harvest.py         new network snapshots + the day's bus roster (05:30 IST)
  db_build.py              dashboard data: fleet, speeds, bunching, crowding, roster
  report_api.py            rider reports (POST /api/report, GET /api/recent)
  mtc-reports.sh           runs report_api.py in a container
  share_api.py             short links (/r /s /b) and social cards (/og), drawn with Pillow
  mtc-share.sh             runs share_api.py in a container
  share.Dockerfile         python + Pillow + libraqm, so Tamil renders on the cards
  bus_build.py             one bus over time for the dashboard's "Single bus" view
  bus_types.py             MTC's service types and buses with no trip, for the dashboard
  session.env.example      Chennai One session for the older collector
  chalo_routes.json        the route variants the Chalo collector polls
  fare_harvest.py          every class's fare per stop pair (/frfs/search quotes all classes at once)
  harvest_fast.py api.py   timetable harvest for a new snapshot
  live_sweep.py            one raw fleet-wide capture
  systemd/                 the units as deployed (user services; %h = home)
pipeline/  snapshot -> GTFS + map layers
  refresh.sh               the whole chain for one snapshot date
  build_gtfs_clean.py      GTFS for MTC / CMRL / suburban
  snap_routes.py snap_rail.py   road and track matching
  snap_guided.py           re-snap a route on the operator's own path, leg by leg
  fix_legs.py              replace a leg that loops round a divided road with that path
  build_map_layers.py      the map's route, stop and rail layers
  build_timings.py         first/last/frequency/hourly departures per working
  build_live_assets.py     stop_dist.json and seg_geo.json for observed speeds
  build_share_index.py     compact routes, stops and water for the share cards
  build_pr_bundle.py       stage our feeds in a ChennaiGTFS checkout
  enrich_from_cumta.py     station codes, entrances, CMRL fares, suburban service days
  fit_rail_shapes.py       cut each rail trip's shape to run first stop to last
  build_fare_tables.py     fare tables published in ChennaiGTFS data/chennai-one/fares
  build_official_fares.py  MTC's published stage fares (mtcbus.tn.gov.in/Home/fares) and the
                           official fare stage of every stop
```

## Running it

The live collector needs no login. Keep the rate low: one process per deployment, serving
everyone from its output.

```bash
cd server
python3 chalo_poller.py --routes chalo_routes.json --out chalo_raw.json --rate 6 --workers 6 \
  --feed ../web/live/vehicles.json &
python3 mtcits_collector.py --stops ../web/data/route_stops.json --timings ../web/data/timings.json \
  --stop-dist ../web/data/stop_dist.json --archive archive --out ../web/live/vehicles.json \
  --rate 8 --workers 8 --chalo-routes chalo_routes.json --chalo-raw chalo_raw.json \
  --model ../web/live/model.json
# the earlier Chalo-only collector:
python3 chalo_collector.py --stops ../web/data/route_stops.json --timings ../web/data/timings.json \
  --stop-dist ../web/data/stop_dist.json --routes chalo_routes.json --archive archive \
  --out ../web/live/vehicles.json --rate 2 --model ../web/live/model.json
python3 travel_model.py --stops ../web/data/route_stops.json --stop-dist ../web/data/stop_dist.json \
  --archive archive --out ../web/live/model.json --days 7 --max-gap 1800 --max-span 40
python3 live_speeds.py --stops ../web/data/route_stops.json --archive archive --out ../web/live/speeds.json
```

Serve `web/` with any static server. To rebuild for a new network snapshot: harvest it with
`server/harvest_fast.py`, then `pipeline/refresh.sh <YYYYMMDD>` (needs `shapely`, `pyproj`).
Install every third-party package with `pip install -r requirements.txt`.

Where the operator's own path should guide the snapping, run `pipeline/snap_guided.py`, then
`pipeline/fix_legs.py` (each takes `--from` and `--to` cache dirs), and copy the result into
`pipeline/snap_cache_<YYYYMMDD>`: that is the cache `refresh.sh` hands to `snap_routes.py` and
`build_gtfs_clean.py`.

## Method notes

The notes below the first two describe the Chalo-only collector (Oct-Nov 2026).

- **Two sources, each for what it does best** (since 17 Nov 2026). MTC's commuter site answers one
  route direction at a time with every bus on it, its trip and MTC's time for each stop; Chalo
  answers one route variant at a time with fresher GPS (median ~90 s old against 2-3 min). A bus
  takes MTC's trip and times and whichever position is newer. Against MTC's own live GPS for 134
  sampled buses, the drawn position was a median 263 m off (p90 776 m) while the raw fixes were
  604 m (p90 1.6 km) off.
- **Keeping a bus where it is.** No stop time earlier than the bus could reach that stop at
  43 km/h; a bus that left before its timetabled start is shown running, not waiting; a waiting
  bus starts from its direction's first station (MTC does not list it there); a bus driving
  forward along its working with no usable MTC times gets our travel model's; a bus standing in a
  depot gets none. Each MTC direction is matched to the working whose stops pair with most of
  its stations over the longest span, searched under every route number its name may stand for
  ("55K CT4" is our 55KCT).

- **One route variant per call, politely.** The MTC app's feed answers live buses per route
  variant (2,817 of them). The collector polls the variants of routes inside their service
  window at 2 requests/s, looks at variants that came back empty three times only every third
  cycle, sleeps 00:30–04:30, and pauses 10 minutes on any 429 or server error. A full pass takes
  about 24 minutes, so a bus's GPS fix can be several minutes old.
- **Matching and ETAs are ours.** The feed's route ids are its own, so each bus is matched to one
  of our workings by route number, position along the working's stops and heading. The feed has
  no stop-by-stop predictions, so arrival times are our nowcast: each stop-to-stop segment
  runs at its learned time per metre for the hour (all seconds buses spent on it over all
  metres covered, standing included, from the last 7 days of the archive), or at what other
  buses were just seen doing on it (live probes, last 15 min). Averaging time per metre, not
  speeds, matters: a median running speed plus a separate dwell overshoots, because most dwells
  are shorter than the gap between fixes and never seen. Fleet suffixes carry the bus type: `E` electric, then `LF`
  low floor (`K5008ELF` is bus K5008).
- **Nowcast backtest** (`server/backtest.py`; model from 21–23 Oct, tested on 24 Oct 2026, 30 %
  of buses, median / p80 metres along the route between predicted and next observed fix):

  | ahead | raw GPS | 4.4 m/s + 12 s | nowcast |
  |---|---|---|---|
  | 30 s | 138 / 278 | 86 / 154 | 74 / 149 |
  | 1 min | 297 / 500 | 147 / 265 | 119 / 233 |
  | 2 min | 629 / 959 | 257 / 490 | 164 / 360 |
  | 5 min | 1503 / 2236 | 518 / 1026 | 304 / 687 |
  | 10 min | 3160 / 4529 | 923 / 2077 | 425 / 994 |
  | 20 min | 6081 / 8703 | 1583 / 3644 | 663 / 1474 |

  A bus is seen only every ~13 minutes (median), so probes come from fix pairs up to 30 min
  apart. The per-bus pace correction used for Delhi (seen every ~20 s) made no difference here
  and is left out.
- **Observed speed** is distance along the bus's own route between two consecutive GPS fixes,
  divided by the time between them — stops, signals and congestion included, i.e. the speed a
  rider gets. Each sample is credited to every stop-to-stop segment it spans and pooled across all
  routes using that road; medians, so one bus held at a depot gate does not paint a road red.
- **Bus timetables** need only each route's first stop: every stop's time is the first-stop time
  plus the route's cumulative stop-to-stop run times, 15 s dwell — identical to the per-stop
  timetables on all 6,351 trip-stops sampled.
- **Liveries** come from the fleet suffixes, the route's features (AC, Express) and the flags archived per bus from Chennai One. Premium buses are booked
  separately in the app and have not appeared in the live feed yet.
- **What is not here:** buses that do not report GPS are not on the live layer, and the stop list
  shows only tracked buses. State (TNSTC/SETC) and private buses are not in either feed.

## Data in `web/data`

`mtc_routes.geojson` (route lines), `route_stops.json` (stops per working, keyed by route code),
`timings.json` (first/last/frequency/hourly departures per working), `bus_stops.geojson`,
`bus_termini.geojson`, `metro_lines.geojson`, `metro_stations.geojson`, `stop_dist.json`
(each stop's distance along its route), `seg_geo.json` (stop-to-stop road segments),
`bus_stop_sides.geojson` (a pin for each side of the road at street zoom),
`mtc_fares_official.json` (MTC's published stage fares, stage of every stop),
`share_index.json` (compact routes, stops and water for the share cards).
Built from the Chennai One network snapshot of 17 October 2026.
Not in the repo: the spoken stop announcements (`web/audio/`, 178 MB of generated clips), the bus
gallery (`web/buses/`) and everything the server generates (`web/live/`, `routes_lite.geojson`).

## Licence and attribution

Code: MIT (see `LICENSE`). Data: timetables, stops and routes originate from CUMTA / MTC / CMRL /
Southern Railway via Chennai One; live positions from MTC via its app (Chalo); fares from MTC; route and track geometry is derived from © OpenStreetMap
contributors (ODbL), so the derived data is published under ODbL. Basemap © OpenFreeMap /
OpenMapTiles / OpenStreetMap. Attribute the source agencies if you use it.

Made by [Reclaim Chennai](https://reclaimchennai.city).
