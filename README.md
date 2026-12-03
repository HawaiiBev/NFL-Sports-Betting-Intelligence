# NFL Sports Betting Intelligence

An academic machine learning and business analytics project investigating NFL betting-market efficiency, game-outcome prediction, and the feasibility of a competitively priced sportsbook.

## Research questions

- Do closing betting lines predict outcomes more accurately than opening lines?
- Can historical team performance improve predictions beyond market probabilities?
- Can lower-margin or AI-enhanced sportsbook pricing improve customer value while maintaining simulated profitability?

## Repository contents

| Notebook | Purpose |
|---|---|
| [Research A — Market Accuracy](NFL_Research_A_Market_Accuracy_Clean.ipynb) | Opening versus closing moneyline, spread and total accuracy; paired bootstrap tests and seasonal robustness checks. |
| [NFL Betting Analytics](NFL_Betting_Analytics_Project_Clean.ipynb) | Play-by-play feature engineering, temporal leakage audits, logistic regression and random forest comparisons using historical and market features. |
| [Research D — AI Sportsbook](NFL_Research_D_AI_Sportsbook_Clean.ipynb) | Probability modeling, hybrid pricing, financial simulation and customer price competitiveness. |

## Data and methodology

Research uses NFL play-by-play data, historical Aussie Sports Betting records and historical multi-book sportsbook odds. Research A examines 2022–2025 markets. The predictive modeling workflow uses chronological splits and prior-game features to reduce leakage. Research D uses 1,686 eligible games: 1,119 for training (2020–2023), 284 for validation (2024), and 283 for independent testing (2025).

Evaluation includes log loss, Brier score, classification accuracy, market benchmarks and paired bootstrap comparisons where implemented. Research D selects a hybrid of 80% Pinnacle probability and 20% logistic regression probability on validation data before independent testing.

## Selected independent 2025 findings — Research D

| Measure | Result |
|---|---:|
| Pinnacle log loss | 0.6106 |
| Hybrid model log loss | 0.6129 |
| Prediction accuracy (both) | 66.78% |
| Additional handle required by fixed low-margin pricing to match traditional profit under balanced liabilities | 40.16% |
| Fixed low-margin quotes beating average sampled market odds | 62.72% |
| Hybrid adaptive quotes matching or exceeding best sampled price | 21.02% |

All five pricing strategies produced positive simulated operating profits under the three modeled wagering scenarios. AI did not establish superior out-of-sample prediction or consistent profitability improvements. Lower-margin pricing offers conditional business potential, subject to customer demand, risk and operating costs.

## Business value and limitations

The project illustrates how probability calibration, competitive pricing and financial simulation can inform sportsbook product design. Results are historical and scenario-based, not evidence of live profitability. Wagering behavior, expenses and taxes are hypothetical; customer price elasticity is not estimated. Opening quote synchronization is unverified. Quoted payout improvements are not realized customer returns.

## Reproducibility

The notebooks were developed in Python using Google Colab, pandas, NumPy, scikit-learn and plotting libraries. Original source data and Google Drive paths are required for execution; adapt paths to your environment. The repository contains cleaned notebook copies with selected outputs retained. These copies have not been independently rerun after cleaning. Raw source datasets are excluded because redistribution permissions have not been verified. This repository is not a self-contained executable package.

## Intended use

Academic research and educational analysis, not a live wagering system or a guarantee of financial returns.
