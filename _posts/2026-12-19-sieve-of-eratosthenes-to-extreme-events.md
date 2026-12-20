---
title: "From Eratosthenes' sieve to extreme events"
description: "An exploratory study. Instead of predicting tomorrow's price, measure three things: the corridor a crash passes through, a calibrated probability of tipping into one, and an honest 30-day risk band. Tested out of sample on the NASDAQ, four other assets, the French power grid and El Niño."
date: 2026-12-19 09:00:00
kind: exploration
affiliation: inria
tags: [quant, extreme-value-statistics, statistics, time-series, finance, physics]
math: true
featured: true
image:
  src: "/assets/posts/quant-extremes/nasdaq.png"
---

In October 2021 the NASDAQ fell 7% below its one-year high and then recovered.
In January 2022 it slid again and did not recover. The index reached the
official bear-market line of $$-20\%$$ on 7 March. A risk manager watching the
second slide had to decide whether to hedge, and the price chart did not
separate it from the first.

The usual way to make that decision is to forecast where the index goes next.
That forecast looks like the safe choice, because it answers the question that
was asked. But a deterministic signal about tomorrow's direction is worth money
on a liquid market, so it is traded until it stops working. The question *where
will the price be* puts the risk manager in a race against noise and against
everyone else running the same race.

Held-out accuracy does not rescue the forecast either. It measures how often the
model is right on ordinary days, and there are thousands of those. The decision
that matters is taken on the handful of days when the index is already sliding.

This study replaces the direction question with three questions that are not
directional bets. The first asks what corridor a crash travels when it happens.
The second turns today's position into a probability of reaching the crash
before returning to calm. The third draws a 30-day band around the state, and
that band is only worth having if its coverage is honest.

The three questions separate the two slides. In October 2021 the probability of
tipping stood at $$q \approx 10\%$$ and the band stayed well below the
bear-market line. In January 2022 the same quantity reached $$q > 55\%$$, five
weeks before the index crossed $$-20\%$$.

