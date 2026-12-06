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

1. **Overall claim rate:** 26.7% of the 10,302 customers filed a claim.
2. **Where customers live matters most:** urban customers claim about 5 times as often as rural ones (31.7% vs 6.5%). The average claim amount is almost identical in both areas (about 5,670), so the difference is in how often people claim, not how much.
3. **Driving record:** the claim rate rises with traffic points in both areas. In urban areas it goes from 24.3% (0 points) to 48.6% (5+ points).
4. **Past claims:** customers with past claims claim 40.5% of the time, against 17.8% for those without.
5. **Highest-risk group:** urban customers with 5+ traffic points (claim rate 48.6%, 1,184 customers). Sports cars are the riskiest car type in both areas (42.7% urban, 8.3% rural).

### Recommendation
Review pricing and underwriting for **urban customers with 5+ traffic points** and for customers **with past claims**, since they claim far more often than average.

### Estimated impact
- The urban 5+ points group is about 11% of customers (1,184 of 10,302) but accounts for roughly 21% of all claims (about 575 of 2,746 claimants). *These two figures are my own calculation from the rounded results above.*
- If targeted action reduced claims in this group by 10%, that would be about 57 fewer claims, or roughly 326,000 in claim costs at the average claim of about 5,670. *This is an illustration, not a forecast. It assumes the average claim amount stays the same, and the dataset doesn't state a currency.*

### Cautions
- These are patterns in the data, not proof of cause.
- Some groups are small (under-25s: 88 customers; rural customers with 5+ points: 101), so those rates are less reliable.
- Using age, location or education to set prices can raise fairness and legal concerns, so any pricing change would need careful review.

## Repository contents
- `insurance_cleaning.ipynb`: data cleaning notebook
- `setup.sql`: creates the PostgreSQL table (no data included)
- `queries.sql`: SQL answers to the business questions (coming soon)

## Author
Lagnasha Tripathy, B.Tech CSE (2027), ITER Bhubaneswar
[LinkedIn link] | [GitHub link]
