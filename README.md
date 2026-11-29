# SWYNEX Data Cleaning & Preparation
### US Colleges: Tuition Cost + Graduate Salary

Task 1 of the SWYNEX Technologies internship. I cleaned two real, public datasets about US colleges and merged them into one analysis-ready file.

## Data source
Both tables come from TidyTuesday (2020-03-10), which republishes data from the US Department of Education and Payscale.

| File | Rows | Content |
|---|---|---|
| `tuition_cost_raw.csv` | 2,973 | Tuition, room & board for each college |
| `salary_potential_raw.csv` | 935 | Early/mid-career pay and STEM share of graduates |

## Issues found and how I fixed them

| Type | Table | Problem | Fix |
|---|---|---|---|
| Missing values | tuition | `state` missing in 52 rows (but `state_code` exists) | Recovered state from `state_code` (lookup built from the data itself, 5 territories added manually). **52 → 0 missing** |
| Missing values | tuition | `room_and_board` missing in 1,094 rows | Kept as missing on purpose: 848 of them are 2-year commuter colleges with no housing cost. Filling with 0 or an average would invent numbers. Added `has_housing_cost` flag |
| Missing values | salary | `make_world_better_percent` missing in 33 rows | Kept as missing (not reported by the source) |
| Duplicates | salary | 1 exact duplicate row | Removed |
| Duplicates | tuition | Checked on name + state, also after cleaning names | 0 found |
| Wrong data type | tuition | `degree_length` was text ("2 Year") | Converted to numeric `degree_years` (2 or 4) |
| Wrong data type | tuition | `type`, `state`, `state_code` were plain text | Converted to category |
| Inconsistent values | tuition | Glued/extra-space names, e.g. `University of North Texas at DallasSystem`, `American  University SystemFor-profit` | Removed double spaces and glued suffixes (2 names) |
| Inconsistent values | tuition | `Other` in `type` and `degree_length` (1 row) | Renamed to `Unknown` |
| Inconsistent values | salary | States written `New-York` (167 rows) but `New York` in the tuition table | Replaced hyphens with spaces, otherwise the merge would silently lose rows |
| Misleading column | salary | `rank` is a rank *inside each state* (1 to 25), not national | Renamed to `state_rank` |

## Merge
Joined on **normalized name + state**, not name alone, because many colleges share a name in different states (e.g. "Anderson University"). Used `validate="one_to_one"` so any accidental duplication would raise an error.

- Colleges in the final dataset: **2,973**
- Matched with salary data: **795**
- Salary rows with no match: **139** (campus names differ, e.g. "Arizona State University-Tempe"). I did not force fuzzy matches to avoid wrong joins.

## Result

| | Raw tuition table | Final cleaned file |
|---|---|---|
| Rows | 2,973 | 2,973 |
| Columns | 10 | 17 |
| Missing `state` | 52 | 0 |
| Duplicates | 0 (salary table: 1) | 0 |
| Wrong data types | 5 columns | 0 |

Remaining missing values are intentional: `room_and_board` (1,094, no housing cost), salary columns (2,178 colleges have no salary record), `make_world_better_percent` (25 more not reported), `degree_years` (1 unknown).

A quick check on the cleaned data: median in-state tuition is about $5,100 at public colleges versus about $29,500 at private ones.

![Median tuition by type](images/median_tuition_by_type.png)

## Repository structure
```
SWYNEX-Data-Cleaning-Preparation/
├── data/
│   ├── tuition_cost_raw.csv
│   ├── salary_potential_raw.csv
│   └── us_colleges_cleaned.csv
├── notebook/
│   └── data_cleaning.ipynb
├── images/
│   └── median_tuition_by_type.png
└── README.md
```

## How to run
```bash
pip install pandas matplotlib jupyter
cd notebook
jupyter notebook data_cleaning.ipynb
```

## Tools
Python, Pandas, Matplotlib, Jupyter Notebook
