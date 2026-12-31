Cedric Wilson\
12/31/2026\
wilson.cedric.c@gmail.com

## At a glance

The model of daily frequency gold spot price returns as a function of only macroeconomic variables breaks down in both moments: its coefficients shift across monetary-policy regimes, and its residuals retain volatility clustering.

- **Primary result (regime stability):** the Wald test rejects equal coefficients over four regimes of a twenty year period. Regime dependence is my main finding: a fixed-coefficient model of gold has a shelf life, with coefficients shifting between regimes separated by changes in monetary policy.
- **Secondary result (volatility clustering):** ARCH-LM rejects “no clustering” in the full-sample residuals at up to 5 and up to 20 lags, for GLD and for the IAU check (corrected Dec 16).
- **Fit:** $`R^2`$ is 0.2–0.35 in every regime and in the full sample, which is normal for daily returns.

The analysis plan was committed as `PREREGISTRATION.md` on Oct 13, 2026, and the confirmatory results were committed in `RESULTS.md` on Oct 30, 2026 before any exploration. Explaining why the model breaks down is future work.

![Figure 3](figures/fig3_coefficients.png)

Figure 3 from main text: coefficient drift.

![Figure 1d](figures/fig1d_squared_regimes.png)

Figure 1d from main text: volatility clustering remains in the model residuals.

## Introduction

Gold is remarkable- it's rare, dense, chemically unreactive, extremely conductive (third highest, electrically and thermally, behind silver and copper) and unlike most metals, colored-- a  reddish-yellow which emerges from relativistic effects. These are just some of the properties that make it valuable: for jewelry, currency, and in technological applications. Gold is a literal symbol of wealth and financial stability, and people have returned to it in times of economic uncertainty for thousands of years. Unlike other financial instruments, people of all cultures and socioeconomic backgrounds seem to appreciate its value, and for this reason I am interested in learning more about the spot price and what drives the changes of that price. By fitting spot price data to explanatory variables I obtain a model. Is this model constant in time? Is there structure in the residuals? If there is not structure in the residuals that is interesting, since that would mean I have found a model that explains gold returns well over the past 20 years. On the other hand, if there is structure that is interesting for a different reason: that structure may hold clues of its cause (major world events, changing economic regimes, change of gold's place in the economy, etc) which could help future models predict the gold price more accurately.

Previous work: Baur & Lucey (2010) [1] found that gold acts as a short term safe-haven asset in times of financial turmoil. Baur (2011) [2] investigated the effects of various known and suspected influences on gold returns at monthly frequency, and crucially found that regression on single variables can be extremely misleading. This highlighted the need for multiple regression in a strongly interacting system. Le & Chang (2012) [3] investigated the effect of oil price shocks on gold returns and found that, while there is no significant long term linear relation between the two, in the short term gold returns respond strongly to oil price shocks. Baur & Smales (2020) [4] found that geopolitical risk plays a different role than other kinds of risk in asset prices. Beckman, Berger and Czudaj (2019) [5] found that the relation of gold with other assets varies in time. These works set the stage for my analysis here.

### The question

After accounting for interest and inflation (10 year TIPS, breakeven), market fear/health (VIX, S&P500), the dollar, geopolitical uncertainty [6], copper and oil does the residual in daily gold returns exhibit structure-- volatility clustering or regime dependence-- beyond white noise? Autocorrelation in the residuals will also be explored, and the model will be tested on the holdout data from 2026.

## Data and universe

**Main data**

Initially I wanted to use the daily gold spot price as the dependent variable, but could not find a source for daily data that was not paywalled. Therefore, I use shares of SPDR Gold Shares (Yahoo Finance `GLD`) as a proxy for the spot price of gold. I will run the same analysis on iShares Gold Trust (Yahoo Finance `IAU`) to confirm any findings on `GLD` are not a fund artifact.

