# Ship Fleet Emissions Analysis (Power BI)

A four-page Power BI dashboard analysing CO₂ emissions and fuel use for a fleet of about 5,600 ships across 2022–2024. The data is synthetic and modelled on the EU MRV (THETIS-MRV) public emission reports.

**Question:** which ship types and ages burn the most compared with comparable ships, and is the fleet getting more efficient over time?

**Important Caveat: the data is synthetic.** It was generated it in Python so that it has the structure, scale and data-quality problems of the real EMSA files, plus realistic relationships (ship-type differences, size and speed effects, an age penalty, fuel-type shifts, year-on-year changes). Those patterns were designed into the data, so the findings below demonstrate the analysis method, not real-world conclusions about shipping. The model and measures are written so the real files can be swapped in, though column names would need checking.

![Overview page](images/01_overview.png)
![Efficiency page](images/02_efficiency.png)
![Performers page](images/03_performers.png)
![Insights page](images/04_insights.png)

---

## Dataset

| File | Rows (before cleaning) | Notes |
|---|---|---|
| `EU_MRV_2022_synthetic.xlsx` | 5,414 | 34 columns |
| `EU_MRV_2023_synthetic.xlsx` | 5,435 | 34 columns; "CO2" spelled differently from the other years |
| `EU_MRV_2024_synthetic.xlsx` | 5,337 | 35 columns; adds ETS-liable CO₂ |
| `ship_register_synthetic.xlsx` | 5,600 | One row per ship: year built, gross tonnage, deadweight |

**Grain:** one row per ship, per company, per reporting year. A ship that changed company mid-year appears twice, with its totals split between the two companies.

**Key columns:** IMO Number, Ship type, Flag State, Company Name, Verifier Name, total fuel and CO₂ (tonnes), CO₂ split by voyage type and at berth, hours at sea, CO₂ per nautical mile, and a text field for technical efficiency (EEDI/EIV). A full description is in [`data_dictionary.md`](data_dictionary.md).

Real EMSA magnitudes are larger than these (more ships, higher totals), so absolute figures here are illustrative.

---

## Data Quality Process

Rows before cleaning: 5,414 (2022), 5,435 (2023), 5,337 (2024), **16,186 in total**. Rows after removing duplicates: **16,153**.

| Issue | Treatment |
|---|---|
| `Division by zero!` text in per-distance and transport-work columns (ships with zero hours at sea) | These were replaced with NULLs and the columns set to numeric. These ships stay in the fact table because they still emit at berth. |
| Column names and order differ between years (CO2 vs CO₂, re-cased labels, an extra 2024 column) | Names were harmonised before appending the three years. |
| Ship type renamed in 2022 (`Ro-ro ship`, `Refrigerated cargo carrier`), plus case and trailing-space variants | Standardised to 13 ship types. |
| Flag State spelling variants (`UK`, `U.K.`, `Marshall Is.`, `Türkiye`/`Turkey`, and others) | These were mapped to one name per flag state (29 flag states). |
| Company name variants (case, missing full stops, double spaces) | Standardised: trimmed, upper-cased, punctuation removed. |
| Exact duplicate rows (33, identical in every column) | Removed with `Table.Distinct` over all columns, after appending the years. Rows: 16,186 → 16,153. |
| Duplicate IMO numbers that are not exact duplicates | Kept. These are mid-year company changes and sum correctly. |
| Fuel and CO₂ values off by 10× or 0.1× | Not deleted. Flagged in the model (see Outlier Flag) and excluded from the dashboard. |
| Blank deadweight (about 2% of the register) | Left null. Deadweight is not used in the analysis. |
| Calculated columns (Age, Age Bands order, Size Bands order) loading as text | Set to whole number so they sort and aggregate correctly. |

---

## Data Model

A star schema. Each dimension filters the fact table one-to-many, in a single direction.

![Data model](images/05_data_model.png)

```
DimShip ──────┐
DimFlag ──────┤
DimCompany ───┼──►  FactMRV  (one row per ship, company and year)
DimVerifier ──┤
DimYear ──────┘
```

| Relationship | Key |
|---|---|
| DimShip → FactMRV | IMO Number |
| DimFlag → FactMRV | Flag State |
| DimCompany → FactMRV | Company Name |
| DimVerifier → FactMRV | Verifier Name |
| DimYear → FactMRV | Reporting Period |

