# Australian driving graph for Valhalla

[Latest release](https://github.com/4wdsec/club-routing/releases/latest) ·
[Download the manifest](https://github.com/4wdsec/club-routing/releases/latest/download/routing.json) ·
[All releases](https://github.com/4wdsec/club-routing/releases)

Calculate driving routes between Australian locations using a prebuilt
[Valhalla](https://github.com/valhalla/valhalla) road network. The club uses
this graph for trip planning. You can also build your own browser planner,
compare driving distances between towns or calculate road-following legs
between GPX waypoints. No WordPress installation or club account is required.

**This is a data download.** You run the routing engine. The releases contain
a driving graph and metadata, with no hosted directions API, application or
live traffic feed. To draw the results, try the [Australian vector basemap](https://github.com/4wdsec/club-maps)
and [terrain overlays](https://github.com/4wdsec/club-terrain-australia).

## Is this graph suitable for my project?

- **Driving only.** Use Valhalla's `auto` costing. For walking, cycling or
  vehicle-specific routing, choose a graph built for that profile.
- **One network across state borders.** Coverage includes mainland Australia
  and Tasmania. Check `template.json` for the coverage bounds, supported
  costings and source details. A point inside the bounds can still be far
  from a routable road.
- **Version compatibility matters.** Check `sdk`, `valhallaVersion` and
  `valhallaRevision` in `routing.json`. The example below uses
  [valhalla-browser](https://github.com/tobilg/valhalla-wasm) 0.2.1 and
  Valhalla 3.8.3. Native server deployments need their own compatible
  configuration and testing.

## Download and assemble

Allow about **1.1 GB** for the graph. Use
[release assets](https://github.com/4wdsec/club-routing/releases/latest).
GitHub's source ZIP contains only repository files.

> **Using the Club Membership Management plugin?** As a site administrator, use **Activity Settings → Route planner · Australian routing data → Install routing data**. The plugin handles assembly and browser configuration. You can skip the manual steps below.

<details>
<summary><strong>Download, verify and assemble with Python 3</strong></summary>

Save the following as `download.py` in an empty folder. Run `python3 download.py`
on macOS or Linux, or `py -3 download.py` on Windows. It uses the standard library.
Run it again in the same folder to resume. The saved `routing.json` pins the
release. Use a new folder for a newer release.

```python
import hashlib, json, re
from pathlib import Path
from urllib.request import urlopen

base = "https://github.com/4wdsec/club-routing/releases"
manifest = Path("routing.json")
if not manifest.exists():
    with urlopen(f"{base}/latest/download/{manifest}", timeout=60) as response:
        manifest.write_bytes(response.read())

m = json.loads(manifest.read_bytes())
tag = m["release"]
if m["schema"] != 1 or not re.fullmatch(r"australia-routing-[0-9]{14}", tag):
    raise ValueError("Unexpected release or manifest schema")
folder = Path(tag)
folder.mkdir(exist_ok=True)

def fetch(name, size, digest):
    print("Downloading", name, flush=True)
    with urlopen(f"{base}/download/{tag}/{name}", timeout=120) as response:
        data = response.read(size + 1)
    if len(data) != size or hashlib.sha256(data).hexdigest() != digest:
        raise ValueError(f"Size or SHA-256 mismatch for {name}")
    return data

for key in ("config", "template"):
    name = key + ".json"
    data = fetch(name, m[key]["bytes"], m[key]["sha256"])
    (folder / name).write_bytes(data)

chunk = m["partBytes"]
files = [("graph.tar", m["bytes"])]
digests = m["parts"]
if sum((size + chunk - 1) // chunk for _, size in files) != len(digests):
    raise ValueError("Unexpected part count")

i = 0
for name, size in files:
    target = folder / name
    partial = folder / (name + ".partial")
    complete = target.exists()
    path = target if complete else partial
    whole = hashlib.sha256()
    with path.open("rb" if complete else "a+b") as out:
        for offset in range(0, size, chunk):
            n = min(chunk, size - offset)
            out.seek(offset)
            data = out.read(n)
            if len(data) != n or hashlib.sha256(data).hexdigest() != digests[i]:
                if complete:
                    raise ValueError(f"Existing file failed verification: {path}")
                data = fetch(f"routing-{i:04d}.part", n, digests[i])
                out.truncate(offset)
                out.seek(offset)
                out.write(data)
            whole.update(data)
            i += 1
    if path.stat().st_size != size or whole.hexdigest() != m["sha256"]:
        raise ValueError(f"Final verification failed for {path}")
    if not complete:
        partial.rename(target)
    print("Verified", target)
```

</details>

### Files and integrity checks

| File | Purpose |
| --- | --- |
| `routing.json` | Schema 1 download manifest. Its `release` identifies the tag for all subsequent downloads. |
| `routing-0000.part` onwards | Raw pieces of one indexed TAR. Join them in numeric order as `graph.tar`. |
| `config.json` | Matching engine settings. Preserve the original bytes. |
| `template.json` | Graph and tile index with relative URLs, source details and checksums. Use a copy to create your host-specific runtime manifest. |

When assembling manually, verify each part against the corresponding
zero-based SHA-256 entry in `parts`. Each is `partBytes` bytes except for a
possibly shorter final part. Check the complete TAR against `bytes` and
`sha256`. Check the two JSON assets against the `config` and `template`
size and hash entries. Keep **`graph.tar` intact**. Extracting or recompressing
it changes how the browser can access the indexed byte ranges.

## Use it in a browser

The browser runs Valhalla locally in a Web Worker and requests the graph
tiles needed for a route. The first trip through a new area can transfer a
substantial amount of data. Your server sees the requested file ranges.

1. Host `graph.tar`, `config.json` and `template.json` together over HTTPS
   in a directory named **exactly** like the `release` value. Keep each
   version at a separate URL. GitHub release links are for downloading the files.
2. Check your hosted `graph.tar` with the commands below. The first response
   should be HTTP 200 with the full `Content-Length`, a valid `Last-Modified`
   date and a **strong ETag**. The second should be HTTP 206 with the same
   ETag, `Content-Length: 512` and `Content-Range: bytes 0-511/TOTAL`.
   Avoid redirects and compression. A weak ETag starting with `W/` is unsuitable.
3. Copy `template.json` to **`manifest.json`** in that same directory.
   Set `archive.etag` in the copy to the exact strong ETag from your server,
   including the quotation marks. For example, the header `ETag: "abc123"`
   becomes the JSON property `"etag": "\"abc123\""` inside `archive`. Keep all
   other fields. Refresh this value if the server changes the file's ETag.
4. Point the browser SDK at **`manifest.json`**. For cross-origin hosting,
   allow your app's origin, GET, HEAD and Range. Expose ETag, Content-Range,
   Content-Length, Content-Encoding and Last-Modified to the browser.

```sh
# Substitute your host and the tag from routing.json.
GRAPH_URL="https://example.org/data/RELEASE/graph.tar"
curl -I "$GRAPH_URL"
curl -sS --max-filesize 512 -D - -o /dev/null -H "Range: bytes=0-511" "$GRAPH_URL"
```

### Try Albury to Wodonga

In a browser project with the matching SDK installed (for example,
`npm install valhalla-browser@0.2.1`), replace `RELEASE` with your directory
name. This example assumes the data and app share an origin.

```js
import { createRouter } from "valhalla-browser";

const router = await createRouter({
  manifestUrl: new URL("/data/RELEASE/manifest.json", location.href).href,
  memoryBudgetBytes: 128 * 1024 * 1024,
  timeoutMs: 60000
});

try {
  const result = await router.route({
    origin: { lat: -36.0805, lon: 146.9169 },
    destination: { lat: -36.1218, lon: 146.888 },
    costing: "auto"
  });
  const trip = result.native.trip;
  console.log(trip.summary.length, "km", trip.summary.time, "seconds");
  console.log(trip.legs[0].shape); // Encoded polyline with six decimal places
} finally {
  await router.dispose();
}
```

For a multi-stop trip, keep the router open between legs and dispose of it
when the session ends. A 128 MiB tile cache is only part of the browser's
total memory use.

## Optional road and elevation data

Some releases include additional data inside the TAR. Check for
`advisories` and `terrain` in `template.json` before using them. A standard
route calculation does not automatically turn these into 4WD warnings.

<details>
<summary>Read the additional data directly (schema 1)</summary>

Both indexes store `[byte offset, compressed length, SHA-256]` for each
gzip stream. Offsets are absolute within `graph.tar`. Check the compressed
bytes against the digest before decompressing.

- **`advisories.cells["lon,lat"]`** uses the southwest corner of a one-degree
  cell containing the segment midpoint. Each 17-byte record is little-endian
  `<iiiiB` in Python. The four signed integers are start longitude, start
  latitude, end longitude and end latitude in millionths of a degree.
  Point features repeat their coordinates. The last byte combines the flags below.
- **`terrain.tiles["x,y"]`** indexes XYZ tiles at `terrain.zoom`. Each tile
  is a 256 × 256 grid of little-endian signed 16-bit heights in metres,
  with `-32768` for missing values. Use the separate
  [terrain archives](https://github.com/4wdsec/club-terrain-australia)
  for detailed hillshade and contours.

| Flag | Meaning | Flag | Meaning |
| --- | --- | --- | --- |
| 1 | Track | 16 | Access restriction or locked feature |
| 2 | 4WD only | 32 | Seasonal or conditional access |
| 4 | Unsealed | 64 | Gate or barrier |
| 8 | Rough surface or poor track grade | 128 | Ford |

</details>

## Limits, updates and attribution

Use the results for planning. A suggested route does not establish permission
to enter, current road conditions or suitability for a particular vehicle.
Check local advice, gates, seasonal closures and conditions before departure.
We aim to refresh the graph monthly. Record the tag used for your calculations.

Road and boundary data come from [Geofabrik's Australia extract](https://download.geofabrik.de/australia-oceania/australia.html)
and [Timezone Boundary Builder](https://github.com/evansiroky/timezone-boundary-builder).

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
The derived database is distributed under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Personal, community and commercial projects can use the data under the licence.
Show **© OpenStreetMap contributors** on public maps with a link to the
[copyright page](https://www.openstreetmap.org/copyright). Keep the source and
licence notices with redistributed data. If you publicly use a modified database,
check the ODbL share-alike and database access requirements.

**Elevation grid, when included.** We converted the heights to whole metres.
[Terrain Tiles by Mapzen](https://github.com/tilezen/joerd/blob/master/docs/attribution.md)
via [AWS Open Data](https://registry.opendata.aws/terrain-tiles/). SRTM and
GMTED2010 courtesy of the U.S. Geological Survey. ETOPO1 from NOAA.
Australian terrain © Commonwealth of Australia (Geoscience Australia) 2017,
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Retain the relevant [release credits](https://github.com/4wdsec/club-routing/releases)
when sharing the data. Valhalla and the browser SDK have their own software licences.
