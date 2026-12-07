# Oleava OGEMR: GCC

**OGEMR** stands for *O&G Environmental Discharge Market Research*. This repository holds the GCC study. It maps the oil and gas sources that can reach the sea near desalination intakes in the six GCC states (Saudi Arabia, UAE, Qatar, Kuwait, Bahrain, Oman), then sizes the market for treating that oily water.

Internal Oleava research. All rights reserved.

## What the notebook does

`Oleava_OGEMR_GCC.ipynb` runs top to bottom in these sections:

| Section | What it gives |
|---|---|
| Map | Interactive map of GCC source points, shipping and tanker density, LNG routes, the Hormuz and Bab el-Mandeb chokepoints, and desalination intakes. The map is shown in the notebook and saved as a standalone page. |
| Market case A | Oil-separation pre-treatment at at-risk desalination intakes. |
| Market case B | Oily-water polishing at the source, across every GCC source (offshore produced water, ports, terminals, coastal outfalls). |
| Potential customers | One row per customer for Case B, with annual spend for the near term, SAM and TAM, and remarks that cite sources. |
| Global market | Offshore produced-water polishing by region: US Gulf of Mexico, Mexico, North Sea, Brazil, Africa, China, Australia, GCC and the rest of the world. |
| Sources | Numbered references for every figure used. |

Every assumption (price per barrel, water cut, discharge shares, customer counts) is a named setting at the top of its section's code cell.

## Folder layout

```
Oleava_OGEMR_GCC/
├── Oleava_OGEMR_GCC.ipynb                          the analysis, saved without outputs
├── data/                                           inputs (MENA-wide; the notebook keeps the GCC records)
│   ├── mena_coastal_source_points.xlsx             source points, historical events, coverage
│   ├── mena_shipping_tanker_activity.xlsx          traffic and tanker density grids, LNG voyages, chokepoints
│   └── mena_coastal_contamination_risk_screen.xlsx desalination intake risk screen
├── assets/
│   └── oleava_gradient_submark.png                 logo in the map panel
├── outputs/                                        written by the notebook
│   ├── Oleava_OGEMR_GCC_Map.html                   standalone map page (open in any browser)
│   └── Oleava_OGEMR_GCC_Market_Tables.xlsx         Customers, Segments, Sites, Assumptions, Sources, Global regions
├── requirements.txt
└── README.md
```

## How to run

1. Create an environment and install the packages:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # Windows
   source .venv/bin/activate       # macOS / Linux
   pip install -r requirements.txt
   ```

2. Start Jupyter **in this folder**. The notebook finds `data/`, `assets/` and `outputs/` relative to where Jupyter starts.

   ```bash
   jupyter lab
   ```

3. Open `Oleava_OGEMR_GCC.ipynb` and run all cells. This rewrites the two files in `outputs/`.

To run it from the command line without changing the notebook file:

```bash
python -m nbconvert --to notebook --execute Oleava_OGEMR_GCC.ipynb --output-dir build
```

The run updates `outputs/`, and the executed copy goes to `build/`, which git ignores.

## Mapbox token (optional)

Without a token, the map uses MapLibre with the free CARTO basemap. For the Mapbox Standard (Faded) basemap, supply a public `pk.` token in one of these ways:

* set the environment variable `MAPBOX_ACCESS_TOKEN`;
* save it in `mapbox_token.txt` in this folder (the file is git-ignored);
* paste it into `MAPBOX_TOKEN` in the notebook's settings cell. Don't commit the notebook with the token in it.

The browser needs the token, so it is written into `outputs/Oleava_OGEMR_GCC_Map.html`. Before committing a map built with a token, restrict the token to your URLs in the Mapbox account. The committed map was built without a token.

## Before committing

* Clear the notebook's outputs (*Edit › Clear Outputs of All Cells*). The map embeds all its data, so a notebook with outputs is large and noisy in diffs.
* Close `outputs/Oleava_OGEMR_GCC_Market_Tables.xlsx` in Excel before re-running. Otherwise the export cell can't write it.

## Sources

Each figure has a numbered reference in the notebook's **Sources** section. References 1–9 (Cases A and B, customers) are repeated in the *Sources* sheet of the market tables workbook, and the *Global regions* sheet carries each region's strongest source and remarks. Row-level source links for every source point are in `data/mena_coastal_source_points.xlsx`.

## File names

The files were renamed from the working copies when this repository was set up:

| Working copy | In this repository |
|---|---|
| `GCC_Coastal_Source_Points_Map.ipynb` | `Oleava_OGEMR_GCC.ipynb` |
| `GCC_Coastal_Source_Points_Map.html` | `outputs/Oleava_OGEMR_GCC_Map.html` |
| `GCC_CaseB_Potential_Customers.xlsx` | `outputs/Oleava_OGEMR_GCC_Market_Tables.xlsx` |
| `MENA_Coastal_Source_Points.xlsx` | `data/mena_coastal_source_points.xlsx` |
| `MENA_Shipping_and_Tanker_Activity.xlsx` | `data/mena_shipping_tanker_activity.xlsx` |
| `MENA_Coastal_Contamination_Risk_Screen_Conflict_Update.xlsx` | `data/mena_coastal_contamination_risk_screen.xlsx` |
| `Gradient_Submark_PNG.png` | `assets/oleava_gradient_submark.png` |