**Scope.** This is a side investigation, run outside the thesis and carried far
enough to be judged. Everything below is checked numerically and out of sample,
except where a line says otherwise. Nothing here is proved. One of the four
objects is not the object the theory names, and
[its own section](#where-the-implementation-leaves-the-theory) sets out that gap.

## Three questions instead of one

A directional signal is arbitraged away. A structural one need not be, so all
three questions are posed about the shape of the state space rather than about
tomorrow's move.

1. **Geography.** When a crash does happen, what corridor does it come through?
2. **Position.** Given today's state, what is the probability of reaching the
   crash before returning to calm?
3. **Bounds.** What band contains the next 30 days, and is that band honest?

The first question is computed once, offline, because it summarises episodes
that have already finished. The second and third are read live. None of the
three predicts a direction, which is what lets them survive the arbitrage
argument. That still leaves open why any of them should be computable.

## A sieve on paths

The three questions are answerable because the set of ways a system can reach an
extreme is far smaller than the set of ways it can move.

Eratosthenes does not guess which numbers are prime. He eliminates everything
that violates a simple rule, and whatever survives is the answer. Large
deviation theory does the same to trajectories. The probability of a path
$$\varphi$$ decays exponentially in a cost called its **action** $$S[\varphi]$$,
for a diffusion with small noise:

$$\mathbb{P}[\varphi] \asymp e^{-S[\varphi]/\varepsilon}$$

The exponential is the sieve. It crushes almost every conceivable path to the
extreme. What survives is a narrow corridor called the **instanton**
$$\varphi^\star$$, the cheapest way for the system to get there.

| Arithmetic | Large deviations | What it does here |
|---|---|---|
| The sieve | The action $$S[\varphi]$$ | Removes futures incompatible with the measured dynamics |
| The integer $$N$$ | The extreme threshold $$N$$ | The rare macroscopic event (a $$-20\%$$ drawdown) |
| Unique factorisation | The instanton $$\varphi^\star$$ | The corridor an extreme passes through *when* it happens |
| The primes | Measured invariants $$F$$, $$\sigma$$, $$\xi$$ | The grammar the system does not durably leave |

Three limits bound the analogy, and they matter more than the analogy itself.
The sieve is probabilistic rather than binary, so an outside shock can
short-circuit the usual milestones. Being on the corridor does not mean
arriving, because noise pulls the system back to calm far more often than not.
Market laws are also partly non-stationary and reflexive, so anything
deterministic about tomorrow would be destroyed by arbitrage.

The sieve picture turns each of the three questions into a specific
mathematical object.

## The four objects

Everything rests on a one-dimensional stochastic model for a state $$x$$. A
drift $$F$$ carries the state, a state-dependent volatility $$\sigma$$ scales the
shocks $$\eta_t$$, and the tails of those shocks are fitted rather than assumed
Gaussian:

$$x_{t+\Delta t} = x_t + F(x_t)\,\Delta t + \sigma(x_t)\sqrt{\Delta t}\;\eta_t$$

The geography question becomes a minimisation. The action charges a path for
every unit by which it departs from the drift, measured in units of the local
noise. Fighting the drift is expensive and drifting is free. The instanton is
the path that pays the least:

$$S[\varphi] = \frac{1}{2}\int_0^T \frac{\big(\dot\varphi(s) - F(\varphi(s))\big)^2}{\sigma(\varphi(s))^2}\,ds,
\qquad \varphi^\star = \arg\min_{\varphi(0)=0,\;\varphi(T)=N} S[\varphi]$$

The position question becomes the **committor**. It is the probability of
reaching the extreme $$N$$ before returning to the calm state $$0$$:

$$q(x) = \mathbb{P}\big(\tau_N < \tau_0 \,\big|\, x_0 = x\big)$$

The committor is not a forecast of *when* the extreme arrives. It states which
basin wins from here, and that is why it can be calibrated without anyone having
to name a date.

The bounds question becomes a set of conditional quantiles at horizon $$h$$. The
three quantiles together form the **cone**:

$$Q_\alpha(t, h \mid x_t) = \inf\{\,y : \mathbb{P}(x_{t+h} \le y \mid x_t) \ge \alpha\,\},
\qquad \alpha \in \{0.05,\, 0.50,\, 0.95\}$$

### A closed form for the toy case

The right answer can be written down in one case, and it is worth having that
case before anything is estimated from data.

Take an overdamped particle $$dX = -V'(X)\,dt + \sigma\,dW$$ with constant
$$\sigma$$. The committor solves the backward Kolmogorov equation
$$-V'q' + \tfrac{\sigma^2}{2}q'' = 0$$ with $$q(0)=0$$ and $$q(N)=1$$, and that
equation integrates to

$$q(x) = \frac{\displaystyle\int_0^x e^{2V(u)/\sigma^2}\,du}{\displaystyle\int_0^N e^{2V(u)/\sigma^2}\,du}$$

*Why:* the equation is first order in $$q'$$, so $$q' \propto e^{2V/\sigma^2}$$,
and the two boundary conditions fix the constant. The integrand is sharply
peaked at the top of the barrier. Almost all of the probability mass of crossing
is therefore decided in a narrow band around the pass.

This closed form exists only because the toy system is one-dimensional with
constant noise. Real data has no such form, so the committor has to be estimated
by simulation. That estimation deserves as much scrutiny as the theory.

## How each object is estimated

Every object above has to be replaced by something computable from a finite
record. This section decides whether the framework is honest.

**The state.** For an index, the state is the log-drawdown against a rolling
one-year maximum:

$$z_t = -100\log\!\left(\frac{P_t}{\max_{s \in [t-252,\,t]} P_s}\right)$$

Calm is $$z$$ at a 2% drawdown. Extreme is 20%, the official bear-market line,
capped at 38%. The one-step target is the negative log return
$$y_t = -100\log(P_{t+1}/P_t)$$, so "up" means "loss" throughout.

**Drift and volatility.** $$F$$ and $$\sigma$$ are the first two conditional
moments of the one-step move, so they can be read off the record directly. A
Kramers–Moyal estimate computes them on a grid, smoothed by a Gaussian kernel of
bandwidth 2.5 and shrunk toward the global values with a pseudo-count
$$\kappa = 30$$:

$$F(z) = \frac{\sum_t w_t(z)\,y_t + \kappa\,\bar y}{\sum_t w_t(z) + \kappa},
\qquad w_t(z) = \exp\!\left[-\tfrac{1}{2}\Big(\tfrac{z_t - z}{2.5}\Big)^{\!2}\right]$$

The same expression gives $$\sigma^2$$, with $$(y_t - F)^2$$ in place of
$$y_t$$. The shrinkage keeps the deep-drawdown end of the grid from being fitted
to three points, and very few days have ever been observed there.

**Tails.** The whole exercise is about the rare end of the distribution, so the
shock law cannot be assumed Gaussian. Residuals are standardised as
$$\eta_t = (y_t - F(z_t))/\sigma(z_t)$$. A generalised Pareto distribution is
fitted to each tail of $$\eta$$ beyond its 5% and 95% quantiles, and the
empirical body is kept in between. The fit uses probability-weighted moments,
with $$\alpha_0 = \mathbb{E}[X]$$ and $$\alpha_1 = \mathbb{E}[X(1-F(X))]$$:

$$\xi = 2 - \frac{\alpha_0}{\alpha_0 - 2\alpha_1},
\qquad \beta = \frac{2\,\alpha_0\,\alpha_1}{\alpha_0 - 2\alpha_1}$$

Simulated shocks are then drawn from this spliced law rather than from a normal.

**The committor and the cone.** Neither has a closed form on real data, so both
are Monte Carlo. The committor runs 1000 paths of 320 steps from each point of a
grid between calm and extreme, and $$q$$ is the fraction that hit the extreme
first among the paths that hit either. The cone runs 400 forward paths of 30
trading days from today's state and reads the 5/50/95 quantiles.

### Where the implementation leaves the theory

Two gaps separate what the code computes from what the previous section defined.
Both are stated plainly, because they bound what every result below can mean.

**The instanton is not computed by minimising the action.** What is computed is
the empirical median corridor of past episodes. The procedure takes every
historical approach to the threshold, aligns them on the crossing date, and
reads the median and the interquartile band over the 90 trading days before. The
two coincide in the small-noise limit, because the conditioned paths concentrate
on $$\varphi^\star$$. Market noise is not small. The red corridor in the figures
is therefore a conditioned empirical median rather than a variational minimiser,
and the action functional is motivation rather than computation. *Status: the
distinction is stated, the size of the gap is not measured.*

**The committor is Monte Carlo rather than a solved boundary-value problem.**
Simulation is adequate in one dimension, although it is the step that would not
scale.

The first question is now whether the machinery recovers an answer that is
already known.

## Experiment 0: a case where the answer is known

The estimator has to be checked against a case where the truth can be written
down. Without that check, an error in the simulation and an error in the model
cannot be told apart.

A double well supplies the case. The potential $$V(x) = \tfrac{1}{2}x^2 -
\tfrac{1}{3}x^3$$ gives $$F(x) = -V'(x) = x(x-1)$$, which has a stable valley at
$$x=0$$, a pass at $$x=1$$ and a runaway beyond it. The extreme sits at $$N=2$$
and $$\sigma = 0.33$$. The closed form derived above is the oracle. A correct
estimator should match it at every starting point to within sampling error, and
a mismatch that grows with $$x$$ would indicate a biased simulation.

| Start $$x$$ | Monte Carlo (2000 paths) | Closed form | $$\lvert\Delta\rvert$$ |
|---|---|---|---|
| 0.50 | 0.074 | 0.075 | 0.000 |
| 0.80 | 0.287 | 0.286 | 0.001 |
| 1.00 | 0.564 | 0.575 | 0.011 |
| 1.20 | 0.854 | 0.857 | 0.004 |

*Checked numerically, reproduced for this post.* The estimator is unbiased to
within sampling error wherever the oracle exists. The largest deviation is 0.011
at $$x = 1.00$$, which is where the committor is steepest and sampling noise is
therefore largest.

One detail is worth carrying forward. The $$q = \tfrac12$$ level sits at
$$x = 0.953$$, not at the saddle $$x = 1$$ of the potential. The isocommittor
and the barrier top coincide only in the zero-noise limit. The pass is defined
by $$q$$ and not by the shape of $$V$$, which matters because real data has no
$$V$$ to look at.

<figure>
  <a href="/assets/posts/quant-extremes/toy-cones.png"><img src="/assets/posts/quant-extremes/toy-cones.png" alt="Three panels showing the forward quantile cone of the toy double-well model in the calm valley, at a false alarm, and past the pass"></a>
  <figcaption><strong>The toy double well, read at three positions.</strong> The same 5–95% cone in the calm valley, at mid-slope and past the pass, with the committor printed above each panel. <a href="/assets/posts/quant-extremes/toy-cones.png">Open full size.</a></figcaption>
</figure>

The three panels show what the cone is supposed to do before any real data is
involved. In the calm valley $$q = 0.7\%$$ and the cone is flat and symmetric.
At mid-slope $$q = 44\%$$ and the cone splits: the median still falls back, but
the upper 5% edge has already left the frame. Past the pass $$q = 78\%$$ and the
median itself goes to the extreme. The shape of the cone carries the
information, not its width, and that property has to survive contact with a real
record.

## Experiment 1: the NASDAQ, 1985–2026

The oracle check settles that the simulation is sound. It says nothing about a
system whose drift and volatility were themselves estimated. The
question is now whether the committor is calibrated on days the model never saw.

A strict temporal split answers it, because any leakage between the fit and the
evaluation would let the model learn the crashes it is being scored on. The
model is trained on 1985–2016 (8 067 days) for $$F$$, $$\sigma$$, the tails, the
corridor and the committor. Testing runs on 2017–2026 (2 501 days), a window
containing four bear markets the model never saw: December 2018, March 2020,
March 2022 and April 2025. A calibrated committor should show a Brier score
below the base rate and a coverage close to the nominal level. A model that
merely ranks days would show a high AUC with no Brier gain.

<figure>
  <a href="/assets/posts/quant-extremes/nasdaq.png"><img src="/assets/posts/quant-extremes/nasdaq.png" alt="Three panels: the historical instanton corridor with four unseen bear markets, the out-of-sample committor calibration curve, and the 2021-2022 cycle with two forward cones"></a>
  <figcaption><strong>NASDAQ, trained 1985–2016 and tested 2017–2026.</strong> Left, the corridor with the four unseen bear markets, of which COVID is the one that jumps it. Right, the out-of-sample calibration curve. Below, the October 2021 false alarm and the January 2022 tipping point, five weeks before the official line. <a href="/assets/posts/quant-extremes/nasdaq.png">Open full size.</a></figcaption>
</figure>

The committor reduces the Brier score by **+36%** against the base rate on
$$n = 1123$$ evaluated days, at an AUC of 0.90. The 30-day $$[5\%,95\%]$$ cone
covers **89.7%** against a target of 90%, and scores 19.89 on Winkler against
20.19 for the naive model.

| Quantity | Value | Reference |
|---|---|---|
| Committor Brier gain vs. base rate | **+36%** | AUC = 0.90 |
| Crash-tail shape $$\xi_+$$ | **+0.14** | fits historical crashes to $$7\sigma$$ |
| 30-day $$[5\%,95\%]$$ cone coverage | **89.7%** | target 90% |
| Winkler score (lower is better) | **19.89** | 20.19 for the naive model |
| Tipping pass ($$q = 50\%$$) | **15.1%** drawdown | — |

Three consequences of those numbers matter more than the numbers.

**The boundary between endogenous and exogenous crashes becomes visible.** The
three gradual bear markets of December 2018, March 2022 and April 2025 climb
inside the historical corridor over 30 to 60 days. COVID in March 2020 behaves
differently. It sits flat at $$q \approx 0$$ until roughly 15 days out, then
goes vertical and leaves the corridor entirely. The method does not predict the
second kind, and it says so rather than failing silently. That is a usable
distinction, and it argues for holding structural hedges against exogenous
shocks separately, because this indicator will never see them coming.

**The false alarm and the real one separate on the same scale.** The drawdown
reached 7% in October 2021, with $$q \approx 10\%$$, and the cone stayed well
below the line. In January 2022 the same quantity reached $$q > 55\%$$, five
weeks before the official $$-20\%$$ on 7 March 2022. This is the opening case,
and it is the one place where the three questions answer what the price chart
could not.

**Fitting the tails is what makes the cone honest.** A first pass using Gaussian
shocks was pierced above $$Q_{95}$$ on **9.1%** of days against a 5% target,
which is worse than a constant-volatility naive model at 5.9%. The cone is
therefore confidently wrong in exactly the region it exists for, once the tail
is left unfitted. This comparison rests on a single test window, so it indicates
the effect rather than establishing it.

A separate ablation on the same window compared four variants at $$H = 30$$
days. It ranked `1D log-drawdown + EVT` first on Winkler (19.54), ahead of
`1D + Gaussian` (19.68), `2D GJR-GARCH + EVT` (19.79) and naive (20.07). *Those
numbers come from a run that used a different configuration from the headline
figure above, so the two sets should not be mixed.*

Calibration on one index over one decade leaves open whether the result is a
property of the method or of the NASDAQ.

## Experiment 2: four more assets, and re-estimation

Five asset classes test whether the committor is reading something general.
Repeated refits test the assumption that a drifting system should be retracked.

<figure>
  <a href="/assets/posts/quant-extremes/multiasset.png"><img src="/assets/posts/quant-extremes/multiasset.png" alt="Four panels: NASDAQ walk-forward drift in volatility and tail index, the panic effect across five assets, EVT tail indices, and out-of-sample gains per asset"></a>
  <figcaption><strong>Five asset classes and the walk-forward test.</strong> Panels labelled in French. Top left, the measured dynamics drift over the test window, while the inset shows the static model still winning. <a href="/assets/posts/quant-extremes/multiasset.png">Open full size.</a></figcaption>
</figure>

**Re-estimating the model makes it worse.** The measured dynamics visibly drift,
so the natural correction is to refit them as the window advances. The
pre-registered expectation was that a refitted model would beat a static one.
Three variants were compared on NASDAQ over the 2021–2026 test window, with the
static model trained once on 1985–2020.

| Variant | Winkler | $$>Q_{95}$$ (target 5%) |
|---|---|---|
| Naive | 20.20 | 4.8% |
| **Static (trained once, 1985–2020)** | **18.83** | 6.5% |
| Expanding window, re-fit yearly | 18.93 | 6.5% |
| Rolling 10 years, re-fit yearly | 19.41 | 6.1% |

The drift is real. Calm volatility rises from 0.83 to 0.90 %/day between 2021
and 2026, and the crash-tail index $$\xi_+$$ rises with it. Tracking that drift
still loses on Winkler: the static model scores 18.83, ahead of the expanding
window (18.93) and the rolling 10-year window (19.41). Forgetting old crashes
costs more than tracking non-stationarity, which is consistent with the tail
being estimated from rare events that a 10-year window largely discards. This
was written down as a falsifier before the run, and it fired.

**The panic effect is an equity property rather than a universal one.** The
ratio $$\sigma(x)/\sigma(0)$$ at the extreme threshold says directly whether
volatility rises as a drawdown deepens, and a universal effect would show the
same sign on every asset. The three equity indices rise sharply: the S&P 500 at
$$\times 2.54$$, the NASDAQ at $$\times 2.21$$ and the CAC 40 at
$$\times 1.68$$. Gold at $$\times 0.94$$ and Bitcoin at $$\times 1.00$$ are flat
or slightly falling. Whatever panic is, gold and Bitcoin do not do it in
drawdown space.

**The committor transfers to most assets and fails on one.** The headline range
in the source deck is a 30% to 44% Brier reduction across the US indices and
Bitcoin. Gold is lower at around +14%, and the CAC 40 is slightly negative,
which makes it the only asset on which the committor is worse than the base
rate. I have no explanation for the CAC result, and it is not a rounding
artefact. The CAC is also the only asset whose crash-tail index is negative
($$\xi_+ < 0$$, a bounded tail) while its rebound tail is heavy. *The gold and
CAC figures are read from the plot rather than from a printed number, so they
indicate the pattern rather than establish it.*

Transfer across asset classes still keeps the method inside one domain. Whether
it is reading market structure or something more general is still open.

## Experiments 3 and 4: outside finance

Two systems with real, different and independently known physics test whether
the five steps depend on markets. Those steps are state, Kramers–Moyal,
extreme-value tails, committor and cone. The application is not the point; what
breaks is.

### The French power grid

A cold snap driving national electricity demand toward capacity is a tipping
problem with a known mechanism. It is a fair test of whether the committor reads
physics or merely reads price series. The study uses official RTE national peak
load with ERA5 temperature in a thermo-sensitive demand model, with the extreme
set at $$\geq 80$$ GW. Training runs on 2012–2019 (eight winters) and testing on
2020–2026 ($$n = 454$$). A committor that genuinely transfers would show both a
Brier gain and a calibration curve near the diagonal.

<figure>
  <a href="/assets/posts/quant-extremes/power.png"><img src="/assets/posts/quant-extremes/power.png" alt="Three panels: the cold-snap corridor to 80 GW, a calibration curve well below the diagonal, and the winter 2026-2027 load with two-week forward cones"></a>
  <figcaption><strong>French power grid, RTE peak load with ERA5 temperature.</strong> Left, the cold-snap corridor to 80 GW. Centre, the calibration curve, which sits well below the diagonal and exposes the overconfidence that an AUC of 0.78 hides. Right, winter 2026–2027 with two-week forward cones. <a href="/assets/posts/quant-extremes/power.png">Open full size.</a></figcaption>
</figure>

| Quantity | Value | Target |
|---|---|---|
| Committor Brier gain | **±2%** | — (AUC = 0.78) |
| Median alert lead time ($$q \ge 50\%$$) | 11.0 business days | — |
| 2-week $$[25\%,75\%]$$ coverage | 39.5% | 50% |
| 2-week $$[5\%,95\%]$$ coverage | 87.9% | 90% |

The grid is the informative failure of the study, because its two diagnostics
disagree. An AUC of 0.78 says the committor ranks stressed days well above calm
ones. A Brier gain of ±2% says that as a probability it is worth nothing over
the base rate. The calibration curve settles which reading is right: it sits far
below the diagonal, with an observed rate near 47% where 73% was predicted.
Ranking and calibration are different properties, and this case separates them
cleanly. A quantity that is systematically overconfident is not a probability,
whatever its AUC.

### El Niño

The grid has a thermodynamic mechanism and El Niño has an oscillatory one, so
El Niño tests the committor on a system whose extremes recur on a known cycle
rather than arriving as shocks. The study uses Jin's two-dimensional seasonal
recharge oscillator on NOAA Niño-3.4 sea surface temperature and PMEL warm water
volume, with the extreme set at ONI $$\ge +1.5^{\circ}\mathrm{C}$$. Training runs
on 1980–2004 and testing on 2005–2026 ($$n = 97$$ months).

<figure>
  <a href="/assets/posts/quant-extremes/elnino.png"><img src="/assets/posts/quant-extremes/elnino.png" alt="Three panels: the instanton corridor to +1.5 degrees ONI, the calibration curve, and the 2018-2026 ONI series with three anchored six-month cones"></a>
  <figcaption><strong>El Niño, NOAA Niño-3.4 and warm water volume.</strong> Left, the corridor to +1.5 °C. Centre, the calibration curve. Right, the 2018–2026 series, in which the 2018–19 false alarm fades and the 2023 ramp crosses, with cones that are visibly too narrow. <a href="/assets/posts/quant-extremes/elnino.png">Open full size.</a></figcaption>
</figure>

| Quantity | Value | Target |
|---|---|---|
| Committor Brier gain | **+33%** | — (AUC = 0.86) |
| Median alert lead time ($$q \ge 50\%$$) | 4.0 months | — |
| 6-month $$[25\%,75\%]$$ coverage | 37.6% | 50% |
| 6-month $$[5\%,95\%]$$ coverage | 82.7% | 90% |

The committor transfers at a +33% Brier gain. The cones do not: both intervals
are too narrow, and the same under-coverage appears on the grid. The NASDAQ cone
was calibrated to within 0.3 points, while this one is short by 12 points in the
core and 7 in the tails. The common factor is the training block. Both of these
systems fit the shock law on a short block containing few extremes, while the
NASDAQ block holds 32 years of them. That is a suspicion rather than a measured
cause.

Four experiments leave a mixed record, and it is worth setting out claim by
claim.

## What held and what broke

| Claim | Verdict | Status |
|---|---|---|
| Committor is calibrated out of sample on equities | Held — +36% Brier, AUC 0.90 on NASDAQ | checked numerically, 2017–2026 |
| EVT tails are needed for the cone | Held — Gaussian pierces 9.1% vs 5% target | checked numerically, one window |
| The corridor separates endogenous from exogenous | Held visually — COVID leaves the corridor | checked numerically, 4 episodes, no formal test |
| Re-estimating yearly corrects the drift | **Broke** — static beats both walk-forwards | checked numerically, pre-registered falsifier |
| Panic effect is universal | **Broke** — flat on gold and Bitcoin | checked numerically, 5 assets |
| Committor transfers across asset classes | Mostly held — **negative on CAC 40** | checked numerically, unexplained |
| The method transfers outside finance | **Split** — committor yes on ENSO, no on the grid; cones too narrow on both | checked numerically |
| The corridor is the instanton | **Not established** — it is a conditioned empirical median | stated, not measured |

## What I would check next

Each of the four open items follows from a specific failure above.

- **Compute the actual minimiser** and measure how far the empirical corridor
  sits from it. Until that is done, "instanton" is a name rather than a result.
- **Chase the CAC 40 anomaly.** A negative Brier gain occurring together with a
  bounded crash tail is a specific enough pattern to be diagnostic.
- **Test the cone under-coverage** on ENSO and the grid by shortening the NASDAQ
  training block until the cone breaks. That would confirm or rule out the
  training-length suspicion directly.
- **Move to higher dimensions**, where Monte Carlo committors stop being
  affordable and rare-event splitting by adaptive multilevel splitting is the
  obvious next tool.

## Where this meets the thesis

The thesis extrapolates a vibration environment far beyond the measured record.
That is the same shape of problem wearing different clothes, because a quantity
has to be stated at a horizon where no held-out data can check it.

Three things carry over concretely. The probability-weighted-moment generalised
Pareto estimator used here for the shock tails is the one used on block maxima
in the vibration work. The discipline transfers whatever the subject: an
analytic oracle before any real data, a strict temporal split, proper scores
such as Brier, pinball and Winkler rather than accuracy, and falsifiers written
down before the run. The posture is also the one the $$\varepsilon$$-contract
takes. Validation after the fit cannot reach the regime of interest, so the
guarantee has to come from structure established before it. Here that structure
is a measured drift, a measured volatility and a fitted tail index. All three
are readable, all three are checkable, and no black box sits between them and
the number.

## Reproducing

The scripts are standalone and fetch their own data.

| Script | What it produces |
|---|---|
| `poc_instanton_cone.py` | the toy model, the oracle check, the three-regime figure |
| `poc_nasdaq.py` | NASDAQ corridor, calibration and live cones |
| `poc_multiasset.py` | walk-forward and the five asset classes |
| `poc_power.py` | RTE + ERA5 grid study |
| `climate_poc.py` | NOAA ENSO study |

**Provenance.** The model names used above are the ones named in the source
scripts: Freidlin–Wentzell large deviations, the Kramers–Moyal expansion,
peaks-over-threshold GPD, the McNeil–Frey filtered residual scheme and Jin's
recharge oscillator. They identify standard method families. I have not
re-verified the original references for this post, so none of them should be
read as a citation supporting a specific claim made here.
