# Insurance Claims Risk Analysis

An end-to-end data analyst project: cleaning a messy insurance dataset, analysing it with SQL, and turning the findings into a dashboard and a short business recommendation.

## Business problem
An insurance company wants to know **which customers file claims and which ones cost the most**, so it can price policies and target reviews more sensibly.

## Business questions
1. Which customer groups (age band, car type, urban or rural, traffic points) have the highest claim rate?
2. Among customers who claimed, what is linked to larger claim amounts?
3. Does past claim history predict a new claim?
4. How should missing values be handled, and does that change the results?
5. Which group should be reviewed or repriced, and what is the estimated saving?

## Data
- **Source:** [dataset name] on Kaggle, [link]
- **Size:** 10,302 customers, 27 columns (one row per customer)
- **Key columns:** `claim_flag` (filed a claim or not) and `clm_amt` (claim amount)
- **Licence:** listed as "Unknown" on Kaggle, so I have not re-uploaded the data. To reproduce my work, download it from the link above and run the notebook.

## Data cleaning
| Problem found | What I did |
|---|---|
| `INCOME`, `HOME_VAL`, `BLUEBOOK`, `OLDCLAIM`, `CLM_AMT` stored as text because of `$` and commas | Removed the symbols and converted them to numbers |
| Labels with a `z_` prefix (for example in `EDUCATION` and `URBANICITY`) | Removed the prefix from all text columns |
| `CAR_AGE` had impossible negative values (minimum -3) | Set them to missing instead of deleting customers |
| Missing values in `OCCUPATION`, `CAR_AGE`, `HOME_VAL`, `INCOME`, `YOJ`, `AGE` (about 5-6% each, `AGE` under 0.1%) | Filled numeric columns with the median and added `_missing` flag columns so the gaps stay visible. Filled `OCCUPATION` with "Unknown" |
| 7 customers with commutes over 100 minutes (maximum 142) | Kept them: rare but plausible |
| Mixed-case column names | Converted to lowercase for PostgreSQL |

**Limitation:** median filling is simple, but it can understate real differences between customers. [Add one line later on whether it affected your results.]

## Tools
Python (Pandas), Kaggle Notebooks, PostgreSQL, SQL, [Power BI / Tableau Public, planned]

## Project status
- [x] Chose dataset and defined business questions
- [x] Cleaned the data in Pandas
- [ ] Load cleaned data into PostgreSQL
- [ ] Answer 10 business questions in SQL
- [ ] Statistical test (for example urban vs rural claim rates)
- [ ] Dashboard
- [ ] 2-page business memo

## Key findings
*To be added after the SQL analysis. Use 3 specific numbers, for example:*
- [Claim rate overall: X%]
- [Highest-risk group: ___, with a claim rate of Y%]
- [Recommendation and estimated impact: ___]

## Repository contents
- `insurance_cleaning.ipynb`: data cleaning notebook
- `setup.sql`: creates the PostgreSQL table (no data included)
- `queries.sql`: SQL answers to the business questions (coming soon)

## Author
Lagnasha Tripathy, B.Tech CSE (2027), ITER Bhubaneswar
[LinkedIn link] | [GitHub link]
