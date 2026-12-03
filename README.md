
# NFL Sports Betting Intelligence

An academic machine learning and business analytics project investigating NFL betting-market efficiency, game-outcome prediction, and the feasibility of a competitively priced sportsbook.

The project includes three research notebooks and a functional interactive AI Sportsbook prototype that translates research findings into customer-facing and business management dashboards.
## Presentation and Interactive Demonstration

- [Final PowerPoint Presentation](NFL_Sportsbook_Broadcast_Final.pptx) — Research findings, business implications, and AI investment opportunities for bettors, sportsbook operators, and investors.
- [Interactive Sportsbook Prototype](NFL_Sportsbook_Interactive.html) — Download the HTML file and open it in a web browser. No Google Colab required.
- [AI Sportsbook Prototype Notebook](NFL_AI_Sportsbook_Prototype.ipynb) — Python-based implementation and interactive dashboards.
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
| [AI Sportsbook Prototype](NFL_AI_Sportsbook_Prototype.ipynb) | Interactive customer-facing and business management dashboards based on Research D results. |

Additional resources:

- [Research D documentation](README_Research_D.md)
- [Research D test results, charts and data dictionary](NFL_Research_D_Test_Results/)

## Data and methodology

Research uses NFL play-by-play data, historical Aussie Sports Betting records and historical multi-book sportsbook odds. Research A examines 2022–2025 markets. The predictive modeling workflow uses chronological splits and prior-game features to reduce leakage.

Research D uses 1,686 eligible games:

- Training: 1,119 games (2020–2023)
- Validation: 284 games (2024)
- Independent testing: 283 games (2025)

Evaluation includes log loss, Brier score, classification accuracy, market benchmarks and paired bootstrap comparisons where implemented.

Research D selects a hybrid of 80% Pinnacle probability and 20% logistic regression probability on validation data before independent testing.

## Selected independent 2025 findings — Research D

| Measure | Result |
|---|---:|
| Pinnacle log loss | 0.6106 |
| Hybrid model log loss | 0.6129 |
| Prediction accuracy (both) | 66.78% |
| Additional handle required by fixed low-margin pricing to match traditional profit under balanced liabilities | 40.16% |
| Fixed low-margin quotes beating average sampled market odds | 62.72% |
| Hybrid adaptive quotes matching or exceeding best sampled price | 21.02% |

All five pricing strategies produced positive simulated operating profits under the three modeled wagering scenarios.

AI did not establish superior out-of-sample prediction or consistent profitability improvements. Lower-margin pricing offers conditional business potential, subject to customer demand, risk and operating costs.

## Interactive AI Sportsbook prototype

The prototype translates Research D findings into an interactive proof of concept using historical NFL data.

It contains 283 historical NFL games, five pricing strategies and three financial scenarios.

### Pricing strategies

- Traditional
- Fixed Low Margin
- Hybrid Fixed
- Market Adaptive
- Hybrid Adaptive

### Customer Experience dashboard

The customer-facing dashboard allows users to select historical NFL games and compare pricing strategies.

Features include:

- Interactive NFL game selection
- Interactive pricing strategy selection
- Home and away team decimal odds
- Estimated win probabilities
- Historical market average odds
- Historical best sampled market odds
- Transparent overround disclosure
- Theoretical sportsbook hold disclosure

The dashboard demonstrates how alternative pricing strategies can affect quoted customer payouts.

### Business Management dashboard

The business management dashboard allows users to evaluate simulated financial performance across pricing strategies and wagering scenarios.

Features include:

- Interactive pricing strategy selection
- Interactive wagering scenario selection
- Total wagering handle
- Operating profit and operating margin
- Gross profit, gaming taxes and operating costs
- Traditional sportsbook profit benchmark
- Profit differences between pricing strategies
- Required wagering handle to match traditional profit
- Required percentage growth in wagering handle

### Illustrative business results

The following results use the balanced-liabilities scenario and a historical simulated handle of $2,830,000.

| Metric | Traditional | Market Adaptive |
|---|---:|---:|
| Total handle | $2,830,000 | $2,830,000 |
| Operating profit | $68,369.23 | $47,680.28 |
| Operating margin | 2.42% | 1.68% |
| Required handle growth to match traditional profit | 0.00% | 35.87% |

These results illustrate the trade-off between competitive customer pricing and sportsbook profitability.

Required handle growth represents a modeled business threshold, not a forecast of customer demand.

## Prototype testing and validation

The prototype was tested in Google Colab.

Completed checks include:

- Customer-facing dashboard rendering
- Business management dashboard rendering
- NFL game selection
- Customer pricing strategy selection
- Business pricing strategy selection
- Wagering scenario selection
- Sample financial calculation reconciliation
- Required handle growth calculation verification
- Full notebook execution following a runtime restart

The development notebook completed its final full execution without reported errors.

These checks establish basic prototype functionality, not production readiness or independent validation of every possible user selection.

## Business value and limitations

The project illustrates how probability calibration, competitive pricing and financial simulation can inform sportsbook product design.

The prototype connects machine learning research with customer experience, pricing transparency and business performance analysis.

Results are historical and scenario-based, not evidence of live profitability. Wagering behavior, expenses and taxes are hypothetical; customer price elasticity is not estimated. Opening quote synchronization is unverified. Quoted payout improvements are not realized customer returns.

The prototype uses previously generated research results rather than live sportsbook feeds or real-time model training.

It does not process real wagers, payments or customer accounts.

## Reproducibility

The notebooks were developed in Python using Google Colab, pandas, NumPy, scikit-learn and plotting libraries. The interactive prototype also uses ipywidgets and HTML.

Original source data and Google Drive paths are required for execution; adapt paths to your environment.

The repository contains cleaned research notebook copies with selected outputs retained. These copies have not been independently rerun after cleaning.

Raw source datasets are excluded because redistribution permissions have not been verified.

### Running the prototype

1. Download NFL_AI_Sportsbook_Prototype.ipynb.
2. Open the notebook in Google Colab.
3. Mount Google Drive.
4. Configure the research results folder.
5. Ensure the required Research D CSV files and referenced research notebook are accessible.
6. Restart the runtime and run all cells.
7. Use the Customer Experience and Business Management tabs to explore the results.

The prototype requires the following CSV files:

- test_pricing.csv
- test_customer_price_details.csv
- test_financial_summary.csv
- test_business_viability.csv

The default results folder is:

    /content/drive/MyDrive/NFL_Research_D_Results

The notebook also references the original Research D notebook to verify financial assumptions. Adjust the notebook path if necessary.

GitHub provides notebook storage and static viewing. Google Colab is the intended environment for interactive execution.

This repository is not a self-contained executable package.

## Intended use

This project was developed for academic research and educational demonstration.

The AI Sportsbook prototype is a historical simulation and proof of concept. It is not a commercial sportsbook, live betting platform or real-money wagering application.

The findings should not be interpreted as betting recommendations, guaranteed financial returns or evidence of future commercial profitability.

