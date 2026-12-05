<div align="center">

<img src="assets/logo.png" alt="Globe Gen AI logo" width="120" />

# 🌎 Globe Gen AI

**Explore the institutions and researchers of a dataset on an interactive world map.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.65.0-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Pandas](https://img.shields.io/badge/Pandas-3.0.6-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Folium](https://img.shields.io/badge/Folium-0.20.0-77B829)](https://python-visualization.github.io/folium/)
[![Leaflet](https://img.shields.io/badge/Leaflet-via%20Folium-199900?logo=leaflet&logoColor=white)](https://leafletjs.com/)

</div>

---

## 🌎 About the Project

**Globe Gen AI** is a web application, built with Python and [Streamlit](https://streamlit.io/), that places the institutions registered in a dataset on an interactive world map. Each institution appears as a marker (its logo, when one is available) on top of stylized continent outlines, and can be explored together with the researchers linked to it.

**What it solves.** A flat spreadsheet of universities, countries, and researcher names is hard to read geographically. Globe Gen AI turns that table into a map, so you can see where participating institutions are, how they are distributed across continents and countries, and who works at each one.

**Typical use cases**

- Getting a quick geographic overview of the institutions and researchers in a collaboration or network.
- Finding all institutions in a given continent or country.
- Locating the institution(s) associated with a researcher by name.
- Checking the quality of the dataset: the app reports rows with missing or invalid coordinates and broken institution/researcher links.

---

## ✨ Features

Every feature below was verified in the current source code.

| Feature | Description | Where |
| --- | --- | --- |
| 🗺️ **Interactive world map** | Folium/Leaflet map with pan and zoom (minimum zoom 2, view limited to the world bounds). | `globe_genai/map_view.py` |
| 🌍 **Continent outlines, no country borders** | The map uses no basemap tiles. It draws only continent polygons from a GeoJSON file, each with a colored glow, translucent fill, hover highlight, and a continent-name tooltip. | `globe_genai/map_view.py`, `data/geo/continents.geojson`, `assets/styles/map.css` |
| 📍 **Institution markers** | One marker per institution with valid coordinates. Hovering shows the institution name and country. Markers show the institution logo in a circle ringed with the continent color, or a default school icon when there is no logo. | `globe_genai/map_view.py`, `globe_genai/institution_dialog.py` |
| 🪟 **Institution details dialog** | Clicking a marker opens a dialog with the logo, institution name, country, continent, and the alphabetically sorted list of linked researchers (with the researcher count). | `globe_genai/institution_dialog.py` |
| 🔎 **Filters** | Continent selector, country selector (limited to the selected continent), and a free-text search. The result count is displayed, and the map updates accordingly. | `app.py`, `globe_genai/filters.py` |
| 🧑‍🔬 **Search by researcher, institution, or continent** | The text search is case-insensitive and matches institution names, continent names, and researcher names. | `globe_genai/filters.py` |
| 📊 **"More information" panel** | A popover (aligned to the right above the map) with the totals of researchers, institutions, and countries for the current filter. It also lists countries with their researcher counts. Selecting a country shows its institutions and their researchers. | `app.py` (`regions_menu`) |
| ⚠️ **Data validation warnings** | Warns about empty coordinates, out-of-range coordinates, researchers pointing to unknown institutions, researchers without an institution, and institutions without researchers. Each warning has a "View details" table and an "Ignore" button. Rows with empty or invalid coordinates are excluded from the map. | `globe_genai/data_validation.py`, `app.py` |
| 🌐 **Country → continent mapping** | Countries are mapped to continents with accent-insensitive name normalization and an alias table. | `globe_genai/countries_in_continents.py` |
| 🎨 **Custom UI styling** | Custom CSS for the page, filters, popover, dialog, and map, plus a Streamlit theme. | `assets/styles/`, `.streamlit/config.toml` |

> **Note:** features such as Google Maps routes and researcher contact details (e-mail, LinkedIn, Instagram, personal pages) were listed in the old documentation but **do not exist in the current code**. See [Features Not Implemented](#-features-not-implemented).

---

## 🛠️ Technologies

The full list of pinned dependencies is in [`requirements.txt`](requirements.txt). The main ones are:

| Technology | Version | Role in the project |
| --- | --- | --- |
| [Python](https://www.python.org/) | 3.11+ | Language. The dev container uses Python 3.11. |
| [Streamlit](https://docs.streamlit.io/) | 1.65.0 | Web app framework: layout, widgets (`selectbox`, `text_input`, `popover`), dialogs, caching, session state. |
| [Pandas](https://pandas.pydata.org/docs/) | 3.0.6 | Loading, validating, merging, and filtering the institution and researcher tables. |
| [Folium](https://python-visualization.github.io/folium/) | 0.20.0 | Builds the [Leaflet](https://leafletjs.com/) map: GeoJSON continent layers, markers, tooltips. |
| [streamlit-folium](https://folium.streamlit.app/) | 0.27.4 | Renders the Folium map in Streamlit and returns marker click events. |
| [Pillow](https://python-pillow.org/) | 12.3.0 | Reads and downsizes institution logos (max. 96 px) before embedding them in the map. |
| [openpyxl](https://openpyxl.readthedocs.io/) | 3.1.5 | Reads the raw `.xlsx` dataset. |
| [Jinja2](https://jinja.palletsprojects.com/) / [Branca](https://python-visualization.github.io/branca/) | 3.1.6 / 0.8.2 | Used to inject a small custom JavaScript element into the Folium map. |
| [Google Fonts](https://fonts.google.com/) | n/a | Poppins and Plus Jakarta Sans are loaded from the web by the CSS (internet access required for the fonts). |

---

## 📁 Project Structure

```text
.
├── app.py                         # Application entry point (Streamlit)
├── requirements.txt               # Pinned Python dependencies
├── README.md
├── .gitignore
├── .devcontainer/
│   └── devcontainer.json          # Dev container / Codespaces setup (Python 3.11, port 8501)
├── .streamlit/
│   └── config.toml                # Streamlit theme
├── .vscode/
│   └── settings.json              # VS Code workspace settings
├── assets/
│   ├── logo.png                   # Project logo (shown in this README and in the app header)
│   └── styles/
│       ├── styles.css             # Page, filter, popover, and dialog styles
│       └── map.css                # Map styles (ocean background, glow, hover, tooltips, markers)
├── data/
│   ├── raw/
│   │   └── institutions_and_researchers.xlsx   # Original spreadsheet (Research Name, University / Institute, Country)
│   ├── processed/
│   │   ├── institutions.csv       # Institutions table (with lat/lon)
│   │   └── researchers.csv        # Researchers table (linked by institution_id)
│   ├── geo/
│   │   └── continents.geojson     # Continent polygons
│   ├── icons/                     # Institution logos, named <institution_id>.<ext>
│   └── logos_report.csv           # Report on the logo lookup (status per institution)
├── globe_genai/                   # Application package
│   ├── config.py                  # Paths, continent colors, icon settings
│   ├── data_validation.py         # Data loading and validation warnings
│   ├── filters.py                 # Continent / country / text filtering logic
│   ├── countries_in_continents.py # Country → continent mapping and aliases
│   ├── map_view.py                # Folium map construction and click handling
│   ├── institution_dialog.py      # Marker icons and the institution details dialog
│   └── styles.py                  # Loads the CSS files into the page and the map
└── notebooks/
    └── data_cleaning.ipynb        # Notebook that produced the processed CSV tables
```

| Path | Purpose |
| --- | --- |
| `app.py` | Entry point. Loads the data, shows warnings, header, filters, the "More information" popover, the map, and the details dialog. |
| `globe_genai/config.py` | Single place for file paths, `CONTINENTS_COLORS`, `ICON_SIZE`, and the accepted icon extensions. |
| `globe_genai/data_validation.py` | Loads the CSV/XLSX/GeoJSON files and builds the data-quality warnings. |
| `globe_genai/filters.py` | `apply_filters()`: the filtering and search logic. |
| `globe_genai/map_view.py` | `build_map()` and `render_map()`: continents, glow effect, markers, and detection of the clicked marker. |
| `data/icons/` | One logo per institution. The file name (without extension) must equal the `institution_id`. |

---

## ⚙️ Installation and Setup

### 1. Prerequisites

- **Python 3.11 or newer** (the dev container uses 3.11).
- **Git**.
- An internet connection when running the app (web fonts are loaded from Google Fonts).

### 2. Clone the repository

```bash
git clone https://github.com/rafaelsantiagosilva/globe-genai.git
cd globe-genai
```

### 3. Create and activate a virtual environment

```bash
python -m venv .venv
```

**Windows**

```bash
.venv\Scripts\activate
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 4. Install the dependencies

```bash
pip install -r requirements.txt
```

### 5. Dataset

No extra preparation is needed: the repository already includes the processed tables, the continent GeoJSON, the institution logos, and the raw spreadsheet under `data/`. The app expects these files at startup:

| File | Required for |
| --- | --- |
| `data/processed/institutions.csv` | Institutions and their coordinates |
| `data/processed/researchers.csv` | Researchers linked to institutions |
| `data/raw/institutions_and_researchers.xlsx` | Read at startup by `load_dataframe()` in `app.py` (the loaded table is currently not used further, but the file must exist) |
| `data/geo/continents.geojson` | Continent outlines |
| `data/icons/` | Optional; markers fall back to a default icon |

### 6. Environment variables

The project does not use environment variables or API keys.

### 7. Run the application

```bash
streamlit run app.py
```

Streamlit prints a local URL, by default <http://localhost:8501>.

> **Dev Container / Codespaces:** `.devcontainer/devcontainer.json` installs `requirements.txt` and starts `streamlit run app.py` automatically on port 8501.

---

## 🖥️ Usage

1. **Launch the app** with `streamlit run app.py`. The data is loaded automatically from the `data/` folder; there is no upload step.
2. **Check the warnings (if any).** At the top of the page, yellow notices list data problems (for example, institutions without coordinates). Open **View details** to see the affected rows, or click **Ignore** to hide a notice. Rows with missing or invalid coordinates are left out of the map.
3. **Explore the map.** Drag to pan and use the mouse wheel, double-click, or the zoom buttons to zoom. Hover over a continent to highlight it and see its name. Hover over a marker to see the institution name and country.
4. **Filter.**
   - **Continent**: choose a continent, or `All`.
   - **Region / Country**: lists only the countries in the chosen continent. It resets to `All` when the continent changes.
   - **Search**: type part of an institution name, a continent name, or a researcher name. The filters are combined, and the line below the filters shows how many institutions were found.
5. **Open the statistics panel.** Click **More information** (above the map, on the right) to see the number of researchers, institutions, and countries for the current filter. Select a country for its institutions and researchers, and use **← All regions** to go back.
6. **Open an institution.** Click a marker to open the details dialog with the institution's logo, country, continent, and researchers. Close it to continue exploring.

---

## 🎨 Customization and Editable Resources

| What | Where | Effect and constraints |
| --- | --- | --- |
| **Continent colors** | `CONTINENTS_COLORS` in [`globe_genai/config.py`](globe_genai/config.py) | Controls the fill, outline, and glow of each continent, the marker ring color, and the dialog accent color. Keys must match the `CONTINENT` property in `continents.geojson` and the names returned by `identify_continent()`. Values are hex strings. |
| **Logo** | [`assets/logo.png`](assets/logo.png), `LOGO_PATH` in `config.py` | Shown in the app header (80 px wide). Replace the file, or change the path in `config.py`. |
| **Page, dialog, and filter styles** | [`assets/styles/styles.css`](assets/styles/styles.css) | Injected by `apply_styles()`. Some selectors depend on the widget `key` values set in `app.py`. |
| **Map styles** | [`assets/styles/map.css`](assets/styles/map.css) | Ocean background, glow, continent hover effect, tooltips, and marker hover. Injected into the map by `apply_map_styles()`. |
| **Streamlit theme** | [`.streamlit/config.toml`](.streamlit/config.toml) | Base theme, primary and background colors, sidebar colors. |
| **Dataset** | `data/processed/institutions.csv`, `data/processed/researchers.csv` | `institutions.csv` columns: `University / Institute`, `Country`, `institution_id`, `lat`, `lon`. `researchers.csv` columns: `Research Name`, `researcher_id`, `institution_id`. `institution_id` links the two tables. Latitude must be in [-90, 90] and longitude in [-180, 180]. These column names are hardcoded in the code. To use other files, change the paths in `load_data()` (`globe_genai/data_validation.py`). |
| **Institution logos** | `data/icons/` | One file per institution named `<institution_id>.<ext>` (`.png`, `.svg`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.ico`). Raster images are shrunk to 96 px. Institutions without a file get the default icon. |
| **Marker size** | `ICON_SIZE` in `config.py` | Marker diameter in pixels (currently 44). |
| **Accepted logo formats** | `ICON_EXTENSIONS` in `config.py` | Set of file extensions scanned in `data/icons/`. |
| **Country → continent mapping** | `COUNTRIES_BY_CONTINENT` and `COUNTRY_ALIASES` in [`globe_genai/countries_in_continents.py`](globe_genai/countries_in_continents.py) | Add a country or an alternative spelling here when it does not appear under a continent. Institutions whose country cannot be mapped have no continent: they are shown under `All`, but not under any specific continent. |
| **Map configuration** | `build_map()` in `globe_genai/map_view.py` | Initial center `[10, 0]`, initial and minimum zoom (`2`), and world bounds are hardcoded; changing them requires editing the code. The map height (780 px) is set in `render_map()`. Glow and fill parameters (weight, opacity) are also set in `build_map()`. |
| **Content width** | `app.py` | The `max-width: 1100px` rule is hardcoded in the injected `<style>` block. |

### Notes on the current color palette

The palette documented in the old README is **outdated**. The colors actually used come from `CONTINENTS_COLORS` in `globe_genai/config.py`:

| Continent | Color |
| --- | --- |
| North America | `#7C83FD` |
| South America | `#2FBF8F` |
| Europe | `#4FA3F7` |
| Africa | `#F2A65A` |
| Asia | `#F26D85` |
| Oceania | `#2EC4B6` |
| Australia (alias key for Oceania) | `#2EC4B6` |
| Antarctica | `#9FB3C8` |

The `fill` values stored in `data/geo/continents.geojson` are only used as a fallback for a continent missing from `CONTINENTS_COLORS` (and `#cccccc` if there is none).

### Things to be aware of

- **Stale CSS selector:** `styles.css` styles the "More information" button through `.st-key-menu_regioes`, but the container in `app.py` uses the key `regions_menu`. The button style therefore does not currently apply. Rename one of the two to match.
- **Theme key typo:** `.streamlit/config.toml` contains `secondaryBackgroudColor` (misspelled); the intended Streamlit option name is `secondaryBackgroundColor`, so this line likely has no effect.
- **Regenerating the processed data:** `notebooks/data_cleaning.ipynb` creates `institutions.csv` and `researchers.csv` from the raw spreadsheet (deduplication, splitting rows with multiple institutions, ID creation), but it reads the file from a Colab path (`/content/...`) and **does not generate the `lat`/`lon` columns**. The code that obtained the coordinates is not in this repository.
- **Logo lookup report:** `data/logos_report.csv` documents how institution logos were collected (`status`, `fonte`, `url`, `arquivo`). It is not read by the app.

---

## 🚧 Features Not Implemented

<!-- Add features that could not be implemented here. -->

---

## 👥 Contributors

- Felipe Silva Araújo
- Júlia Christina Fraga de Brito
- Mariana Nogueira Neves
- Rafael Santiago da Silva

---

## 📄 License

No license file was found in this repository, so no license is specified.