`DimShip` is built from the MRV files (name) and the ship register (ship type, year built, gross tonnage, deadweight). It adds **Age** (2024 minus year built), **Age Bands** (0–5, 5–10, 10–15, 15–20, 20+ years) and **Size Bands** (Small, Medium, Large, Very Large, by gross tonnage), each with a numeric sort column. The staging queries and the register are set not to load, so only the fact table and the dimensions are in the model.

---

## Measures and Calculated Columns

The main design decision was how to compare efficiency fairly. CO₂ per hour on it's own mostly reflects ship size, because big ships typically burn more. So the dashboard uses two size-aware measures:

- **CO₂ per 1,000 GT-hour:** emissions at sea divided by size-weighted hours at sea.
- **Relative intensity:** a ship's CO₂ per nautical mile divided by the median for ships of the same type and size band (its peers). The standard here is 1.00 is typical, 1.15 is 15% above peers, 0.90 is 10% below.

```
Total CO2              = SUM ( FactMRV[CO₂ Total] )
Total Fuel             = SUM ( FactMRV[Fuel Total] )
Berthing CO2           = SUM ( FactMRV[CO₂ At Berth] )
CO2 At Sea             = [Total CO2] - [Berthing CO2]
Berth Share Percent    = DIVIDE ( [Berthing CO2], [Total CO2] )
Ships                  = DISTINCTCOUNT ( FactMRV[IMO Number] )

Sea GT-Hours (000)     =
    SUMX ( FactMRV, FactMRV[Hours At Sea] * RELATED ( DimShip[Gross Tonnage] ) ) / 1000
CO2 per 1000 GT-Hour   = DIVIDE ( [CO2 At Sea], [Sea GT-Hours (000)] )
```

Calculated column in `FactMRV`:

```
Outlier Flag =
VAR ThisType = RELATED ( DimShip[Ship type] )
VAR ThisSize = RELATED ( DimShip[Size Bands] )
VAR Ratio    = FactMRV[CO₂ Per NM]
VAR Med =
    CALCULATE (
        MEDIAN ( FactMRV[CO₂ Per NM] ),
        ALL ( FactMRV ),
        DimShip[Ship type] = ThisType,
        DimShip[Size Bands] = ThisSize
    )
VAR Rel = DIVIDE ( Ratio, Med )
RETURN
    IF ( ISBLANK ( Rel ), "No ratio",
        IF ( Rel > 4 || Rel < 0.25, "Outlier", "Normal" ) )
```

`FactMRV` also holds `Peer Median CO2 per NM` (the median above) and `Relative Intensity` (`CO₂ Per NM` divided by that median).

```
Avg Relative Intensity =
CALCULATE ( AVERAGE ( FactMRV[Relative Intensity] ), FactMRV[Outlier Flag] = "Normal" )

Avg Relative Intensity (5+ ships) =
IF ( [Ships] >= 5, [Avg Relative Intensity] )

Flagged Ship-Years Percent =
DIVIDE ( CALCULATE ( COUNTROWS ( FactMRV ), FactMRV[Outlier Flag] = "Outlier" ), COUNTROWS ( FactMRV ) )
```

**Outlier Flag labels**
- **Normal:** between 0.25× and 4× the peer median.
- **Outlier:** above 4× or below 0.25× the peer median. These are most likely data errors, and the single label covers both directions.
- **No ratio:** CO₂ per mile cannot be calculated, usually because the ship had zero hours at sea.

**Which records the dashboard uses.** The Overview, Efficiency and Performers pages are filtered to `Outlier Flag = Normal`, so ship-years labelled Outlier and No ratio are both left out of those totals. The Outlier records are suspected errors. The No ratio records are real emissions (mostly berth emissions from ships with no sea hours), but they are only about 0.2M tonnes, or 0.07% of the total, so leaving them out changes nothing material. The Insights page shows the flagged records themselves, so it does not use this filter on its flag chart.

---

## Dashboard Pages

| Page | What it shows |
|---|---|
| **Overview** | Total CO₂, total fuel, ships and berth share; total CO₂ by ship type; total emissions per year; top 10 flag states by emissions. |
| **Efficiency** | CO₂ per 1,000 GT-hour by ship type and by year; average relative intensity by age band. |
| **Performers** | The 10 ships furthest above and furthest below their peers, ranked by average relative intensity. |
| **Insights** | Headline cards, key findings, recommendations, and the share of flagged records by ship type. |

