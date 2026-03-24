# Maine River Conditions

Live dashboard showing real-time flow data for Maine rivers, sorted by fishability. Built for anglers who want to know at a glance which rivers are in ideal wading/float range.

## Data Sources

- **USGS Water Services** — Real-time discharge (parameter 00060) from 14 active gauges across Maine
- **SafeWaters (Brookfield Renewable)** — Dam release flows for rivers without USGS gauges: West Branch Penobscot (North Twin Dam), East Outlet (Moosehead Lake), and Rangeley Lake outflow (Kennebago watershed proxy)

## Rivers Tracked

| River | Gauge Location | Source |
|-------|---------------|--------|
| W. Branch Penobscot | North Twin Dam | SafeWaters |
| Penobscot River | West Enfield | USGS |
| East Outlet | Moosehead Lake | SafeWaters |
| Upper Kennebec | The Forks | USGS |
| Kennebec River | Bingham | USGS |
| Dead River | Dead River | USGS |
| Magalloway River | Aziscohos Dam | USGS |
| Rapid River | Middle Dam | USGS |
| Androscoggin River | Rumford | USGS |
| Grand Lake Stream | Dam Release | USGS |
| St. Croix River | Vanceboro | USGS |
| Machias River | Whitneyville | USGS |
| Narraguagus River | Cherryfield | USGS |
| Pleasant River | Epping | USGS |
| Crooked River | Naples | USGS |
| Saco River | Cornish | USGS |
| Kennebago (proxy) | Rangeley Lake outflow | SafeWaters |

## How It Works

Single HTML file with no build step. Fetches live data from USGS and SafeWaters APIs on page load. Rivers are classified as **Fishable**, **Low**, or **High** based on configurable CFS thresholds.

## Development

Serve locally (required for API calls — `file://` blocks CORS):

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/maine-fly-tracker.html`.

## Flow Thresholds

Edit `river-thresholds.csv` to configure min/max CFS values per river. Anything below min = Low, above max = High, between = Fishable.