To check how closely these funds track gold spot log returns, I checked the log return of their monthly averages against the log return of spot monthly average, derived from the [World Bank Commodity Markets Pink sheet data](https://datahub.io/core/gold-prices) [7]. I find that the log returns of `GLD` monthly average is correlated with log returns of monthly spot at 0.99748, and the log return of `IAU` monthly average is correlated with log returns of monthly spot at 0.99755.

My universe nominally begins when the current trade-weighted dollar index begins, Jan 01 2006, and ends Jan 01 2026. Leaving out 2026 allow me to check my results against what has happened from 2026 onward. Note that I did not examine the holdout data until I had analyzed the main data and committed the results to github. The practical range is Jan 04 2006-Dec 31 2025 because not all indices were available on Jan 1-3 2006 or Jan 1 2026, and because I took differences in price which removed the first universally available value.

**Regressors**

| regressor | source and ticker | rationale | transform rule | recorded at |
| --- | --- | --- | --- | --- |
| 10 Year TIPS: The market yield on US Treasury Securities at 10 year constant maturity, inflation indexed. | FRED `DFII10` | Tracks real interest rates (and therefore cost of carry/opportunity cost of holding gold as an asset). I use two degrees of freedom (this and the breakeven rate, below) to separate the two components of nominal interest rates defined by the [Fisher relation](https://en.wikipedia.org/wiki/Fisher_equation). | interest rate, in %; difference | about 3:30pm, NYC |
| 10 Year breakeven: the breakeven inflation rate derived from 10 year securities | FRED `T10YIE` | Represents the expected inflation rates. Separately, since inflation is roughly the rate of change of prices, it tracks general economic uncertainty. | interest rate, in %; difference | about 3:30pm, NYC |
| The US dollar, trade weighted index | FRED `DTWEXBGS` | Represents the US dollar by a broad trade-weighted index (basically, a large geometric mean over exchange rates with the largest US trading partners). Known to be strongly tied to gold-- both historical reasons (gold standard) and because the gold spot price that I'm considering is in USD. So regressing on the dollar should help separate out exchange rate shifts in gold spot price. | price-like; difference of log | noon, NYC |
| Market volatility | FRED `VIXCLS` | Measures the market expectation of near-term volatility measured by stock index option prices. | rate-like, also looks centered around constant mean; difference | 4:15pm, NYC |
| S&P 500 | Yahoo Finance `^GSPC` | General market health indicator. Based on gold's known role as a safe-haven asset, I suspect this will be anti-correlated with gold spot price. | price-like; difference of log | 4pm, NYC |
| Geopolitical risk, specifically risk based on geopolitical acts (war declarations, terror attacks, etc). | [Caldara & Iacoviello](https://www.matteoiacoviello.com/gpr.htm) `GPRD_ACT` | Track uncertainty based on actual events in international relationship stability. | normalized to have average 100. this is zero on 14 days in my universe (the pre-registration says it never is), so a log difference would fail; difference | could be up to one day lag (depends on published news articles which may not post until the following day) |
| Geopolitical risk, specifically risk based on geopolitical threats (posturing, military buildups, etc). | [Caldara & Iacoviello](https://www.matteoiacoviello.com/gpr.htm) `GPRD_THREAT` | Track uncertainty based on unrealized events in international relationship stability. | normalized to have average 100. this can take the value zero but does not do so in my universe; difference | could be up to one day lag (depends on published news articles which may not post until the following day) |
| Oil | FRED `DCOILWTICO` | Le & Chang (2012) found that in the short term gold returns respond strongly to oil price shocks. | price-like. But there was a day where it went negative (4/20/2020), which would cause log difference to contaminate that day and those around it. Don't want to throw out this day since that was an interesting and turbulent time. Oil also stays centered around a consistent mean for the entire period of my universe; difference | ~2:30pm NYC |
| Copper futures | Yahoo Finance `HG=F` | Since copper is an industrial metal, this should track with the industrial demand component of gold, leaving only the currency/investment/commodity part to be accounted for. | price-like; difference of log | 1pm, NYC |

Table 1: Regressors, rationale, and data transform rules for the model.

**Data transformation rules**

For each regressor, I needed to make the choice between taking the difference of prices, or the difference of the log of prices (logarithmic return). The logarithmic return is standard so I prefer that if it makes sense. Also, for small changes, log returns closely approximate simple returns (fractional differences). However, logarithmic returns don't make sense for data that are, or behave like, rates (percentages or fractional quantities, where the built in normalization makes the ratio behave differently, eg an increase from 2% to 4% looks like doubling but is clearly not). In these cases I opted to take simple differences.

Data were combined with an inner join, dropping the days where any one regressor is not present, then I drop any resulting NaNs. This means weekends and most holidays are not accounted for in my data. All prices pulled from market data are the close price for that day. Initially I do not normalize my data, so the OLS coefficients are not directly comparable. I will run the analysis again on standardized data and report the resulting coefficients can be compared directly.

**Considered regressors**. I included all the regressors From Baur (2011)'s trimmed list, except the following which I explicitly excluded:

1. S&P GSCI as of 2025 this was composed of 7% gold. Baur used this as a regressor but the 7% gold weighting should produce inflated regression coefficients. Instead, I included `HG=F` to track copper, representing the industrial component of gold without the explicit direct dependance.
2. Dow Jones. Baur also regressed on this. I dropped the Dow in favor of the broader S&P 500 since the Dow is only ~30 companies which tend to be strongly correlated with each other.
3. US CPI. This tracks prices of consumer goods, and would have been nice to include, but is only available at monthly frequency.
4. US TBill 2nd market 6 month. Intentionally not included as I already use 10Y TIPS as general indicator of interest rates.
5. US Treasury constant 30 year. Intentionally not included as I already use 10Y TIPS as general indicator of interest rates.
6. A one day lag could be informative to account for momentum, or to separate timing effects (gold prices and various indices being posted at different times in the day) from actual dependence. I decided to exclude lags because it is likely a lagged regressor would be highly correlated with its current time counterpart, which could pose a problem with my choice of OLS as an estimator.

## Analysis of data

### Analysis types

Separating the analysis into different types is intended to protect the project from multiple testing.

- *Initial analysis*: I don't make any claims about the results of the regression directly-- this only produces processed information for further analysis.
- *Primary* means I present a hypothesis that is rejected or not based on standard significance threshold ($`\alpha=0.05`$).
- *Secondary* means I reduce the threshold by the number of tests in the secondary family; eg with five tests, the standard significance threshold would be reduced by five to $`1\%`$, $`\alpha=0.05/5`$. Any results from secondary analyses are supporting and carry reduced importance relative to the primary.
- *Exploratory* means I am not making any claim, but am still interested in the results, which may provide a clue to a future investigation.
- *Check* means I am making no claim, but the results of these tests serve as sanity checks on the validity of other parts of my analysis.

### Analysis plan

The pre-registered analysis plan was committed to github on October 13 2026 before any fitting was carried out. That plan and it's rationale is detailed below.

| tier | test | applied to | decision rule |
| --- | --- | --- | --- |
| Initial | OLS fits | Full sample and each of the four regimes | No claim; produces coefficients and residuals |
| Primary | Wald test of equal coefficients across regimes, χ² with 30 degrees of freedom | The four regime coefficient vectors, HAC covariance | Reject if p < 0.05 |
| Secondary | ARCH-LM, up to 5 lags and up to 20 lags | Full-sample residuals | Reject if p < 0.025, each |
| Exploratory | GARCH(1,1) persistence $`\alpha+\beta`$ ; Ljung–Box at lag 20 | Raw returns and full-sample residuals | No claim |
| Check | GARCH(1,1) $`\alpha+\beta`$ on the regime residuals stitched together; every test on `IAU` | As named | No claim; validates the rest |

Table 2: Overview of analysis plan laid out in the pre-registration.

**Initial analysis**

This project is based on a regression model, and building that model is the first step in my analysis. Specifically, I use ordinary least squares regression with heteroskedasticity and autocorrelation consistent (HAC, [Newey-West](https://en.wikipedia.org/wiki/Newey%E2%80%93West_estimator)) covariance on gold returns (for my sample size ~5000, I set the bandwidth $`9=\text{ceil}(5000^{1/4})`$), yielding coefficient vectors for each of the timespans below:

1. The entire universe: Jan 4, 2006-Dec 31, 2025.
2. Four regimes, separated by shifts in monetary policy
   1. Jan 1, 2006-Dec 16, 2008. Ends when the Fed cuts rates to zero lower bound.
   2. Dec 17, 2008-Feb 19, 2020 is post-Lehman and pre-COVID. Ends at pre-COVID equity peak.
   3. Feb 20, 2020-Mar 15, 2022. Active pandemic era; emergency monetary policies. Bounded on the right by the Fed raising rates above zero lower bound.
   4. Mar 16, 2022-Dec 31, 2025. Post pandemic era and interest rate hikes.

**Primary test**

I'm primarily interested in coefficient stability over different financial regimes. I picked the [Wald test](https://en.wikipedia.org/wiki/Wald_test) to check constraints on the true coefficients $`\beta_i`$, which OLS estimates as $`\hat\beta_i`$. Each regime has a 10 coefficient vector $`\beta_i`$, and the null hypothesis is that each coefficient individually is equal across all four regimes. I write these equalities as $`\beta_1 = \beta_2, \beta_2 = \beta_3, \beta_3 = \beta_4`$; there are $`3\times10=30`$ such constraints. The coefficients are combined in a $`40\times1`$ vector $`\theta=(\beta_1,\beta_2,\beta_3,\beta_4)^T`$, and the constraints are written with the $`30\times40`$ matrix $`R`$:

```math
R\theta=\begin{pmatrix} I_{10} & -I_{10} & 0 & 0 \\
0 & I_{10} & -I_{10} & 0 \\
0 & 0 & I_{10} & -I_{10}
\end{pmatrix}\begin{pmatrix}\beta_1 \\ \beta_2 \\ \beta_3 \\ \beta_4\end{pmatrix}=\vec0
```

where $`I_{10}`$ is the $`10\times10`$ identity matrix and $`\vec 0`$ is the $`30\times1`$ zero vector. I never observe $`\theta`$, only its estimate $`\hat\theta=(\hat\beta_1,\hat\beta_2,\hat\beta_3,\hat\beta_4)^T`$. All I need to compute the statistic $`W`$ are the estimated differences $`R\hat\theta`$, and their covariance matrix $`R\hat{V}R^T`$, where $`\hat V`$ is a block diagonal matrix of the $`\hat V_i`$ (the $`10\times10`$ HAC covariance matrices from each regime). It is block diagonal because the regimes share no days, so I treat their estimates as independent. Under the null hypothesis, $`W=(R\hat\theta)^T(R\hat{V}R^T)^{-1}(R\hat\theta)\sim\chi^2_{30}`$. The Wald test asks: when weighted by their covariances, how "far" are the differences $`\hat\beta_i-\hat\beta_j`$ from zero?

- Data: the coefficient vector from the OLS regression
- Estimator: Wald test with HAC (bandwidth = 9, as above). This is a joint test on all four of the periods above.
- Estimand: the true coefficient vectors $`\beta_1, \beta_2, \beta_3, \beta_4`$
- Null hypothesis: all four true coefficient vectors are equal simultaneously. In other words, my model coefficients are stable across all four regimes.
- Alternative hypothesis: the true coefficient vector differs in at least one regime.

**Secondary test**

I am wondering if my model accounts for all volatility clustering-- that is, after subtracting the influence of the regressors, how much detectable volatility clustering is intrinsic to gold returns themselves. This also serves as a check on the additional exploration below: if there is no autocorrelation, then any results from GARCH are based on noise and don't support actual volatility clustering.

- Estimator: [ARCH-LM](https://www.mathworks.com/help/econ/engles-arch-test.html) at $`q=5`$ (to check short-term clustering) and $`q=20`$ (set by the [typical](https://vlab.stern.nyu.edu/docs/volatility/GARCH) upper-end timescale of equity markets). I chose ARCH-LM because it tests for clustering without fitting a GARCH model first. In GARCH(1,1), no clustering means $`\alpha=0`$. The variance is then constant whatever $`\beta`$ is (since with $`\alpha=0`$ previous time variances collapse to constant), so $`\beta`$ can't be estimated and the usual tests on GARCH coefficients don't apply. ARCH-LM needs only the OLS residuals: it asks whether past squared residuals predict today's.
- Data: squared residuals from the full universe
- Estimand: Autocorrelation in squared residuals
- Null hypothesis: there is no autocorrelation (ARCH-LM coefficients at all lags are zero) in squared residuals at lags 5 and 20
- Alternative hypothesis: there is autocorrelation in the squared residuals at lags 5 and 20
- Significance threshold: Since I will have conducted two tests ($`q=5`$ and $`q=20`$), reduce the significance threshold to $`\alpha/2=0.025`$

**Exploratory**

1. **Additional exploration based on primary test** I strongly suspect that gold returns, like most financial data, are heteroskedastic. I'm interested in how much, if any, heteroskedasticity my residuals inherit from the raw return data.
   - Run GARCH(1,1) on raw full-universe gold returns themselves, as well as on the full-universe residuals
   - Report the sum of GARCH model coefficients $`(\alpha+\beta)`$ for both raw returns and for residuals, along with the standard error from the GARCH model.
   - Calculate the difference between $`(\alpha+\beta)`$ for the two GARCH models as a quantitative estimate of how much volatility clustering my residuals inherited from raw returns
2. **Investigate autocorrelations in residuals** By designating this investigation as exploratory, I mean that I will make no claim about the results and simply report them (to avoid multiple-testing-based dilution of my main result). Perhaps the results will inform a future study.
   - Estimator: Ljung-Box test at lag 20
   - Estimand: residuals from the full universe

**Check**

Connect the residuals from the separate subperiods into a single series that describes the entire 20 year span. Fit GARCH(1,1) to this composite residual and compare the resulting $`(\alpha+\beta)`$ to the one found from the residuals above.  If they are similar, that supports the interpretation of volatility being real volatility, rather than apparent volatility due to parameter drift over the different subperiods.

## Results

The results were committed to github (`RESULTS.md`) on October 30 2026. Errors in the analysis were caught and the final version was committed to github (`RESULTS_UPDATED.md`) on December 31, 2026.

**Initial Analysis**

I fit the `GLD` and `IAU` time series with the nine regressors plus a constant. The covariance type for the OLS fit was HAC (Newey-West) with bandwidth 9. For comparison I also tried covariance type HC3 to see if HAC was really needed, and therefore how much autocorrelations are a major issue for my data. This check was done on the full universe data. The HC3 fit coefficients came out exactly the same as those from HAC, while the standard errors changed by at most 22%.

(a)

![Figure 1a](figures/fig1a_returns_full.png)

(b)

![Figure 1b](figures/fig1b_returns_regimes.png)

(c)

![Figure 1c](figures/fig1c_squared_full.png)

(d)

![Figure 1d](figures/fig1d_squared_regimes.png)

Figure 1: (a)`GLD` log returns (blue), model residuals (orange) and price (black) for the full universe. (b) `GLD` log returns (blue), model residuals (orange) and price (black) for the four regimes (demarcated with vertical dashed gray lines). (c) Squared `GLD` log returns (blue), squared model residuals (orange) along with price (black) for the full universe as a proxy for volatility. (d) Squared `GLD` log returns (blue), squared model residuals (orange) along with price (black) for the four regimes (demarcated with vertical dashed gray lines).

**Check correlations**

The condition number of my OLS fit is $`2.1 \times10^4`$. This means that for a small change in a regressor there is a large change in the OLS coefficient. A possible cause is multicollinearity. A check of correlations showed strong negative correlation -0.82 between `VIXCLS` and `^GSPC`. This is expected since VIX tracks market fear which is strong when the S&P500 is suffering. This is on the border of potentially problematic (rule of thumb: |corr| >0.8 starts to be concerning); other correlations are at most 0.45 in magnitude and not of concern.

![Figure 2](figures/fig2_correlations.png)

Figure 2: Correlation matrix for the regressors in the model.

The variance inflation factor (VIF) for regressor $`j`$ measures how much variance of a regression coefficient increases in a multi-linear model where the regressors are somewhat correlated, compared to the variance of the model regressed only on $`x_j`$. This goes beyond what the correlation matrix can show us by taking account of the influence *all* correlations on $`x_j`$, rather than just pairwise correlations. The VIF $`\textrm{O}(1)`$ is ok, while $`\textrm{O}(10)`$ starts to become a problem. If VIF for any variable is greater than 10, that indicates a problem with multicollinearity in that variable. I saw that VIFs for VIX and S&P500 are about 3; all other VIFs are around 1. Since none of the VIFs are near 10, I decided against removing VIX or S&P500 from the model.

In the end, I found the large condition number resulted from variation of scale between different regressors. The condition number dropped from $`2.1 \times10^4`$ with raw regressors to $`3.8`$ with standardized regressors.

**Primary Analysis: coefficient equality across subperiods**

On inspection, the coefficients from the OLS regression above are not all constant over the four regimes, though many are within a 95% confidence interval of coefficients from adjacent periods.

![Figure 3](figures/fig3_coefficients.png)

Figure 3: Coefficients extracted from OLS fits. The four periods are demarcated by light gray vertical lines. The coefficients from the `GLD` fit are blue horizontal lines, coefficients from the `IAU` fit are red horizontal lines. Dashed black horizontal lines are coefficients from the full universe fit. 95% confidence intervals are shown as shaded light blue (red) regions for `GLD` (`IAU`), respectively.

| | 2006-2008 | 2008-2020 | 2020-2022 | 2022-2025 |
|:---|:---|:---|:---|:---|
| const | (5.15 +/- 4.35)e-04 | (2.30 +/- 1.68)e-04 | (1.80 +/- 3.38)e-04 | (9.48 +/- 2.60)e-04 |
| log_HG=F | (1.49 +/- 0.272)e-01 | (1.33 +/- 0.180)e-01 | (2.17 +/- 3.11)e-02 | (1.01 +/- 0.425)e-01 |
| log_^GSPC | (-2.98 +/- 10.5)e-02 | (-8.22 +/- 4.44)e-02 | (6.64 +/- 7.80)e-02 | (2.87 +/- 4.89)e-02 |
| log_DTWEXBGS | (-1.13 +/- 0.219)e+00 | (-6.42 +/- 0.885)e-01 | (-6.44 +/- 2.78)e-01 | (-7.45 +/- 1.56)e-01 |
| GPRD_ACT | (3.76 +/- 971)e-08 | (-4.01 +/- 2.94)e-06 | (1.08 +/- 1.10)e-05 | (3.71 +/- 4.74)e-06 |
| GPRD_THREAT | (-8.66 +/- 11.2)e-06 | (2.43 +/- 2.63)e-06 | (3.78 +/- 7.52)e-06 | (5.22 +/- 4.18)e-06 |
| DCOILWTICO | (2.43 +/- 0.443)e-03 | (9.97 +/- 2.02)e-04 | (-9.71 +/- 11.2)e-05 | (6.33 +/- 1.69)e-04 |
| VIXCLS | (-5.77 +/- 61.5)e-05 | (1.20 +/- 2.52)e-04 | (1.20 +/- 2.93)e-04 | (2.01 +/- 3.75)e-04 |
| DFII10 | (-7.75 +/- 10.5)e-03 | (-6.80 +/- 0.544)e-02 | (-8.65 +/- 1.59)e-02 | (-4.14 +/- 0.637)e-02 |
| T10YIE | (-8.40 +/- 1.84)e-02 | (-4.45 +/- 0.966)e-02 | (-4.29 +/- 15.0)e-03 | (-2.74 +/- 0.945)e-02 |

Table 3: OLS coefficients for `GLD`, unmodified regressors. The errors are one HAC standard error.

| | 2006-2008 | 2008-2020 | 2020-2022 | 2022-2025 |
|:---|:---|:---|:---|:---|
| const | (4.92 +/- 4.45)e-04 | (2.06 +/- 1.64)e-04 | (1.87 +/- 3.40)e-04 | (9.53 +/- 2.61)e-04 |
| log_HG=F | (2.69 +/- 0.490)e-03 | (2.39 +/- 0.324)e-03 | (3.91 +/- 5.60)e-04 | (1.82 +/- 0.766)e-03 |
| log_^GSPC | (-3.71 +/- 13.1)e-04 | (-1.02 +/- 0.552)e-03 | (8.26 +/- 9.71)e-04 | (3.58 +/- 6.09)e-04 |
| log_DTWEXBGS | (-3.93 +/- 0.766)e-03 | (-2.24 +/- 0.309)e-03 | (-2.25 +/- 0.970)e-03 | (-2.60 +/- 0.545)e-03 |
| GPRD_ACT | (2.05 +/- 531)e-06 | (-2.20 +/- 1.61)e-04 | (5.88 +/- 6.00)e-04 | (2.03 +/- 2.59)e-04 |
| GPRD_THREAT | (-4.99 +/- 6.47)e-04 | (1.40 +/- 1.51)e-04 | (2.18 +/- 4.34)e-04 | (3.01 +/- 2.41)e-04 |
| DCOILWTICO | (4.82 +/- 0.880)e-03 | (1.98 +/- 0.402)e-03 | (-1.93 +/- 2.23)e-04 | (1.26 +/- 0.335)e-03 |
| VIXCLS | (-1.13 +/- 12.1)e-04 | (2.36 +/- 4.95)e-04 | (2.35 +/- 5.76)e-04 | (3.95 +/- 7.36)e-04 |
| DFII10 | (-4.10 +/- 5.58)e-04 | (-3.60 +/- 0.288)e-03 | (-4.58 +/- 0.843)e-03 | (-2.19 +/- 0.337)e-03 |
| T10YIE | (-2.93 +/- 0.643)e-03 | (-1.55 +/- 0.337)e-03 | (-1.50 +/- 5.25)e-04 | (-9.56 +/- 3.30)e-04 |

Table 4: OLS coefficients for `GLD`, standardized regressors. The errors are one HAC standard error.

I conducted the Wald test on the data from the four subperiods. I find that the Wald statistic $`W=166.0`$ for`GLD`. The p-value (probability of observing a statistic at least 166 under a $`\chi^2_{30}`$ distribution) is $`9.0\times10^{-21}`$. I observe the same statistic and p-value when running the Wald test on standardized coefficients. Since the p-value is less than $`\alpha=0.05`$, I reject the null hypothesis that the coefficient vectors are constant across the financial subperiods I consider.

| | W | p-value | alpha | decision |
| --- | --- | --- | --- | --- |
| GLD, OLS | 166.0 | 9.0e-21 | 0.05 | reject null |
| IAU, OLS | 165.1 | 1.3e-20 | 0.05 | reject null |

Table 5: Results of the Wald test on `GLD` and `IAU`.

**Secondary analysis: volatility clustering/ARCH effects**

My estimand is the autocorrelation in the square of my residuals from the OLS regression. My test statistic is $`TR^2`$, where $`T`$ is the sample size. I ran two tests: up to lag $`q=5`$ and up to lag $`q=20`$.

| | TR^2 | p-value | alpha | decision |
| --- | --- | --- | --- | --- |
| GLD, OLS, q=5 | 281.378 | 1.01e-58 | 0.025 | reject null |
| GLD, OLS, q=20 | 429.927 | 1.24e-78 | 0.025 | reject null |
| IAU, OLS, q=5 | 268.548 | 5.74e-56 | 0.025 | reject null |
| IAU, OLS, q=20 | 436.636 | 4.96e-80 | 0.025 | reject null |

Table 6: Results of ARCH-LM on `GLD` and `IAU`. An earlier version of `RESULTS.md` ran this test on the fourth power of residuals by mistake; the `RESULTS_UPDATED.md` records the correction.

Since the p-value is less than $`\alpha=0.05/2`$ for both lags 5 and 20, I reject the null hypothesis of no autocorrelation in the squared residuals at lags 5 and 20 for both `GLD` and `IAU`.

**Exploratory analysis: conditional heteroskedasticity, GARCH(1,1)**

I'm hoping to find out how much heteroskedasticity my residuals inherit from the returns themselves. As a proxy for inheritance, I compute the coefficient sum  $`(\alpha+\beta)`$ that result from running GARCH(1,1) on returns, and also on residuals (the full universe residuals). If $`(\alpha+\beta)`$ is very different for returns vs full universe residuals, that suggests most of the conditional heteroskedasticity is accounted for by the model.

| Fit | mu (%) | omega (%^2) | alpha[1] | beta[1] |
| --- | --- | --- | --- | --- |
| GLD, full universe returns res_fullrets | (2.75 +/- 1.40)e-2 | (1.56 +/- 0.61)e-2 | (5.99 +/- 1.42)e-2 | (9.28 +/- 0.17)e-1 |
| IAU, full universe returns res_fullrets_IAU | (2.84 +/- 1.40)e-2 | (1.55 +/- 0.61)e-2 | (6.04 +/- 1.44)e-2 | (9.28 +/- 0.17)e-1 |
| GLD, full universe residuals res_fullresids | (-1.65 +/- 1.15)e-2 | (1.33 +/- 0.54)e-2 | (8.70 +/- 2.18)e-2 | (9.03 +/- 0.23)e-1 |
| IAU, full universe residuals res_fullresids_IAU | (-1.58 +/- 1.15)e-2 | (1.29 +/- 0.53)e-2 | (8.46 +/- 2.16)e-2 | (9.06 +/- 0.23)e-1 |
| GLD, combined regimes residuals res_stitchresids | (-1.51 +/- 1.14)e-2 | (1.14 +/- 0.53)e-2 | (7.80 +/- 2.20)e-2 | (9.13 +/- 0.24)e-1 |
| IAU, combined regimes residuals res_stitchresids_IAU | (-1.42 +/- 1.14)e-2 | (1.12 +/- 0.52)e-2 | (7.70 +/- 2.20)e-2 | (9.14 +/- 0.24)e-1 |

Table 7: Results from GARCH(1,1) on `GLD` and `IAU`. An earlier version of `RESULTS.md` had a mistake in the table for the combined regimes residuals; the `RESULTS_UPDATED.md` change log records the correction.

Since $`\alpha`$ and $`\beta`$ are negatively correlated, I compute the error for the sum as $`\sqrt{\text{Var}[\alpha]+\text{Var}[\beta]+2 \text{Cov}[\alpha,\beta]}`$. I find that  $`(\alpha+\beta)_{\text{returns}}=0.988\pm0.005`$ and $`(\alpha+\beta)_{\text{full resid.}}=0.990\pm0.006`$. The sums are the same within error, suggesting that not all of the conditional heteroskedasticity is accounted for by the model.

For the check,  $`(\alpha+\beta)_{\text{stitch resid.}}=0.991\pm0.006`$. This matches $`(\alpha+\beta)_{\text{full resid.}}=0.990\pm0.006`$ within error.

**Exploratory analysis: Autocorrelations (Ljung-Box)**

To test for the presence of autocorrelations in the residuals, I conduct a Ljung-Box test on `GLD` full universe residuals out to lag 20. I observe that at lag 20 $`Q=42.6`$ with p-value $`0.0023`$; generally, the p-value is low (mean 0.002, max 0.006) for every lag from lag 1 to lag 20. If I were making a claim here I would reject the Ljung-Box null hypothesis of no serial autocorrelations in the `GLD` full universe residuals from lag 1 out to lag 20.

| lag | lb_stat | lb_pvalue |
| --- | ---: | ---: |
| 1 | 13.0154 | 0.000308941 |
| 2 | 13.4491 | 0.00120108 |
| 3 | 14.2594 | 0.00257254 |
| 4 | 14.5475 | 0.0057379 |
| 5 | 20.9913 | 0.000813149 |
| 6 | 21.1139 | 0.00175014 |
| 7 | 21.3665 | 0.00326398 |
| 8 | 22.156 | 0.00463499 |
| 9 | 23.059 | 0.00606525 |
| 10 | 27.7898 | 0.0019505 |
| 11 | 29.7379 | 0.00174183 |
| 12 | 33.888 | 0.000702524 |
| 13 | 34.3878 | 0.0010506 |
| 14 | 34.5578 | 0.00170838 |
| 15 | 37.0952 | 0.00122562 |
| 16 | 37.7338 | 0.00165129 |
| 17 | 37.7458 | 0.00266329 |
| 18 | 38.8825 | 0.002955 |
| 19 | 38.9732 | 0.00445252 |
| 20 | 42.6411 | 0.00227961 |

Table 8: Ljung-Box test statistics on `GLD` from lag 1 to lag 20.

**Holdout data**

Here, I attempt to predict gold returns from the holdout period. Given the finding of regime dependence, the natural set of coefficients to use are from the most recent 2022-2025 regime. I applied these to regressors from the holdout data (1/1/2026-12/1/2026). Since this is an out of sample prediction, I don't expect the endpoints of the prediction and the actual data to meet.

The variance of actual returns is about 25 times that of the predictions. Some gap is expected, since in sample the ratio would be $`1/R^2\approx3.7`$, but gold's daily volatility nearly doubled in 2026 while the predictions varied less than in sample. The model gets the trend wrong over the year: it predicted gold would increase over the 11-month holdout, but the actual price appears to have approximately the opposite slope. The unexplained gold price rally in the 2022-2025 regime could have been absorbed in the constant term, and the effect of this constant term is to continue the climb after it stopped. Finally, gold price dropped by $`10\%`$ on Jan. 30 2026. This was the day Trump named Kevin Warsh as his pick for the next Fed chair [8].

![Figure 4](figures/fig4_holdout.png)

Figure 4: prediction of the holdout timeframe (using 2022-2025 coefficients) compared with actual data. Top panel: the predicted log returns (orange) is compared with holdout `GLD` log returns (blue). Bottom panel: predicted price (orange) compared with the actual price (blue). Trump's nomination of Kevin Warsh as the Fed chair is marked with a vertical dashed black line.

## Exploration beyond pre-registration

**Notes for future projects**

Coefficients are not all equal over all periods. However it is clear that some of the coefficients don't change within fit uncertainty, and the result of overall coefficient inequality is driven by a few which do change. It would be interesting to break down the test further to be able to say with confidence that some coefficients are fixed.

Averaged demand for gold from central banks has increased threefold since the last decade [9]. This seems likely as a driver of the large increase in recent gold spot price. Daily data for gold purchases by banks, if it exists, would be a useful regressor for a future extension of this work.

## Discussion

From the primary analysis, I conclude that not all of the coefficients are stable in time. Many coefficients were within $`95\%`$ confidence interval of each other, with the exception of interest (`DFII10`), inflation (`T10YIE`), and the other commodities (`HG=F` and `DCOILWTICO`).

From the secondary analysis, I reject the null hypothesis of no serial autocorrelation in squared residuals of `GLD` and `IAU` at lags 5 and 20. This suggests that volatility clustering is not accounted for by my regressive model, and continues in the residuals either through an unaccounted-for variable, or it is an intrinsic property of the gold spot price itself. The latter seems reasonable because gold trading is triggered by news and observation of other trades, and both those things tend to arrive in bursts rather than uniformly in time.

From the exploratory GARCH model, I found the persistence (coefficient sum) was the same within error for full-universe returns and residuals. This suggests that volatility is not completely accounted for by the model. The model also serves as a robustness check:  $`(\alpha+\beta)_{\text{stitch resid.}}=0.991\pm0.006`$-- this matches $`(\alpha+\beta)_{\text{full resid.}}=0.990\pm0.006`$ within error which is evidence that the volatility I detect in the residuals is real and not an artifact of coefficients drifting between regimes.

Refitting without the day where oil went negative (4/20/2020) changed the coefficient for oil in 2020-2022 from negative to positive, and by a factor of two in magnitude; `HG=F` and `T10YIE` changed by a factor of two (within standard error), while the rest of the coefficients changed only slightly. Refitting without 4/20/2020 did not change either of the primary or secondary conclusions (Wald statistic 166 $`\rightarrow`$ 145, Wald p-value 8.9e-21 $`\rightarrow`$ 4.8e-17, ARCH-LM statistic 281 $`\rightarrow`$ 287 (lag 5) 430 $`\rightarrow`$ 425 (lag 20), ARCH-LM p-value 1e-58 $`\rightarrow`$ 5e-60 (lag 5), 1e-78 $`\rightarrow`$ 2e-77 (lag 20)).

| | 2020-2022 | 2020-2022 (sans 4/20/2020) | 2020-2022 (standardized) | 2020-2022 (sans 4/20/2020, standardized) |
| :--- | :--- | :--- | :--- | :--- |
| const | (1.80 +/- 3.38)e-04 | (1.74 +/- 3.39)e-04 | (1.87 +/- 3.40)e-04 | (1.77 +/- 3.41)e-04 |
| log_HG=F | (2.17 +/- 3.11)e-02 | (1.05 +/- 3.00)e-02 | (3.91 +/- 5.60)e-04 | (1.89 +/- 5.41)e-04 |
| log_^GSPC | (6.64 +/- 7.80)e-02 | (6.43 +/- 8.19)e-02 | (8.26 +/- 9.71)e-04 | (8.00 +/- 10.2)e-04 |
| log_DTWEXBGS | (-6.44 +/- 2.78)e-01 | (-6.57 +/- 2.73)e-01 | (-2.25 +/- 0.970)e-03 | (-2.29 +/- 0.953)e-03 |
| GPRD_ACT | (1.08 +/- 1.10)e-05 | (1.06 +/- 1.09)e-05 | (5.88 +/- 6.00)e-04 | (5.80 +/- 5.93)e-04 |
| GPRD_THREAT | (3.78 +/- 7.52)e-06 | (3.63 +/- 7.62)e-06 | (2.18 +/- 4.34)e-04 | (2.09 +/- 4.39)e-04 |
| DCOILWTICO | (-9.71 +/- 11.2)e-05 | (2.13 +/- 3.29)e-04 | (-1.93 +/- 2.23)e-04 | (3.64 +/- 5.60)e-04 |
| VIXCLS | (1.20 +/- 2.93)e-04 | (1.31 +/- 3.09)e-04 | (2.35 +/- 5.76)e-04 | (2.56 +/- 6.06)e-04 |
| DFII10 | (-8.65 +/- 1.59)e-02 | (-8.69 +/- 1.58)e-02 | (-4.58 +/- 0.843)e-03 | (-4.60 +/- 0.836)e-03 |
| T10YIE | (-4.29 +/- 15.0)e-03 | (-7.44 +/- 15.0)e-03 | (-1.50 +/- 5.25)e-04 | (-2.59 +/- 5.23)e-04 |

Table 9: OLS coefficients for `GLD` with and without 4/20/2020.

## Limitations to disclose

**Sampling timing.** The regressors are sampled at different times of day: the dollar index at noon ET, copper futures at their 1:00 p.m. settlement, WTI oil around 2:30 p.m., Treasury yields at about 3:30 p.m., GLD and the S&P 500 at 4:00 p.m., and VIX at 4:15 p.m. The geopolitical indices count articles by publication date, so they lag events by about a day. Mismatched timing acts like measurement error and biases the affected coefficients toward zero.

**Noon dollar timing and GPR lag**. The daily dollar data `DTWEXBGS` is recorded at noon, four hours before the close data for `GLD`. This adds noise that pulls the dollar coefficient towards zero. Since `GPRD_ACT` and `GPRD_THREAT` indices are derived from news articles which frequently post the day after an event, there is a day lag in those data relative to `GLD`. This also introduces noise that pulls both GPRD coefficients toward zero.

**Copper roll jumps**. Copper (`HG=F`) is a chain of nearby futures contracts, recorded at the 1:00 p.m. New York settlement, three hours before `GLD`'s close. I did not adjust for switches between contracts, so some returns include the small gap between two contract prices. Both add noise that pulls the copper coefficient toward zero.

**ETFs as proxies**. Ideally, this project would have used the actual spot price of gold; this was not available at daily frequency. I used `GLD` as a proxy (with `IAU` as a check against fund artifacts) with the monthly average of `GLD` correlated with monthly spot price at 0.99748 (0.99755 for `IAU`). This correlation difference of about 0.25% is small but nonzero, and correlation of an average, while somewhat reassuring, does not completely ensure correlation of the daily data.

## Conclusion

I built a model of daily gold returns from nine macro and market variables: real interest rates, inflation expectations, the dollar, stocks, volatility, oil, copper and geopolitical risk, over twenty years. Then I asked how it breaks down.

Before fitting any of the data, I pre-registered the analysis: which tests, at what significance levels, and which results would count as claims. I committed that plan to GitHub with a timestamp, and held out 2026 for an out-of-sample check.

I asked two questions. First, does the model have a shelf life? I split the sample into four monetary-policy regimes, fixed in advance, and tested whether the coefficients are the same in all four. They aren’t; the test rejects decisively. The clearest shift is in real interest rates: gold barely responded to them before 2009, responded strongly from 2009 to 2022, and about half as strongly since.

Second, does the model absorb gold’s volatility clustering, the way calm and turbulent periods bunch together? It doesn’t. The regressors explain about a quarter of the variation in gold’s daily returns, but none of the clustering. The residuals are just as persistent as gold itself, and most of that persistence remains after accounting for the regime shifts. So it’s either intrinsic to gold or driven by something these variables don’t capture.

The most recent coefficients applied to the holdout data do a poor job of predicting the returns. In particular, the model gets the direction of the trend wrong. This is likely due to the unusually large gold price run-up in the 2022-2025 regime, which was carried through to the holdout prediction by the constant term, but actually ended in January 2026.

So a fixed-coefficient model of gold has a shelf life, with coefficients shifting between regimes separated by changes in monetary policy, and gold’s volatility has a memory these explanatory variables don’t explain.

## Sources

[1] Baur, D. G., & Lucey, B. M. (2010). Is gold a hedge or a safe haven? An analysis of stocks, bonds and gold. _Financial review_, _45_(2), 217-229.

[2] Baur, D. G. (2011). Explanatory mining for gold: Contrasting evidence from simple and multiple regressions. _Resources Policy_, _36_(3), 265-275.

[3] Le, T. H., & Chang, Y. (2012). Oil price shocks and gold returns. _Économie internationale_, _131_(3), 71-103.

[4] Baur, D. G., & Smales, L. A. (2020). Hedging geopolitical risk with precious metals. _Journal of Banking & Finance_, _117_, 105823.

[5] Beckmann, J., Berger, T., & Czudaj, R. (2019). Gold price dynamics and the role of uncertainty. _Quantitative Finance_, _19_(4), 663-681.

[6] Iacoviello, M. (2026, October). Geopolitical Risk (GPR) index. https://www.matteoiacoviello.com/gpr.htm

[7] World Bank Commodity Markets Pink sheet data (2026, October) https://datahub.io/core/gold-prices

[8] PBS (2026, January) [(https://www.pbs.org/newshour/economy/trump-names-kevin-warsh-former-federal-reserve-official-as-next-fed-chair-to-replace-powell)](https://www.pbs.org/newshour/economy/trump-names-kevin-warsh-former-federal-reserve-official-as-next-fed-chair-to-replace-powell)

[9] Peytavin, L and Toschi, M. P. JP Morgan asset management: Understanding gold and its role in a portfolio (2026, February). https://am.jpmorgan.com/se/en/asset-management/per/insights/market-insights/market-updates/on-the-minds-of-investors/understanding-gold-in-portfolio/
