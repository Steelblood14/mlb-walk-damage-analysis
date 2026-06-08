# MLB Walk Damage Analysis

A quick exploratory baseball analytics project using 2026 Statcast data to estimate how often walked batters eventually score, grouped by pitching team.

The original question was whether the Pittsburgh Pirates are hurt more by walks than other MLB teams.

## Main Findings

- The Pirates allowed walked batters to eventually score at an above-average rate.
- Pittsburgh was not the worst team in MLB by this measure.
- Teams generally had poor records in games where they allowed at least one walked batter to eventually score.
- There was a weak negative relationship between walked-batter-scored percentage and overall winning percentage.

## Tools Used

- Python
- pandas
- numpy
- matplotlib
- pybaseball
- Jupyter Notebook
- Statcast data

## Notes

This is an exploratory Statcast-based estimate. Runner advancement is inferred from base-state and scoring columns, so results should be treated as approximate rather than official scoring-data accounting.

Some pybaseball/pandas warnings may appear when running the notebook, but they do not affect the analysis output.