Every page has slicers for reporting period, ship type and flag state, plus a navigation bar and short definition boxes for the less obvious terms.

Headline figures on the Overview (all years, Normal records): **282.0M tonnes of CO₂, 90.3M tonnes of fuel, 5,597 ships, berth share 9.0%.**

---

## Key Findings

### 1. Ship type sets the baseline, with a fivefold spread in intensity

Tonnes of CO₂ emitted at sea, per 1,000 GT, per hour at sea:

| Ship type | CO₂ per 1,000 GT-hour |
|---|---|
| Refrigerated cargo ship | 0.376 |
| Ro-pax ship | 0.237 |
| Ro-ro cargo ship | 0.212 |
| General cargo ship | 0.178 |
| Other ship types | 0.177 |
| Passenger ship | 0.164 |
| Chemical tanker | 0.163 |
| Container ship | 0.151 |
| Gas carrier | 0.121 |
| LNG carrier | 0.101 |
| Vehicle carrier | 0.086 |
| Bulk carrier | 0.080 |
| Oil tanker | 0.077 |

Faster ship types sit at the top and slow bulk carriers and tankers at the bottom. Total emissions tell a different story: container ships (about 56M tonnes over three years) and bulk carriers (about 42M) emit the most in absolute terms because there are many of them. Container ships are only mid-table on intensity.

### 2. Older ships run worse than their peers

Average relative intensity by age band, each ship compared with ships of the same type and size, across the whole fleet:

| Age band | Avg relative intensity |
|---|---|
| 0–5 years | 0.96 |
| 5–10 years | 1.02 |
| 10–15 years | 1.05 |
| 15–20 years | 1.09 |
| 20+ years | 1.12 |

Ships over 20 years old run about 12% above their peers and ships under 5 years about 4% below, a gap of 16 percentage points. The rise is steady across the bands. Because the comparison is within ship type and size band, the pattern is not just ship-type mix.

### 3. No efficiency improvement from 2022 to 2024

Size-adjusted intensity was 0.124 in 2022, 0.122 in 2023 and 0.123 in 2024. Total emissions were roughly 94 million tonnes a year throughout (93.7M, 94.0M and 94.4M). The fleet as a whole did not get more efficient over the period.

### 4. The worst individual ships sit at 2.4–2.7× their peers

| Ship | Type | Avg relative intensity |
|---|---|---|
| Oriental Fortune V | Container ship | 2.70 |
| Southern Wave III | Container ship | 2.58 |
| Titan Horizon II | Other ship types | 2.57 |
| Pacific Mariner | Gas carrier | 2.55 |
| Western Eagle I | Other ship types | 2.50 |

The best 10 sit at 0.29–0.35. My working explanation for the worst ships is speed, since fuel per mile rises roughly with the square of speed. I have not tested it, because speed is not a column in the data. The best-10 values also sit just above the 0.25 outlier cutoff, so some of them may be undetected data errors rather than genuinely efficient ships. "Other ship types" appears at both extremes (eight of the best 10 and four of the worst 10) because it is the most varied group.

### 5. About 0.5% of ship-years are likely data errors, worth about 1.85% of CO₂ at sea

