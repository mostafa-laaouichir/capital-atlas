# Capital Atlas

### Agricultural investment, capital stock & economic contribution

A Power BI analysis of how investment, depreciation and productive assets evolve across countries and regions, using public **FAOSTAT** data.

**Power BI · Power Query · DAX · HTML/CSS/JavaScript · SVG · Python**

[Download the project](https://github.com/mostafa-laaouichir/capital-atlas/releases/latest) · [Dashboard gallery](#dashboard-gallery) · [Open the project](#open-the-project) · [Methodology](docs/methodology.md)

![Capital Atlas executive overview: investment, capital stock, economic contribution and geographic comparison](docs/overview.png)

## Business context

Investment is a yearly flow; capital stock is an asset balance. Reading them together with depreciation and sector value added gives a more useful view of agriculture, forestry and fishing than a single headline investment figure.

Capital Atlas connects these measures through four analysis pages, with country selection, time comparisons and peer benchmarking. It is designed for exploring economic patterns and framing further questions; the comparisons do not establish causal effects.

| At a glance | |
| --- | --- |
| Data | FAOSTAT Capital Stock and Macro Indicators |
| Coverage | Shared report window: **1995–2023** |
| Development snapshot | **853,576** fact observations; **252** geographic entries, including countries, regions, groups and world |
| Delivery | Four-page Power BI project with custom HTML, CSS and SVG visuals |

## Business questions

| Question | Analysis |
| --- | --- |
| How much is invested, and how does the sector contribute to the economy? | Executive Overview: investment, net capital stock, sector value added, GDP share and map |
| How does investment compare with depreciation over time? | Investment & Capital: annual flows, net investment, stock and equal-length window comparisons |
| How is the sector’s economic role changing? | Economic Contribution: value added, share of GDP and percentage-point changes |
| Which peers lead, and where does a selected country sit? | Country Benchmarking: Top 10 ranking, median quadrants and searchable peer trends |

## Dashboard gallery

### Investment & Capital

Compare Morocco’s investment and depreciation across two consecutive ten-year windows.

![Investment and depreciation for Morocco with a ten-year window comparison](docs/investment-and-capital.png)

### Economic Contribution

Follow agriculture, forestry and fishing as a share of Africa’s GDP, with the 2014–2023 change expressed in percentage points.

![Africa’s sector share of GDP and change from 2014 to 2023](docs/economic-contribution.png)

### Country Benchmarking

Move from the 2023 net capital stock ranking to peer quadrants and country-level trends.

![The 2023 country rankings, peer quadrants and stock sparklines](docs/country-benchmarking.png)

## Data preparation and modeling

I prepared this project's FAOSTAT data in **Power Query**, rather than a SQL staging layer. The M queries read the normalized CSV extracts, select the required fields, apply explicit data types and source-locale number parsing, preserve geographic identifiers as text, and deduplicate geography metadata across the sources.

The model keeps **Capital Stock** and **Macro Indicators** as separate fact tables, linked to shared **Geography** and **Calendar** dimensions. DAX then defines investment, depreciation, capital-stock, economic-contribution and comparable-period measures. Keeping annual flows and asset balances separate makes their interpretation explicit.

```mermaid
flowchart LR
  A[FAOSTAT normalized CSVs] --> B[Power Query: select, type, clean and deduplicate]
  B --> C[Shared Geography and Calendar dimensions]
  C --> D[Two-fact Power BI model]
  D --> E[DAX comparisons and report]
```

The Power Query definitions are included in the semantic model. See the methodology for source fields, comparison rules and validation baselines.

## Analytical approach

- **Comparable measures.** Dollar KPIs use constant 2015 USD. Investment, depreciation, stock and value added keep their distinct definitions; GDP-share changes use percentage points.
- **Explicit time logic.** Prior-window comparisons use annual averages over equal-length windows and require complete observations in both windows.
- **Controlled geography.** Country, region, group and world remain separate published scopes. Geography and Calendar dimensions filter both fact tables.
- **Purpose-built interaction.** Map selection, trend range selection, indicator switching and searchable peer details support movement from a broad comparison to a specific observation.

## Validation

The development baseline contains **144,944 capital stock rows**, **708,632 macro indicator rows** and **252 geography rows**. A DAX smoke check also reconciles Morocco’s 2022 investment, net capital stock and GDP share to known snapshot values.

See [the repeatable DAX check](checks/model-smoke-test.dax) and [methodology notes](docs/methodology.md). New FAOSTAT releases can revise historical values, so these counts describe the documented development snapshot.

The visual resources were reduced from **2.23 MB to 1.39 MB**. The peer table initially renders a window of rows rather than every peer. These are measured reductions in payload size and rendering work; refresh and page-load timings were not benchmarked.

## Open the project

1. Download and extract the project from [Releases](https://github.com/mostafa-laaouichir/capital-atlas/releases/latest), or clone this repository.
2. Keep `Capital Atlas.pbip` beside `Capital Atlas.Report/` and `Capital Atlas.SemanticModel/`.
3. Download and extract the normalized **All Data** CSVs from [FAOSTAT Capital Stock](https://www.fao.org/faostat/en/#data/CS) and [Macro Indicators](https://www.fao.org/faostat/en/#data/MK).
4. Put both CSVs and the supplied `data/area_flags.csv` in a local data folder, using these filenames:

   - `Investment_CapitalStock_E_All_Data_(Normalized).csv`
   - `Macro-Statistics_Key_Indicators_E_All_Data_(Normalized).csv`
   - `area_flags.csv`

5. Open the PBIP in Power BI Desktop. Set **DataFolder** under **Home → Transform data → Edit parameters** to the absolute path of that folder, then refresh.

The source CSVs and local Power BI caches are excluded from the repository. In Desktop edit mode, use **Ctrl+click** on sidebar buttons to navigate. **How to use** opens the report guide.

## Repository structure

| Path | Contents |
| --- | --- |
| `Capital Atlas.pbip` | Power BI project entry point |
| `Capital Atlas.Report/` | Report pages, navigation and packaged custom visuals |
| `Capital Atlas.SemanticModel/` | TMDL model, Power Query, relationships and DAX |
| `visuals/` | Editable visual source, boundaries, flags and design assets |
| `data/area_flags.csv` | Reproducible flag lookup |
| `docs/` | Four full-resolution screenshots and methodology |
| `checks/model-smoke-test.dax` | Development baseline and known-value check |
| `scripts/rebuild_visuals.py` | Repackages the four visual resources |

## Reproduce or extend

To edit the visuals, change `visuals/visual.js` or `visuals/visual.css`, then run from the project root:

```sh
python scripts/rebuild_visuals.py --version 1.1.0.1
```

The build script uses Python’s standard library. Use a new four-part visual version when distributing an update, then reopen the report. See [Microsoft’s Power BI project documentation](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview) for the PBIP format.

## Sources & credits

Report and design by **[Mostafa Laaouichir](https://github.com/mostafa-laaouichir)**.

Statistical data: [FAOSTAT](https://www.fao.org/faostat/), under the [FAO Statistical Database Terms of Use](https://www.fao.org/contact-us/terms/db-terms-of-use/). Boundaries: [Natural Earth](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/). Flag sources are recorded in `data/area_flags.csv` and include [Flagpedia](https://flagpedia.net/) and [Wikimedia Commons](https://commons.wikimedia.org/). The background photograph is AI-generated.

**More from this portfolio:** [VelaCare — healthcare performance & receivables](https://github.com/mostafa-laaouichir/velacare).
