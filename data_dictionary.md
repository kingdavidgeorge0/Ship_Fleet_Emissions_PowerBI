# Data Dictionary: synthetic EU MRV-style dataset (Synthetic data)

Generated for this project. It was made to imitate the structure and typical patterns of the public EU MRV (THETIS-MRV) ship emission reports. **No row describes a real ship's emissions.** Ship names, companies and verifiers are invented. If you intend to use this portfolio dataset for your specific project, please say clearly that the data is synthetic.

## Part 1: Source files

### Files
| File | Rows | Notes |
|---|---|---|
| EU_MRV_2022_synthetic.xlsx | 5,414 | 34 columns |
| EU_MRV_2023_synthetic.xlsx | 5,435 | 34 columns, "CO2" spelled differently from 2022/2024 |
| EU_MRV_2024_synthetic.xlsx | 5,337 | 35 columns (adds ETS-liable CO₂), some labels re-cased |
| ship_register_synthetic.xlsx | 5,600 | One row per ship: Year Built, Gross Tonnage, Deadweight. Join on IMO Number. Use it for size bands and age. |

### Key columns
- **IMO Number**: ship ID (valid check digit). Join key to the register.
- **Ship type, Flag State, Company Name, Verifier Name/Country**: dimensions.
- **Total fuel consumption / Total CO₂ emissions [m tonnes]**: annual totals. "m tonnes" means metric tonnes, as in the real files.
- **CO₂ ... between ports / departed / to ports / at berth**: split of emissions by voyage type.
- **Annual Total time spent at sea [hours]**: activity.
- **Fuel consumption per distance / CO₂ per distance**: efficiency (kg per nautical mile).
- **Per transport work (mass, dwt, pax, freight)**: only filled for the ship types it applies to, blank otherwise.
- **Technical efficiency**: text such as `EEDI (12.34 gCO₂/t·nm)`; you must parse the number and the EEDI/EIV label.

### In-built trends (Not known at start)
Size effects, ship-type differences, speed effects, ageing, LNG/methanol growth, COVID recovery for passenger ships, LNG carrier and tanker growth, 2024 container-ship diversions, flag and company concentration, and ~1.5% of ships missing in any one year.

### Dataset Problems
1. `Division by zero!` text in per-distance and transport-work columns (zero distance)
2. Blanks vs. `Not applicable` in Ice Class and Technical efficiency
3. Ship type renamed in 2022 (`Ro-ro ship`, `Refrigerated cargo carrier`), plus stray upper/lower case and trailing spaces
4. Flag State variants (`UK`, `U.K.`, `Marshall Is.`, `Türkiye` vs `TURKEY`)
5. Company name variants (case, spacing, missing full stops)
6. Duplicate IMO rows: ships that changed company mid-year appear twice with split totals (do not delete these, sum them), plus a few exact duplicate rows (delete these)
7. Mixed date formats: DoC dates are dd/mm/yyyy text in 2022 and real dates in 2023/2024
8. A handful of outliers: fuel/CO₂ off by 10x or 0.1x, distance inflated
9. Decimal commas in some Technical efficiency values
10. Column names and order change between years; 2024 has an extra column
11. Blank verifier fields and missing dates for ~1% of rows
12. A few laid-up ships with almost no time at sea
13. Missing Deadweight in ~2% of the register

### Known limits
- Total CO₂ is about 96 Mt a year with ~5,400 ships, which is smaller than the real system (more ships, higher totals). Treat magnitudes as illustrative.
- Annual data only, so no seasonality.
- Relationships are simplified, so don't expect real-world precision.

---

## Part 2: The Power BI model

The three yearly files are appended into one table (16,186 rows), cleaned, and exact duplicates removed (33), leaving **16,153 rows**. The model is a star schema: `FactMRV` in the centre, filtered one-to-many (single direction) by five dimension tables.

### FactMRV (one row per ship, company and year)

