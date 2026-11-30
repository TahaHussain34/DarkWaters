# Baltic Dark Vessel Watch

An interactive, fully synthetic simulation of dark-vessel detection in the Baltic Sea:
globe fly-in, Sentinel-1 style SAR scan, CFAR ship detection, AIS fusion and triage.

All ships, MMSIs and incidents are invented. Cable routes and wind farms are approximate.

## Run

The page loads its coastline data with `fetch`, so serve it over HTTP instead of opening the file directly:

    python3 -m http.server 8000

Then open http://localhost:8000. It needs internet access for D3 and the Google Fonts (loaded from CDNs).

## Files

- `index.html`: the whole app (scenario generator, matching logic, rendering, UI)
- `land110.json`: coarse world land outline for the globe (from Natural Earth via `world-atlas`)
- `land50.json`: detailed European land outline used when zoomed in (Natural Earth via `world-atlas`)

## GitHub Pages

Push these files to a repository, then enable Pages (Settings, Pages, deploy from the main branch root).

## Real data sources

- Sentinel-1: Copernicus Data Space STAC, AWS Open Data
- AIS: Fintraffic Digitraffic, aisstream.io, Norwegian Coastal Administration open feed, HELCOM (history)

Natural Earth data is public domain.
