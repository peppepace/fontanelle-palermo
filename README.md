# fontanelle-palermo

The public drinking fountains of Palermo, as a GeoJSON map.

The City of Palermo publishes the list of its drinking fountains as open data, with an address and coordinates for each one. This repository turns that list into a GeoJSON file you can drop on a map.

## What's inside

| File | What it is |
|---|---|
| `fontanelle.json` | A GeoJSON `FeatureCollection` with 150 fountains, one `Point` each. |
| `opendata-to-geojson.py` | The script that downloads the open data and writes `fontanelle.json`. |

The file is a snapshot taken on 1 October 2019. The source dataset was last updated on 29 August 2019.

## The data

Each fountain is a feature like this:

```json
{
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [13.34446, 38.112536]
    },
    "properties": {
        "name": "FONTANELLA",
        "address": "PIAZZA DANISINNI, 22",
        "marker-color": "#0080ff",
        "marker-size": "medium",
        "marker-symbol": "water"
    }
}
```

- `coordinates` are longitude, latitude (WGS 84), as GeoJSON requires.
- `name` and `address` come straight from the open data.
- The `marker-*` properties follow the [simplestyle](https://github.com/mapbox/simplestyle-spec) convention, so map tools that support it show each fountain as a blue water marker.

To take a quick look, open [`fontanelle.json`](fontanelle.json) here on GitHub: it is shown as an interactive map. You can also drop the file on [geojson.io](https://geojson.io).

## Regenerating the file

You need Python 3. The script uses only the standard library.

```sh
python3 opendata-to-geojson.py
```

It downloads the JSON version of the dataset and overwrites `fontanelle.json` in the current directory. If the download fails, the script stops with an error and leaves the existing file untouched.

## Source and attribution

The data comes from the [Comune di Palermo open data portal](https://opendata.comune.palermo.it/opendata-dataset.php?dataset=1249) (*Dataset della dislocazione delle fontanelle per acqua potabile*), supplied by AMAP S.p.A. and released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license. If you reuse `fontanelle.json`, credit the Comune di Palermo and AMAP.

## License

The script is released into the public domain under [The Unlicense](LICENSE). The data keeps its original CC BY 4.0 license.