| Column | Type | Description |
|---|---|---|
| IMO Number | whole number | Ship ID. Links to DimShip. |
| Reporting Period | whole number | 2022, 2023 or 2024. Links to DimYear. |
| Flag State | text | Cleaned flag state (29 values). Links to DimFlag. |
| Company Name | text | Cleaned company name. Links to DimCompany. |
| Verifier Name | text | Verifier. Links to DimVerifier. |
| CO₂ Total | decimal | Total annual CO₂, tonnes. Renamed from "Total CO₂ emissions [m tonnes]". |
| Fuel Total | decimal | Total annual fuel, tonnes. Renamed from "Total fuel consumption [m tonnes]". |
| CO₂ At Berth | decimal | CO₂ emitted at berth in ports, tonnes. |
| Hours At Sea | decimal | Annual time at sea, hours. Zero for laid-up ships. |
| CO₂ Per NM | decimal | CO₂ per nautical mile, kg. Null where hours at sea are zero (was `Division by zero!`). |
| Activity Status | text | `Active`, or `No Sea Activity` where Hours At Sea is 0. |
| *Other loaded columns* | decimal | Voyage-type CO₂ splits (between ports, departed, to ports), passenger and freight CO₂, fuel and CO₂ per transport work, ETS-liable CO₂ and fuel per distance. Loaded but not used on the dashboard. |
| Outlier Flag | text, calculated | `Normal`, `Outlier` or `No ratio` (see below). |
| Peer Median CO2 per NM | decimal, calculated | Median CO₂ per NM for the same ship type and size band. |
| Relative Intensity | decimal, calculated | CO₂ Per NM divided by the peer median. 1.00 is typical. |

**Outlier Flag values:** `Normal` is 0.25× to 4× the peer median (15,951 rows). `Outlier` is above 4× or below 0.25× and is probably a data error (80 rows). `No ratio` means CO₂ per mile could not be calculated, usually zero sea hours (122 rows).

Not carried into the model: ice class, technical efficiency (EEDI/EIV), date of compliance fields and the free-text columns, because the analysis does not use them.

### DimShip (one row per ship)

| Column | Type | Description |
|---|---|---|
| IMO Number | whole number | Primary key. |
| Name | text | Ship name (not unique: two ships share one name, so always filter on IMO Number). |
| Ship type | text | One of 13 standardised types. |
| Year Built, Gross Tonnage, Deadweight (t) | whole number | From the ship register. Deadweight is blank for about 2% of ships and unused. |
| Age | whole number | 2024 minus Year Built. |
| Age Bands | text | 0 - 5, 5 - 10, 10 - 15, 15 - 20 or 20+ yrs. |
| Age Band Order | whole number | Sort key for Age Bands. |
| Size Bands | text | Small, Medium, Large or Very Large, by gross tonnage. |
| Size Band Order | whole number | Sort key for Size Bands. |

### Other dimensions

| Table | Columns | Notes |
|---|---|---|
| DimFlag | Flag State | 29 unique flag states after cleaning. |
| DimCompany | Company Name | Standardised: trimmed, upper-cased, punctuation removed. |
| DimVerifier | Verifier Name, Verifier Country | Verifiers with blank names removed. |
| DimYear | Reporting Period | 2022, 2023, 2024. |

### Measures (in MeasuresTable)

| Measure | Meaning |
|---|---|
| Total CO2 / Total Fuel | Sum of CO₂ Total / Fuel Total. |
| Berthing CO2 | Sum of CO₂ At Berth. |
| CO2 At Sea | Total CO2 minus Berthing CO2. |
| Berth Share Percent | Berthing CO2 divided by Total CO2. |
| Ships | Distinct count of IMO Number. |
| Sea GT-Hours (000) | Hours at sea × gross tonnage, summed, in thousands. |
| CO2 per 1000 GT-Hour | CO2 At Sea divided by Sea GT-Hours (000). A size-adjusted efficiency measure. |
| Avg Relative Intensity | Average Relative Intensity over `Normal` records. |
| Avg Relative Intensity (5+ ships) | The same, shown only where a group has at least 5 ships. |
| Flagged Ship-Years Percent | Share of ship-years labelled `Outlier`. |

The dashboard pages are filtered to `Outlier Flag = Normal`. `MeasuresTable` also holds a hidden placeholder column.
