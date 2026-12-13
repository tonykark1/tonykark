### Quantitative risk and econometrics research

I build reproducible research in R and Python on market and counterparty risk, volatility and density forecasting, and causal econometrics. Every project pins its data and code, reports its validation failures alongside its results, and reruns from one command.

**[CV](Antonios_Karkantzelis_CV.pdf)** · **[LinkedIn](https://www.linkedin.com/in/antonios-karkantzelis-710470234/)**

#### Market and counterparty risk

| Project | Result | Stack |
|---|---|---|
| [counterparty-market-risk-validation](https://github.com/tonykark1/counterparty-market-risk-validation) | Five validation studies (VaR/ES, EPE/PFE, SA-CCR, CVA/xVA, FRTB IMA) challenging open-source engines with independent benchmarks. Every VaR model fails at least one coverage test, and FRTB comes out as an overall WARN. | Python, Hull–White MC, Basel SA-CCR |

#### Volatility and density forecasting

| Project | Result | Stack |
|---|---|---|
| [btc-realized-volatility](https://github.com/tonykark1/btc-realized-volatility) | HARQ beats HAR-RV by 5.7% QLIKE at 1 day (DM p ≈ 4e-7) over 608 walk-forward origins, yet better forecasts do not produce better trading strategies. | R, HAR/HARQ, Realized-GARCH, block bootstrap |
| [point-in-time-volatility-forecasting](https://github.com/tonykark1/point-in-time-volatility-forecasting) | Point-in-time macro data significantly improve volatility forecasts only at the 1-day horizon (Holm p < 0.001). Uses purged nested validation, with results regenerated from raw sources. | R, targets, glmnet |
| [bvar-structural-instability](https://github.com/tonykark1/bvar-structural-instability) | Stochastic volatility cuts BVAR density-forecast loss by 17% over 120 real-time FRED-MD vintages, while an adaptive estimation window adds nothing. | R, Bayesian VAR, CRPS |

#### Causal ML and econometrics

| Project | Result | Stack |
|---|---|---|
| [dml-time-series-replication](https://github.com/tonykark1/dml-time-series-replication) | Audited replication of time-series double machine learning (*Econometrics Journal* 2026). The second stage matches every published coefficient to within 1e-14, and 15 paper-versus-code discrepancies are documented. | R, glmnet, HAC |
| [greece-bank-capital-dml](https://github.com/tonykark1/greece-bank-capital-dml) | Applies that estimator to Greek bank capital. The placebo and simulation coverage checks (83–86%) argue against a causal reading, and the study says so. | R, ECB/Eurostat data |

#### Systematic and energy

| Project | Result | Stack |
|---|---|---|
| [systematic-energy-lab](https://github.com/tonykark1/systematic-energy-lab) | Pre-registered 2026 holdout. Adaptive intervals restore coverage (90.4% vs 87.1%), and a newsvendor reserve rule is cheaper in 51 of 60 cost scenarios. | R, C++20 |
