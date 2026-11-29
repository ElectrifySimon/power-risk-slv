<p align="center">
  <img src="assets/logo.png" alt="" width="72" height="72">
</p>

<h1 align="center">Power under pressure</h1>

<p align="center">Climate risk to El Salvador power assets, mapped and scored.</p>

<p align="center">
  <a href="https://electrifysimon.github.io/power-risk-slv/"><img alt="live" src="https://img.shields.io/badge/live-open-FFB020?style=flat-square&labelColor=0E1116"></a>
  <img alt="licence" src="https://img.shields.io/badge/licence-MIT-9AA3AD?style=flat-square&labelColor=0E1116">
  <img alt="stack" src="https://img.shields.io/badge/single%20HTML%20file-9AA3AD?style=flat-square&labelColor=0E1116">
  <img alt="last commit" src="https://img.shields.io/github/last-commit/ElectrifySimon/power-risk-slv?style=flat-square&color=9AA3AD&labelColor=0E1116">
</p>
<p align="center">
  <img src="assets/screenshot.png" alt="Screenshot of Power under pressure" width="900">
</p>


## What it shows

- Generation, substation and transmission assets exposed to floods, droughts and heatwaves, near term (2015 to 2044) and mid-century (2041 to 2070).
- Risk by asset type, by number of assets and by installed capacity.
- Resilience measures by asset group and hazard.
- The scoring method, with a calculator you can move.
- A register of every asset group, hazard, period and risk class, downloadable as CSV.

## Data

Asset counts and capacities come from the IRENA power sector climate risk assessment for El Salvador, Annex 4 and Annex 5, annual aggregation. Department boundaries come from geoBoundaries gbOpen, El Salvador ADM1, simplified. Nothing is fetched at runtime.

## Build

```bash
python3 build.py     # data, geometry, icons and fonts into build/index.html
bash publish.sh      # build, then encrypt to gated/index.html and index.html
```

The page is one self-contained file: CSS, JS, fonts (Montserrat and Inter, SIL OFL) and geometry are inlined. No CDN, no API key, no server.

## Limits

- El Salvador only.
- Climate periods are projections with wide bands, not forecasts.
- The published site is passphrase gated.

## Licence

MIT. See `LICENSE`.


