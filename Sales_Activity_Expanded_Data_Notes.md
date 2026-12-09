# Expanded sales activity data

These are synthetic teaching data, not real customer records. The three
expanded CSVs retain all original records and add 25,000 fictional accounts
and opportunities with related activities. The original source files are
unchanged. The expanded sample has one opportunity per account.

- Join accounts to opportunities on `Account_ID`.
- Join activities to opportunities on `Opportunity_ID`.
- To predict at `Snapshot_Date`, include only activities on or before that
  date. Aggregate them per opportunity and left-join, filling missing counts
  with zero. Some activities occur after the snapshot, including on the close
  date; their ordering within a day is unknown.
- Use `Won` as a binary target for logistic regression or `Sales_Cycle_Days`
  as a continuous target for linear regression. Do not use the outcome,
  close date, or sales cycle as predictors at the snapshot.
- Split data into training and test sets before fitting preprocessing. For
  a historical time-based evaluation, training outcomes must be known before
  the earliest test snapshot.

The new records contain random variation with patterns relating deal size,
lead source, and early activity to sales-cycle length and win probability.
The original records were generated differently and have a weaker
sales-cycle pattern; this mixed provenance is important when interpreting
results. The data are observational, so associations do not establish that
sales activity causes an outcome.
