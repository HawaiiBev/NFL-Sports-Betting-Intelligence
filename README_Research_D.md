# NFL Research D: AI-Enhanced Sportsbook

## Research Objective

Investigate whether machine learning, competitive pricing,
and adaptive margins can create a more attractive sportsbook
while maintaining operating profitability.

## Data Source

Historical NFL sportsbook odds from 2020 through 2025.

- 1,693 original games
- Eight sportsbooks
- 1,686 eligible modeling games
- Opening moneyline odds
- Historical game outcomes

## Research Methodology

Chronological data separation:

- Training: 2020-2023 (1,119 games)
- Validation: 2024 (284 games)
- Independent testing: 2025 (283 games)

Machine learning methods:

- Logistic Regression
- Random Forest
- Hybrid probability model

Market benchmarks:

- Pinnacle implied fair probabilities
- Consensus market probabilities

The hybrid model combines 80% Pinnacle probability
with 20% Logistic Regression probability.

The hybrid weight was selected using 2024 validation
log loss and remained unchanged during 2025 testing.

## Sportsbook Pricing Strategies

1. Traditional: market probabilities, 4% overround.
2. Fixed Low Margin: market probabilities, 3% overround.
3. Hybrid Fixed: hybrid probabilities, 3% overround.
4. Market Adaptive: market probabilities, variable margin.
5. Hybrid Adaptive: hybrid probabilities, variable margin.

Adaptive margins range from 2.5% to 3.5%, based on
disagreement among sportsbook probabilities.

Adaptive margin thresholds were calibrated using
2024 market disagreement.

## Financial Simulation

Three hypothetical wagering scenarios:

- Balanced liabilities
- Equal stakes
- Favorite bias

Financial assumptions:

- $10,000 betting handle per game
- $10,000 fixed expenses per modeled period
- Variable expenses of 0.5% of handle
- Gaming tax of 15% of positive aggregate gross revenue

These assumptions represent hypothetical operating
conditions rather than actual sportsbook expenses.

## Independent 2025 Findings

Pinnacle achieved the lowest log loss of 0.6106.

The hybrid model achieved a log loss of 0.6129.
Both achieved prediction accuracy of 66.78%.

Machine learning did not demonstrate superior
out-of-sample probability prediction.

All five pricing strategies generated positive simulated
operating profits under all three wagering scenarios.

The conventional fixed low-margin strategy required
40.16% additional handle to match traditional profitability
under balanced liabilities.

The hybrid fixed strategy reduced the worst single-game
loss relative to the conventional fixed strategy by:

- 9.98% under equal stakes
- 11.81% under favorite bias

However, the hybrid strategy generated lower aggregate
profits under both unbalanced scenarios in 2025.

## Customer Competitiveness

The conventional fixed low-margin strategy:

- Beat average sampled market odds on 62.72% of quotes.
- Matched or exceeded the best price on 13.78% of quotes.
- Improved quoted payouts by an average of 1.48%.

The hybrid adaptive strategy:

- Beat average sampled market odds on 63.96% of quotes.
- Matched or exceeded the best price on 21.02% of quotes.
- Improved quoted payouts by an average of 1.01%.

## Business Value

The research demonstrates the conditional financial
feasibility of a lower-margin sportsbook.

Machine learning may contribute to selective price
competitiveness and financial risk management.

However, AI did not consistently improve prediction
accuracy or profitability.

The conventional fixed low-margin strategy provides
a strong benchmark for future product development.

## Limitations

- Historical simulation rather than live operations.
- Hypothetical customer wagering behavior.
- No empirical customer demand or price elasticity model.
- Simplified operating expenses and tax assumptions.
- Unverified synchronization of opening sportsbook quotes.
- Changes in market disagreement across seasons.
- Adaptive strategies averaged 3.0795% overround in 2025.
- Statistical uncertainty around performance differences
  has not been formally quantified.
- Quoted payout improvements are not realized customer returns.

## Reproducibility

Notebook:
NFL_Research_D_AI_Sportsbook.ipynb

Source dataset:
nfl_odds_all_books_2020_2025.csv

Source folder:
NFL_Research_B_FINAL

Results folder:
NFL_Research_D_Results

The results folder contains 16 analytical CSV files,
one data dictionary CSV, five presentation charts,
and this README (23 files total).

Mount Google Drive and confirm source paths before
executing the notebook sequentially.

A clean-runtime reproducibility test was reported on
December 2, 2026, with the following results:

- CSV files matched: 17
- Differences detected: 0
- Test charts generated: 5
- Test README exists: True

All 17 CSV outputs matched in the reported comparison.
Chart and README content equivalence was not established
by that test.

## Conclusion

Lower-margin sportsbook pricing can remain profitable
under the modeled financial conditions.

AI offers potential selective benefits, but overall
superiority to conventional market-based pricing
was not established.

The recommended next research phase would investigate
customer demand, price elasticity, and risk-adjusted
pricing using observed wagering behavior.