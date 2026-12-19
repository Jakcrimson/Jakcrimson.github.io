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

Side investigation, run outside the thesis and carried far enough to be judged.
Everything below is **checked numerically, out of sample**, except where a line
says otherwise. Nothing here is proved, and one of the four objects is not the
object the theory names — [that gap is set out below](#where-the-implementation-leaves-the-theory).

## The question this replaces

On a liquid market, a deterministic signal about tomorrow's direction is worth
money, so it is arbitraged until it stops working. Asking *where will the price
be* puts you in a race you lose to noise and to everyone else.

So ask three questions that survive, because none of them is a directional bet:

1. **Geography.** When a crash does happen, what corridor does it come through?
2. **Position.** Given today's state, what is the probability of reaching the
   crash before returning to calm?
3. **Bounds.** What band contains the next 30 days, and is that band honest?

The first is computed once, offline. The second and third are read live.

## The idea: a sieve on paths

Eratosthenes does not guess which numbers are prime. He **eliminates**
everything that violates a simple rule, and whatever survives is the answer.

Large deviation theory does the same thing to trajectories. For a diffusion with
small noise, the probability of a path $$\varphi$$ decays exponentially in a cost
— its **action** $$S[\varphi]$$:

$$\mathbb{P}[\varphi] \asymp e^{-S[\varphi]/\varepsilon}$$

The exponential is the sieve. It crushes almost every conceivable path to the
extreme, and what survives is a narrow corridor: the **instanton**
$$\varphi^\star$$, the cheapest way for the system to get there.

| Arithmetic | Large deviations | What it does here |
|---|---|---|
| The sieve | The action $$S[\varphi]$$ | Removes futures incompatible with the measured dynamics |
| The integer $$N$$ | The extreme threshold $$N$$ | The rare macroscopic event (a $$-20\%$$ drawdown) |
| Unique factorisation | The instanton $$\varphi^\star$$ | The corridor an extreme passes through *when* it happens |
| The primes | Measured invariants $$F$$, $$\sigma$$, $$\xi$$ | The grammar the system does not durably leave |

**Where the analogy stops.** Three limits, and they matter more than the
analogy:

1. The sieve is probabilistic, not binary. An outside shock can short-circuit
   the usual milestones entirely.
2. Being on the corridor does not mean arriving. Noise pulls the system back to
   calm far more often than not — that is what the committor is for.
3. Market laws are partly non-stationary and reflexive. Anything deterministic
   about tomorrow would be destroyed by arbitrage.

## The four objects

**(1) The dynamics.** A one-dimensional stochastic model for a state $$x$$:

$$x_{t+\Delta t} = x_t + F(x_t)\,\Delta t + \sigma(x_t)\sqrt{\Delta t}\;\eta_t$$

Drift $$F$$, state-dependent volatility $$\sigma$$, shocks $$\eta_t$$ whose tails
are fitted rather than assumed Gaussian.

**(2) The action and the instanton.**

$$S[\varphi] = \frac{1}{2}\int_0^T \frac{\big(\dot\varphi(s) - F(\varphi(s))\big)^2}{\sigma(\varphi(s))^2}\,ds,
\qquad \varphi^\star = \arg\min_{\varphi(0)=0,\;\varphi(T)=N} S[\varphi]$$

The integrand is the squared mismatch between what the path does and what the
drift wanted it to do, in units of the local noise. Fighting the drift is
expensive; drifting is free.

**(3) The committor** — the probability of reaching the extreme $$N$$ before
returning to the calm state $$0$$:

$$q(x) = \mathbb{P}\big(\tau_N < \tau_0 \,\big|\, x_0 = x\big)$$

This is the position indicator. It is not a forecast of *when*; it is a
statement about *which basin wins from here*.

**(4) The cone** — conditional quantiles at horizon $$h$$:

$$Q_\alpha(t, h \mid x_t) = \inf\{\,y : \mathbb{P}(x_{t+h} \le y \mid x_t) \ge \alpha\,\},
\qquad \alpha \in \{0.05,\, 0.50,\, 0.95\}$$

### One closed form, for the toy case

For an overdamped particle $$dX = -V'(X)\,dt + \sigma\,dW$$ with constant
$$\sigma$$, the committor solves the backward Kolmogorov equation
$$-V'q' + \tfrac{\sigma^2}{2}q'' = 0$$ with $$q(0)=0$$, $$q(N)=1$$, and that
integrates to

$$q(x) = \frac{\displaystyle\int_0^x e^{2V(u)/\sigma^2}\,du}{\displaystyle\int_0^N e^{2V(u)/\sigma^2}\,du}$$

*Why:* the equation is first order in $$q'$$, so $$q' \propto e^{2V/\sigma^2}$$,
and the boundary conditions fix the constant. The integrand is sharply peaked at
the top of the barrier, which is why almost all of the probability mass of
"crossing" is decided in a narrow band around the pass.

This closed form exists only because the toy is one-dimensional with constant
noise. On real data there is none, and the committor is estimated by simulation.

## How each object is actually estimated

This is the part that decides whether the framework is honest.

**State.** For an index, the state is the log-drawdown against a rolling
one-year maximum:

$$z_t = -100\log\!\left(\frac{P_t}{\max_{s \in [t-252,\,t]} P_s}\right)$$

Calm is $$z$$ at a 2% drawdown, extreme is 20% (the official bear-market line),
capped at 38%. The one-step target is the negative log return
$$y_t = -100\log(P_{t+1}/P_t)$$, so "up" means "loss".

**Drift and volatility — Kramers–Moyal, kernel-smoothed.** $$F$$ and $$\sigma$$
are the first two conditional moments of the one-step move, estimated on a grid
by a Gaussian kernel with bandwidth 2.5 and shrunk toward the global values with
a pseudo-count $$\kappa = 30$$:

$$F(z) = \frac{\sum_t w_t(z)\,y_t + \kappa\,\bar y}{\sum_t w_t(z) + \kappa},
\qquad w_t(z) = \exp\!\left[-\tfrac{1}{2}\Big(\tfrac{z_t - z}{2.5}\Big)^{\!2}\right]$$

and the same expression for $$\sigma^2$$ with $$(y_t - F)^2$$ in place of
$$y_t$$. The shrinkage is what keeps the deep-drawdown end of the grid, where
there are very few days, from being fitted to three points.

**Tails — peaks over threshold on the residuals.** Standardise,
$$\eta_t = (y_t - F(z_t))/\sigma(z_t)$$, then fit a generalised Pareto
distribution to each tail of $$\eta$$ beyond its 5% and 95% quantiles, keeping
the empirical body in between. The GPD is fitted by probability-weighted
moments, with $$\alpha_0 = \mathbb{E}[X]$$ and $$\alpha_1 = \mathbb{E}[X(1-F(X))]$$:

$$\xi = 2 - \frac{\alpha_0}{\alpha_0 - 2\alpha_1},
\qquad \beta = \frac{2\,\alpha_0\,\alpha_1}{\alpha_0 - 2\alpha_1}$$

Simulated shocks are then drawn from this spliced law rather than from a normal.

**Committor.** 1000 paths of 320 steps from each point of a grid between calm
and extreme; $$q$$ is the fraction that hit the extreme first, among the paths
that hit either.

**Cone.** 400 forward paths of 30 trading days from today's state, then the
5/50/95 quantiles.

### Where the implementation leaves the theory

Two gaps, stated plainly because they bound what the results mean.

**The instanton is not computed by minimising the action.** What is computed is
the empirical median corridor of past episodes: take every historical approach
to the threshold, align them on the crossing date, and read the median and the
interquartile band over the 90 trading days before. In the small-noise limit the
two coincide — the conditioned paths concentrate on $$\varphi^\star$$. Market
noise is not small. So the red corridor in the figures is **a conditioned
empirical median, not a variational minimiser**, and the action functional is
motivation, not computation. *Status: the distinction is stated, the size of the
gap is not measured.*

**The committor is Monte Carlo, not a solved boundary-value problem.** Fine in
one dimension; it is the step that would not scale.

## Experiment 0 — does the machinery give the right answer when the answer is known?

A double well, $$V(x) = \tfrac{1}{2}x^2 - \tfrac{1}{3}x^3$$, so
$$F(x) = -V'(x) = x(x-1)$$: a stable valley at $$x=0$$, a pass at $$x=1$$, a
runaway beyond it, extreme at $$N=2$$, $$\sigma = 0.33$$. The closed form above
is the oracle.

| Start $$x$$ | Monte Carlo (2000 paths) | Closed form | $$\lvert\Delta\rvert$$ |
|---|---|---|---|
| 0.50 | 0.074 | 0.075 | 0.000 |
| 0.80 | 0.287 | 0.286 | 0.001 |
| 1.00 | 0.564 | 0.575 | 0.011 |
| 1.20 | 0.854 | 0.857 | 0.004 |

*Checked numerically, reproduced for this post.* The estimator is unbiased to
within sampling error wherever the oracle exists.

One detail worth keeping: the $$q = \tfrac12$$ level sits at $$x = 0.953$$, not
at the saddle $$x = 1$$ of the potential. The isocommittor and the barrier top
coincide only in the zero-noise limit. **The pass is defined by $$q$$, not by the
shape of $$V$$** — which matters, because on real data there is no $$V$$ to look at.

<figure>
  <a href="/assets/posts/quant-extremes/toy-cones.png"><img src="/assets/posts/quant-extremes/toy-cones.png" alt="Three panels showing the forward quantile cone of the toy double-well model in the calm valley, at a false alarm, and past the pass"></a>
  <figcaption>The toy double well. The same 5–95% cone at three positions, with the committor printed above each panel. <a href="/assets/posts/quant-extremes/toy-cones.png">Open full size.</a></figcaption>
</figure>

Left, calm: $$q = 0.7\%$$, the cone is flat and symmetric. Middle, mid-slope:
$$q = 44\%$$, the cone splits — the median still falls back, but the upper 5%
edge has already left the frame. Right, past the pass: $$q = 78\%$$, the median
itself goes to the extreme. The cone's shape, not its width, is what carries the
information.

## Experiment 1 — NASDAQ, 1985–2026

Strict temporal split, no leakage: **train 1985–2016** (8 067 days) for
$$F$$, $$\sigma$$, the tails, the corridor and the committor; **test 2017–2026**
(2 501 days), containing four bear markets the model never saw — December 2018,
March 2020, March 2022, April 2025.

<figure>
  <a href="/assets/posts/quant-extremes/nasdaq.png"><img src="/assets/posts/quant-extremes/nasdaq.png" alt="Three panels: the historical instanton corridor with four unseen bear markets, the out-of-sample committor calibration curve, and the 2021-2022 cycle with two forward cones"></a>
  <figcaption>NASDAQ. Left, the corridor with the four unseen bear markets; COVID is the one that jumps it. Right, out-of-sample calibration. Below, the October 2021 false alarm and the January 2022 tipping point, five weeks before the official line. <a href="/assets/posts/quant-extremes/nasdaq.png">Open full size.</a></figcaption>
</figure>

Out of sample, on $$n = 1123$$ evaluated days:

| Quantity | Value | Reference |
|---|---|---|
| Committor Brier gain vs. base rate | **+36%** | AUC = 0.90 |
| Crash-tail shape $$\xi_+$$ | **+0.14** | fits historical crashes to $$7\sigma$$ |
| 30-day $$[5\%,95\%]$$ cone coverage | **89.7%** | target 90% |
| Winkler score (lower is better) | **19.89** | 20.19 for the naive model |
| Tipping pass ($$q = 50\%$$) | **15.1%** drawdown | — |

Three things are worth more than the numbers.

**The endogenous/exogenous boundary becomes visible.** The three gradual bear
markets — Dec 2018, Mar 2022, Apr 2025 — climb inside the historical corridor
over 30 to 60 days. COVID (March 2020) sits flat at $$q \approx 0$$ until about
15 days out and then goes vertical, straight out of the corridor. The method
does not predict the second kind, and says so rather than failing silently.
That is a usable distinction: it is an argument for holding structural hedges
against exogenous shocks *separately*, because this indicator will never see
them coming.

**A false alarm and a real one, on the same scale.** October 2021: the drawdown
reaches 7%, $$q \approx 10\%$$, the cone stays well below the line. January 2022:
$$q > 55\%$$ — five weeks before the official $$-20\%$$ on 7 March 2022.

**The Gaussian version fails the coverage test and the EVT version passes it.**
A first pass with Gaussian shocks was pierced above $$Q_{95}$$ **9.1%** of the
time against a 5% target, worse than a constant-volatility naive model at 5.9%.
Fitting the tails is not decoration; without it the cone is confidently wrong in
exactly the region it exists for.

A separate ablation on the same test window, comparing four variants at
$$H = 30$$ days, put `1D log-drawdown + EVT` first on Winkler (19.54) ahead of
`1D + Gaussian` (19.68), `2D GJR-GARCH + EVT` (19.79) and naive (20.07) —
*numbers from that run, which used a different configuration from the headline
figure above; the two should not be mixed.*

## Experiment 2 — does it transfer? Four more assets, and re-estimation

<figure>
  <a href="/assets/posts/quant-extremes/multiasset.png"><img src="/assets/posts/quant-extremes/multiasset.png" alt="Four panels: NASDAQ walk-forward drift in volatility and tail index, the panic effect across five assets, EVT tail indices, and out-of-sample gains per asset"></a>
  <figcaption>Five asset classes and the walk-forward test. Panels labelled in French. Top left, the physics drifts; the inset shows the static model still winning. <a href="/assets/posts/quant-extremes/multiasset.png">Open full size.</a></figcaption>
</figure>

**(a) Re-estimating the model makes it worse.** On NASDAQ, test 2021–2026:

| Variant | Winkler | $$>Q_{95}$$ (target 5%) |
|---|---|---|
| Naive | 20.20 | 4.8% |
| **Static (trained once, 1985–2020)** | **18.83** | 6.5% |
| Expanding window, re-fit yearly | 18.93 | 6.5% |
| Rolling 10 years, re-fit yearly | 19.41 | 6.1% |

The physics genuinely drifts — calm volatility rises from 0.83 to 0.90 %/day
between 2021 and 2026, and the crash-tail index $$\xi_+$$ rises with it. And
tracking that drift still loses. **Forgetting old crashes costs more than
tracking non-stationarity**, because the tail is estimated from rare events and
a 10-year window throws most of them away. This was pre-registered as a
falsifier and it fired.

**(b) The panic effect is an equity property, not a universal one.** Measuring
$$\sigma(x)/\sigma(0)$$ at the extreme threshold: S&P 500 $$\times 2.54$$,
NASDAQ $$\times 2.21$$, CAC 40 $$\times 1.68$$ — volatility rises sharply as the
drawdown deepens. Gold $$\times 0.94$$ and Bitcoin $$\times 1.00$$ — flat or
slightly falling. Whatever "panic" is, gold and Bitcoin do not do it in drawdown
space.

**(c) The committor transfers to most of them, and fails on one.** The headline
range in the source deck is a **30% to 44%** Brier reduction across the US
indices and Bitcoin. Read off the figure, gold is lower (around +14%) and
**the CAC 40 is slightly negative** — the only asset where the committor is worse
than the base rate. I have no explanation for that, and it is not a rounding
artefact: the CAC is also the only asset whose crash tail index is negative
($$\xi_+ < 0$$, a bounded tail) while its rebound tail is heavy. *Those two
figures are read from the plot, not from a printed number.*

## Experiments 3 and 4 — outside finance

The point of these is not the application. It is that the same five-step
pipeline — state, Kramers–Moyal, EVT tails, committor, cone — is pointed at two
systems with real, different, known physics, to see what breaks.

### The French power grid

Official RTE national peak load with ERA5 temperature, a thermo-sensitive demand
model, extreme = $$\geq 80$$ GW. Train 2012–2019 (eight winters), test 2020–2026
($$n = 454$$).

<figure>
  <a href="/assets/posts/quant-extremes/power.png"><img src="/assets/posts/quant-extremes/power.png" alt="Three panels: the cold-snap corridor to 80 GW, a calibration curve well below the diagonal, and the winter 2026-2027 load with two-week forward cones"></a>
  <figcaption>French power grid, RTE peak load with ERA5 temperature. The calibration curve sits well below the diagonal — this is the overconfidence that an AUC of 0.78 hides. <a href="/assets/posts/quant-extremes/power.png">Open full size.</a></figcaption>
</figure>

| Quantity | Value | Target |
|---|---|---|
| Committor Brier gain | **±2%** | — (AUC = 0.78) |
| Median alert lead time ($$q \ge 50\%$$) | 11.0 business days | — |
| 2-week $$[25\%,75\%]$$ coverage | 39.5% | 50% |
| 2-week $$[5\%,95\%]$$ coverage | 87.9% | 90% |

**This is the informative failure.** AUC 0.78 says the committor *ranks* stressed
days well above calm ones. A Brier gain of ±2% says that as a *probability* it is
worth nothing over the base rate. The calibration curve is far below the diagonal
— at a predicted 73% the observed rate is about 47%. Ranking and calibration are
different properties and this separates them cleanly. A quantity that is
systematically overconfident is not a probability, whatever its AUC.

### El Niño

Jin's two-dimensional seasonal recharge oscillator on NOAA Niño-3.4 SST and PMEL
warm water volume, extreme = ONI $$\ge +1.5^{\circ}\mathrm{C}$$. Train 1980–2004, test
2005–2026 ($$n = 97$$ months).

<figure>
  <a href="/assets/posts/quant-extremes/elnino.png"><img src="/assets/posts/quant-extremes/elnino.png" alt="Three panels: the instanton corridor to +1.5 degrees ONI, the calibration curve, and the 2018-2026 ONI series with three anchored six-month cones"></a>
  <figcaption>El Niño, NOAA Niño-3.4 and warm water volume. The 2018–19 false alarm fades; the 2023 ramp crosses. The cones are visibly too narrow. <a href="/assets/posts/quant-extremes/elnino.png">Open full size.</a></figcaption>
</figure>

| Quantity | Value | Target |
|---|---|---|
| Committor Brier gain | **+33%** | — (AUC = 0.86) |
| Median alert lead time ($$q \ge 50\%$$) | 4.0 months | — |
| 6-month $$[25\%,75\%]$$ coverage | 37.6% | 50% |
| 6-month $$[5\%,95\%]$$ coverage | 82.7% | 90% |

The committor transfers. The cones do not: both are too narrow, and the same
under-coverage appears on the grid. On the NASDAQ the cone was calibrated to
within 0.3 points; here it is short by 12 points in the core and 7 in the tails.
The common factor is that on both of these the shock law is fitted on a short
train block containing few extremes, while the NASDAQ train block holds 32 years
of them.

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

- **Compute the actual minimiser** and measure how far the empirical corridor is
  from it. Until that is done, "instanton" is a name, not a result.
- **The CAC 40 anomaly.** A negative Brier gain with a bounded crash tail is a
  specific enough pattern to chase.
- **Cone under-coverage** on ENSO and the grid. The suspicion is the length of
  the train block, which is testable directly by shortening the NASDAQ train
  block until the cone breaks.
- **Higher dimensions**, where Monte Carlo committors stop being affordable and
  rare-event splitting (adaptive multilevel splitting) is the obvious next tool.

## Where this meets the thesis

The thesis is about extrapolating a vibration environment far beyond the
measured record, and this is the same shape of problem wearing different clothes:
a quantity has to be stated at a horizon where no held-out data can check it.

Three concrete carry-overs:

- The same probability-weighted-moment GPD estimator used here for the shock
  tails is the one used on block maxima in the vibration work.
- The discipline is transferable whatever the subject: an analytic oracle before
  any real data, a strict temporal split, proper scores (Brier, pinball,
  Winkler) rather than accuracy, and falsifiers written down before the run.
- The posture is the same one the $$\varepsilon$$-contract takes: when validation
  after the fit cannot reach the regime you care about, the guarantee has to come
  from structure established **before** it. Here that structure is a measured
  drift, a measured volatility and a fitted tail index — all three readable, all
  three checkable, and no black box between them and the number.

## Reproducing

The scripts are standalone and fetch their own data.

| Script | What it produces |
|---|---|
| `poc_instanton_cone.py` | the toy model, the oracle check, the three-regime figure |
| `poc_nasdaq.py` | NASDAQ corridor, calibration and live cones |
| `poc_multiasset.py` | walk-forward and the five asset classes |
| `poc_power.py` | RTE + ERA5 grid study |
| `climate_poc.py` | NOAA ENSO study |

**Provenance.** The model names used above — Freidlin–Wentzell large deviations,
the Kramers–Moyal expansion, peaks-over-threshold GPD, the McNeil–Frey filtered
residual scheme, Jin's recharge oscillator — are the ones named in the source
scripts. They identify standard method families; I have not re-verified the
original references for this post, so none of them should be read as a citation
supporting a specific claim made here.