After removing duplicates, 80 of 16,153 ship-years (0.50%) are labelled Outlier, and another 122 have no ratio. The Outlier records hold about 4.8M tonnes of CO₂ at sea out of 261.6M. They appear in every ship type except passenger ships, in small amounts (0.1% to 0.7% of each type's ship-years). Left in, they distort both the totals and every ranking.

---

## Supporting Findings

- **Berth emissions are about 9% of total CO₂** (about 25M tonnes), which is the share addressable by port measures such as shore power. It varies a lot by ship type: it is highest for "Other ship types" (18%), oil tankers (15%), ro-pax ships (14%) and chemical tankers (13%), and lowest for container ships (3%).
- **Emissions are concentrated by flag state.** Marshall Islands (about 36M tonnes), Liberia (about 33M), Panama (about 32M) and Malta (about 25M) together account for 44% of emissions.

**Method corrections along the way**
- My first efficiency charts used CO₂ per sea hour. The worst ships were simply the biggest (passenger ships, container ships, LNG carriers), and intensity rose from about 1.6 for small ships to about 12 for very large ones. I replaced it with the size-weighted and peer-relative measures above.
- My first "worst 10 ships" table used a Top N filter on ship name. Two different ships share the name NORDIC PRIDE III, so a ship with a low value (4.34) slipped into a list of values above 18. Filtering on IMO Number fixed it.
- The age-band chart briefly carried a leftover Top N filter on flag state, so it covered only the top 10 flags and gave slightly different values (1.03, 1.08 and 1.14 for three of the bands). I found this when I recomputed the figures independently and removed the filter.
- The first model still contained 33 exact duplicate rows that the cleaning notes said were removed. A row count check against the raw total caught it, and a `Table.Distinct` step fixed it.

**A rejected finding**
- I ranked companies on average relative intensity and required at least 5 ships. The top 10 still sat at 1.3–1.4× their peers. With 295 qualifying companies, that is about what chance alone produces, and the synthetic data has no company effect built in. I decided to dropped the visual rather than report it.

---

## Recommendations

1. Retrofits or replacements prioritised  for ships over 15 years old. They run 9% above peers at 15–20 years and 12% above at 20+, and they account for about 29% of emissions.
2. Look at shore power at berth, which addresses about 9% of emissions. Start with the ship types that spend the most emissions at berth: oil tankers, ro-pax ships and chemical tankers. Container ships, at 3%, gain little.
3. Benchmark companies on peer-adjusted intensity, but only fleets of 10 or more ships (129 companies meet this).
4. Add validation checks at reporting time to catch values far outside peer ranges.

---

## Limitations

- **The data is synthetic.** Every pattern here reflects assumptions I built into the generator. The value of the project is the method, not the findings. The generator script is not included in this repository.
- **Annual data only,** so there is no seasonality.
- **CO₂ per sea hour is not efficiency.** It mostly reflects size and speed, which is why the dashboard leads with size-adjusted and peer-relative measures.
- **Peer groups use broad size bands.** CO₂ per mile rises with ship size, so within a wide band the larger ships may look worse than their peers.
- **The outlier thresholds (4× and 0.25×) are crude.** They catch gross errors such as values off by 10×, but milder errors pass as Normal.
- **Flags apply to ship-years,** so a ship can be flagged in one year and normal in another.
- **Speed is untested.** Distance and average speed could be derived from the CO₂ and per-distance columns, which would test the speed explanation in finding 4.
- **Company-level results are noise** in this data, as described above.
- **Shore power is not equally available at every port.** The berth figures show where emissions are, not where the measure is feasible.

---

## How to open the report

The `.pbix` file loads the four Excel files from the `data/` folder. After cloning, open it in Power BI Desktop, go to **Transform data → Data source settings → Change Source**, and point each file to your local `data/` folder. Then refresh.

---

## Tech Stack

- **Power BI Desktop:** Power Query (cleaning, appending, dimension tables), data modelling (star schema), DAX (calculated columns, measures, `CALCULATE`, `SUMX`/`RELATED`, `DIVIDE`).
- **Excel:** source files.
- **Python (pandas, numpy, openpyxl):** used only to generate the practice dataset.

---

## Repository Structure

```
├── README.md
├── data_dictionary.md
├── data/
│   ├── EU_MRV_2022_synthetic.xlsx
│   ├── EU_MRV_2023_synthetic.xlsx
│   ├── EU_MRV_2024_synthetic.xlsx
│   └── ship_register_synthetic.xlsx
├── dashboard/
│   └── MRV_synthetic_worked.pbix
└── images/
    ├── 01_overview.png
    ├── 02_efficiency.png
    ├── 03_performers.png
    ├── 04_insights.png
    └── 05_data_model.png
```

---

## About

Marine engineering graduate building a data analytics portfolio. This project covers modelling and visualisation in Power BI. For the SQL side, see [Marine Fleet Reliability & Maintenance Analysis](https://github.com/kingdavidgeorge0/Marine_Fleet_SQL_Analysis).

The data structure is modelled on the EU MRV system, whose public emission reports are published by EMSA at https://mrv.emsa.europa.eu/#public/emission-report. No data in this repository comes from EMSA or any real ship or company.
