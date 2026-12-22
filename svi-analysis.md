## Task 1: Data Munging and Preparation

### Task 1.1 – Structuring
- Read the four CSV files:
  - `CALIFORNIA.csv`
  - `TEXAS.csv`
  - `VERMONT.csv`
  - `WYOMING.csv`
- Combine the datasets using Pandas.
- Export the combined dataset to:

`data/hw4_CA_TX_VT_WY_SVI_census_tract.csv`

### Task 1.2 – Cleaning
- Remove every row containing `-999` in any column.
- Export the cleaned dataset to:

`data/hw4_CA_TX_VT_WY_SVI_census_tract_cleaned.csv`

- Expected cleaned dataset: 16,223 rows.

### Task 1.3 – Enriching
- Load the cleaned dataset.
- Create a new column called `POP_PER_SQMI`.
- Calculate population per square mile using:

`E_TOTPOP / AREA_SQMI`

- Export the enriched dataset.

### Task 1.4 – Census Tract Density
- Complete the provided `compute_tract_density()` function.
- Use `DataFrame.apply()` to classify each census tract based on population density.
- Store the results in a new column called `DENSITY_TYPE`.

### Task 1.5 – Subsetting
- Keep only the following columns:

  - `ST_ABBR`
  - `COUNTY`
  - `FIPS`
  - `AREA_SQMI`
  - `E_TOTPOP`
  - `E_HU`
  - `EPL_CROWD`
  - `EP_AGE65`
  - `EP_MINRTY`
  - `EP_MUNIT`
  - `EP_POV150`
  - `EP_NOHSDP`
  - `RPL_THEMES`
  - `POP_PER_SQMI`
  - `DENSITY_TYPE`

- Export the final dataset to:

`data/hw4_CA_TX_VT_WY_SVI_census_tract_cleaned_enriched_subsetted_final.csv`

---

## Task 2: Data Exploration and Visualization

### Task 2.1 – Descriptive Statistics
- Use Pandas `describe()` to examine each state:
  - California (CA)
  - Texas (TX)
  - Vermont (VT)
  - Wyoming (WY)
- Determine the median `POP_PER_SQMI` and `AREA_SQMI` for each state.
- Compare the area differences between states.
- Determine whether Wyoming census tracts are, on average, more than 10 times larger than Vermont census tracts.
- Support your conclusion with numerical evidence.

### Task 2.2 – Scatter Plots
- Create scatter plots comparing `RPL_THEMES` and `EP_MINRTY`.
- Use:
  - X-axis: `RPL_THEMES`
  - Y-axis: `EP_MINRTY`
- Use `DENSITY_TYPE` to separate urban and rural census tracts.
- Create 8 graphs total:
  - CA-Urban
  - CA-Rural
  - TX-Urban
  - TX-Rural
  - VT-Urban
  - VT-Rural
  - WY-Urban
  - WY-Rural
- Use `DataFrame.plot.scatter()` and include a title for each graph.




