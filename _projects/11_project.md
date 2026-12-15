---
layout: page
title: Geometric Brownian Motion, Ornstein–Uhlenbeck & Limit Inequalities
description: GBM and Ornstein–Uhlenbeck paths compared, the Poisson limit of the multinomial distribution, and proofs of Markov's and Chebyshev's inequalities.
img: assets/img/hmw10.jpg
importance: 10
category: Statistics
permalink: /projects/homework10/
---

This homework has three parts. First we solve the stochastic differential equations of geometric Brownian motion (GBM) and of the Ornstein–Uhlenbeck (OU) process, and compare how their paths behave. Then we show that a multinomial vector with small cell probabilities converges to a vector of independent Poisson variables. Finally we prove Markov's and Chebyshev's inequalities. The last section is a small simulator for the first two parts.

---

### 1. GBM and Ornstein–Uhlenbeck: solutions and comparison

Throughout, $$W_t$$ is a standard Wiener process: $$W_0 = 0$$, continuous paths, and independent increments $$W_{t+\Delta t} - W_t \sim \mathcal{N}(0, \Delta t)$$.

#### Geometric Brownian motion

GBM is used for positive quantities whose relative changes have a constant drift $$\mu \in \mathbb{R}$$ and a constant volatility $$\sigma > 0$$:

$$
dS_t = \mu S_t \, dt + \sigma S_t \, dW_t, \qquad S_0 > 0
$$

To solve it we apply Itô's formula to $$f(s) = \ln s$$, so $$f'(s) = 1/s$$, $$f''(s) = -1/s^2$$ and $$(dS_t)^2 = \sigma^2 S_t^2 \, dt$$:

$$
d(\ln S_t) = \frac{1}{S_t} dS_t - \frac{1}{2 S_t^2}(dS_t)^2 = \left(\mu - \frac{\sigma^2}{2}\right) dt + \sigma \, dW_t
$$

The right-hand side has constant coefficients, so we can integrate it directly:

$$
S_t = S_0 \exp\left[\left(\mu - \frac{\sigma^2}{2}\right) t + \sigma W_t\right]
$$

On a grid $$t_k = k\Delta t$$ this gives an exact update, with no discretization error, using i.i.d. standard normals $$Z_k$$:

$$
S_{t_{k+1}} = S_{t_k} \exp\left[\left(\mu - \frac{\sigma^2}{2}\right)\Delta t + \sigma \sqrt{\Delta t}\, Z_k\right]
$$

Since $$\ln(S_t / S_0) \sim \mathcal{N}\left((\mu - \tfrac{1}{2}\sigma^2)t, \, \sigma^2 t\right)$$, the variable $$S_t$$ is lognormal. Using $$\mathbb{E}[e^{G}] = e^{m + v/2}$$ for $$G \sim \mathcal{N}(m, v)$$ we get

$$
\mathbb{E}[S_t] = S_0 e^{\mu t}, \qquad \text{Var}(S_t) = S_0^2 e^{2\mu t}\left(e^{\sigma^2 t} - 1\right)
$$

One thing worth remembering: the mean can grow while almost every path goes to zero. Since $$\ln S_t / t \to \mu - \sigma^2/2$$ almost surely, whenever $$0 < \mu < \sigma^2/2$$ we have $$\mathbb{E}[S_t] \to \infty$$ but $$S_t \to 0$$ with probability one.

#### Ornstein–Uhlenbeck process

The OU process pulls the state back toward a long-run level $$\mu_{\text{OU}}$$ at speed $$\theta > 0$$, with additive noise of size $$\sigma > 0$$. It is used for velocities with friction, for interest rates (Vasicek), and for spreads that revert to an equilibrium:

$$
dX_t = \theta (\mu_{\text{OU}} - X_t) \, dt + \sigma \, dW_t, \qquad X_0 \in \mathbb{R}
$$

Multiply by the integrating factor $$e^{\theta t}$$. By Itô's product rule (the factor is deterministic, so there is no cross term)

$$
d\left(e^{\theta t} X_t\right) = \theta \mu_{\text{OU}} e^{\theta t} \, dt + \sigma e^{\theta t} \, dW_t
$$

and integrating from $$0$$ to $$t$$ gives

$$
X_t = X_0 e^{-\theta t} + \mu_{\text{OU}}\left(1 - e^{-\theta t}\right) + \sigma \int_0^t e^{-\theta(t - s)} \, dW_s
$$

The stochastic integral is Gaussian with mean $$0$$ and variance $$\sigma^2 \int_0^t e^{-2\theta(t-s)} ds$$, so $$X_t$$ is Gaussian at every time, with

$$
\mathbb{E}[X_t] = X_0 e^{-\theta t} + \mu_{\text{OU}}\left(1 - e^{-\theta t}\right), \qquad \text{Var}(X_t) = \frac{\sigma^2}{2\theta}\left(1 - e^{-2\theta t}\right) \xrightarrow{t \to \infty} \frac{\sigma^2}{2\theta}
$$

The distance between the mean and $$\mu_{\text{OU}}$$ halves every $$\ln 2/\theta$$ time units, and the variance levels off instead of growing. The exact one-step update used in the simulator is

$$
X_{t_{k+1}} = X_{t_k} e^{-\theta \Delta t} + \mu_{\text{OU}}\left(1 - e^{-\theta \Delta t}\right) + \sigma \sqrt{\frac{1 - e^{-2\theta \Delta t}}{2\theta}} \, Z_k
$$

<div class="my-4 p-4 rounded z-depth-1" style="background-color: rgba(128,128,128,0.03); border: 1px solid rgba(150,150,150,0.25);" markdown="0">
    <div class="row align-items-stretch">

        <!-- LEFT: GEOMETRIC BROWNIAN MOTION -->
        <div class="col-md-6 mb-4 mb-md-0 d-flex flex-column justify-content-between">
            <div class="text-center mb-2">
                <span class="badge badge-primary px-3 py-2 font-weight-bold" style="background-color: #3498db; font-size: 0.85rem;">
                    Geometric Brownian motion (Sₜ)
                </span>
                <p class="small text-muted mt-2 mb-0">Positive paths that spread out exponentially</p>
            </div>

            <svg viewBox="0 0 360 205" class="w-100 mt-auto" style="max-height: 205px; display: block; overflow: visible;">
                <!-- Axes -->
                <line x1="45" y1="170" x2="335" y2="170" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <line x1="45" y1="170" x2="45" y2="20" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <text x="330" y="186" fill="currentColor" font-size="11" font-weight="bold">t</text>
                <text x="28" y="25" fill="currentColor" font-size="11" font-weight="bold">Sₜ</text>

                <!-- Spread envelope -->
                <path d="M 45 130 Q 190 105, 325 25 L 325 162 Q 190 155, 45 130 Z" fill="#3498db" fill-opacity="0.12" />
                <!-- Mean trajectory S0 * exp(mu * t) -->
                <path d="M 45 130 Q 190 112, 325 75" fill="none" stroke="#e74c3c" stroke-width="2.2" stroke-dasharray="5,3" />
                <text x="215" y="62" fill="#e74c3c" font-size="10" font-weight="bold">E[Sₜ] = S₀e<tspan dy="-4" font-size="8">μt</tspan></text>

                <!-- Sample paths -->
                <polyline points="45,130 90,122 135,105 180,115 225,82 275,60 325,38" fill="none" stroke="#3498db" stroke-width="1.8" />
                <polyline points="45,130 90,136 135,128 180,140 225,134 275,148 325,154" fill="none" stroke="#1abc9c" stroke-width="1.8" />
                <polyline points="45,130 90,118 135,126 180,98 225,108 275,88 325,94" fill="none" stroke="#9b59b6" stroke-width="1.8" />

                <circle cx="45" cy="130" r="4" fill="#2ecc71" />
                <text x="52" y="146" fill="#2ecc71" font-size="10" font-weight="bold">S₀ &gt; 0</text>
            </svg>
        </div>

        <!-- RIGHT: ORNSTEIN-UHLENBECK -->
        <div class="col-md-6 d-flex flex-column justify-content-between pl-md-4">
            <div class="text-center mb-2">
                <span class="badge badge-primary px-3 py-2 font-weight-bold" style="background-color: #9b59b6; font-size: 0.85rem;">
                    Ornstein–Uhlenbeck process (Xₜ)
                </span>
                <p class="small text-muted mt-2 mb-0">Paths stay in a band around μ<sub>OU</sub></p>
            </div>

            <svg viewBox="0 0 360 205" class="w-100 mt-auto" style="max-height: 205px; display: block; overflow: visible;">
                <!-- Axes -->
                <line x1="45" y1="170" x2="335" y2="170" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <line x1="45" y1="170" x2="45" y2="20" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <text x="330" y="186" fill="currentColor" font-size="11" font-weight="bold">t</text>
                <text x="28" y="25" fill="currentColor" font-size="11" font-weight="bold">Xₜ</text>

                <!-- Stationary band -->
                <rect x="45" y="62" width="280" height="66" fill="#9b59b6" fill-opacity="0.12" />
                <line x1="45" y1="62" x2="325" y2="62" stroke="#9b59b6" stroke-width="1.2" stroke-dasharray="3,3" />
                <line x1="45" y1="128" x2="325" y2="128" stroke="#9b59b6" stroke-width="1.2" stroke-dasharray="3,3" />
                <text x="50" y="56" fill="#9b59b6" font-size="9">μ<tspan dy="2" font-size="7">OU</tspan><tspan dy="-2"> ± 1.96 σ/√(2θ)</tspan></text>

                <!-- Long-run mean -->
                <line x1="45" y1="95" x2="325" y2="95" stroke="#e74c3c" stroke-width="2.2" stroke-dasharray="5,3" />
                <text x="262" y="90" fill="#e74c3c" font-size="10" font-weight="bold">μ<tspan dy="2" font-size="7">OU</tspan></text>

                <!-- Sample paths -->
                <polyline points="45,95 85,72 125,84 165,112 205,88 245,74 285,104 325,90" fill="none" stroke="#9b59b6" stroke-width="1.8" />
                <polyline points="45,95 85,115 125,102 165,78 205,108 245,118 285,84 325,98" fill="none" stroke="#2ecc71" stroke-width="1.8" />
                <polyline points="45,95 85,88 125,118 165,94 205,70 245,96 285,110 325,82" fill="none" stroke="#e67e22" stroke-width="1.8" />

                <circle cx="45" cy="95" r="4" fill="#2ecc71" />
                <text x="52" y="150" fill="#2ecc71" font-size="10" font-weight="bold">X₀ (started at equilibrium here)</text>
            </svg>
        </div>

    </div>
</div>

#### Side-by-side comparison

| | GBM | OU |
| :--- | :--- | :--- |
| **SDE** | $$dS_t = \mu S_t \, dt + \sigma S_t \, dW_t$$ | $$dX_t = \theta(\mu_{\text{OU}} - X_t) \, dt + \sigma \, dW_t$$ |
| **Drift and noise** | Both proportional to the current level | Linear pull toward $$\mu_{\text{OU}}$$, constant noise |
| **State space** | $$(0, \infty)$$; the path never reaches $$0$$ | All of $$\mathbb{R}$$; recurrent, keeps crossing $$\mu_{\text{OU}}$$ |
| **Law at time $$t$$** | $$\ln S_t \sim \mathcal{N}\left(\ln S_0 + (\mu - \frac{1}{2}\sigma^2)t, \, \sigma^2 t\right)$$ | $$X_t \sim \mathcal{N}\left(X_0 e^{-\theta t} + \mu_{\text{OU}}(1 - e^{-\theta t}), \, \frac{\sigma^2}{2\theta}(1 - e^{-2\theta t})\right)$$ |
| **As $$t \to \infty$$** | No stationary law. The variance grows like $$e^{(2\mu + \sigma^2)t}$$ whenever $$2\mu + \sigma^2 > 0$$ | Converges in law to $$\mathcal{N}\left(\mu_{\text{OU}}, \frac{\sigma^2}{2\theta}\right)$$, which is the stationary law (and the process is ergodic) |
| **Typical use** | Stock prices (Black–Scholes), multiplicative growth | Vasicek rates, spreads in pairs trading, velocity of a Brownian particle |

---

### 2. The Poisson limit of the multinomial distribution

#### Setting and statement

We run $$n$$ independent trials. Each trial lands in one of $$k$$ rare categories $$C_1, \dots, C_k$$ or in a common category $$C_0$$. The rare ones have probability inversely proportional to $$n$$:

$$
p_{j,n} = \frac{\lambda_j}{n}, \qquad j = 1, \dots, k, \qquad p_{0,n} = 1 - \frac{\Lambda}{n}, \qquad \Lambda = \sum_{j=1}^k \lambda_j
$$

with $$\lambda_1, \dots, \lambda_k > 0$$ fixed and $$n > \Lambda$$. Let $$(X_{1,n}, \dots, X_{k,n}, X_{0,n}) \sim \text{Multinomial}(n; \, p_{1,n}, \dots, p_{k,n}, p_{0,n})$$.

**Claim.** For any integers $$x_1, \dots, x_k \ge 0$$,

$$
\lim_{n \to \infty} P\left(X_{1,n} = x_1, \dots, X_{k,n} = x_k\right) = \prod_{j=1}^k \frac{\lambda_j^{x_j} e^{-\lambda_j}}{x_j!}
$$

So $$(X_{1,n}, \dots, X_{k,n})$$ converges in distribution to independent variables $$Y_j \sim \text{Poisson}(\lambda_j)$$. In particular the total $$N_n = \sum_{j=1}^k X_{j,n}$$ converges to $$\text{Poisson}(\Lambda)$$, and for $$k = 1$$ this is the usual binomial-to-Poisson limit.

#### Proof 1: the joint PMF

Let $$s = x_1 + \dots + x_k$$. For $$n \ge s$$ the joint PMF is

$$
P\left(X_{1,n} = x_1, \dots, X_{k,n} = x_k\right) = \frac{n!}{x_1! \cdots x_k! \, (n - s)!} \left(\prod_{j=1}^k p_{j,n}^{x_j}\right) \left(1 - \frac{\Lambda}{n}\right)^{n - s}
$$

Plugging in $$p_{j,n} = \lambda_j / n$$ and using $$n!/(n-s)! = n(n-1)\cdots(n-s+1)$$:

$$
P\left(X_{1,n} = x_1, \dots, X_{k,n} = x_k\right) = \left(\prod_{j=1}^k \frac{\lambda_j^{x_j}}{x_j!}\right) \cdot \underbrace{\frac{n(n-1)\cdots(n-s+1)}{n^s}}_{A_n} \cdot \underbrace{\left(1 - \frac{\Lambda}{n}\right)^n}_{B_n} \cdot \underbrace{\left(1 - \frac{\Lambda}{n}\right)^{-s}}_{C_n}
$$

Here $$s$$ and $$\Lambda$$ do not depend on $$n$$, so each factor has a simple limit:

* $$A_n = \prod_{m=0}^{s-1}\left(1 - \frac{m}{n}\right) \to 1$$, because it is a finite product of terms tending to $$1$$;
* $$B_n \to e^{-\Lambda} = \prod_{j=1}^k e^{-\lambda_j}$$;
* $$C_n \to 1$$, since the exponent $$-s$$ is fixed.

Multiplying the limits gives the product of the Poisson PMFs. $$\blacksquare$$

For finite $$n$$ the counts are slightly negatively correlated: $$\text{Cov}(X_{i,n}, X_{j,n}) = -n p_{i,n} p_{j,n} = -\lambda_i \lambda_j / n$$, because together with $$X_{0,n}$$ they must add up to $$n$$. This covariance is of order $$1/n$$, which fits with the limit, but zero correlation alone would not prove independence. The factorization of the limit PMF above does.

#### Proof 2: moment generating functions

For $$\mathbf{t} = (t_1, \dots, t_k)$$ the multinomial MGF is

$$
\mathbb{E}\left[e^{\sum_j t_j X_{j,n}}\right] = \left(p_{0,n} + \sum_{j=1}^k p_{j,n} e^{t_j}\right)^n = \left(1 + \frac{1}{n}\sum_{j=1}^k \lambda_j (e^{t_j} - 1)\right)^n
$$

where the second equality uses $$p_{0,n} = 1 - \sum_j p_{j,n}$$. Since $$(1 + z/n)^n \to e^z$$,

$$
\lim_{n \to \infty} \mathbb{E}\left[e^{\sum_j t_j X_{j,n}}\right] = \exp\left(\sum_{j=1}^k \lambda_j (e^{t_j} - 1)\right) = \prod_{j=1}^k \exp\left(\lambda_j (e^{t_j} - 1)\right)
$$

The right-hand side is the joint MGF of independent $$\text{Poisson}(\lambda_j)$$ variables and it is finite for all $$\mathbf{t}$$. MGF convergence in a neighborhood of $$0$$ implies convergence in distribution (Curtiss' theorem), which proves the claim. $$\blacksquare$$

---

### 3. Markov's and Chebyshev's inequalities

#### Markov's inequality

**Statement.** If $$X \ge 0$$ almost surely and $$a > 0$$, then

$$
P(X \ge a) \le \frac{\mathbb{E}[X]}{a}
$$

**Proof (with an indicator).** For every outcome, $$a \, \mathbf{1}_{\{X \ge a\}} \le X$$: if $$X \ge a$$ the left side is $$a \le X$$, and if $$0 \le X < a$$ it is $$0 \le X$$. Taking expectations on both sides,

$$
a \, P(X \ge a) = \mathbb{E}\left[a \, \mathbf{1}_{\{X \ge a\}}\right] \le \mathbb{E}[X]
$$

and dividing by $$a$$ gives the result. $$\blacksquare$$

**Same proof written with sums and integrals.** If $$X$$ is discrete with PMF $$p_X$$ on $$[0, \infty)$$, split the sum at $$a$$ and drop the part below $$a$$:

$$
\mathbb{E}[X] = \sum_{x < a} x \, p_X(x) + \sum_{x \ge a} x \, p_X(x) \ge 0 + a \sum_{x \ge a} p_X(x) = a \, P(X \ge a)
$$

If $$X$$ has a density $$f_X$$ on $$[0, \infty)$$, the same split works for the integral:

$$
\mathbb{E}[X] = \int_0^a x f_X(x) \, dx + \int_a^{\infty} x f_X(x) \, dx \ge 0 + a \int_a^{\infty} f_X(x) \, dx = a \, P(X \ge a)
$$

#### Chebyshev's inequality

**Statement.** If $$Y$$ has mean $$\mu$$ and finite variance $$\sigma^2$$, then for every $$\varepsilon > 0$$

$$
P\left(\lvert Y - \mu\rvert \ge \varepsilon\right) \le \frac{\sigma^2}{\varepsilon^2}
$$

With $$\varepsilon = k\sigma$$ (when $$\sigma > 0$$) this reads $$P(\lvert Y - \mu\rvert \ge k\sigma) \le 1/k^2$$.

**Proof.** The variable $$(Y - \mu)^2$$ is non-negative with expectation $$\sigma^2$$. The events $$\{\lvert Y - \mu\rvert \ge \varepsilon\}$$ and $$\{(Y - \mu)^2 \ge \varepsilon^2\}$$ coincide, so Markov's inequality with $$a = \varepsilon^2$$ gives

$$
P\left(\lvert Y - \mu\rvert \ge \varepsilon\right) = P\left((Y - \mu)^2 \ge \varepsilon^2\right) \le \frac{\mathbb{E}[(Y - \mu)^2]}{\varepsilon^2} = \frac{\sigma^2}{\varepsilon^2} \qquad \blacksquare
$$

**Direct proof for a continuous variable.** If $$Y$$ has density $$f_Y$$, keep only the tails in the variance integral and use $$(y - \mu)^2 \ge \varepsilon^2$$ there:

$$
\sigma^2 = \int_{-\infty}^{\infty} (y - \mu)^2 f_Y(y) \, dy \ge \int_{\lvert y - \mu\rvert \ge \varepsilon} (y - \mu)^2 f_Y(y) \, dy \ge \varepsilon^2 \, P\left(\lvert Y - \mu\rvert \ge \varepsilon\right)
$$

As a quick application, let $$\bar{X}_n$$ be the mean of $$n$$ i.i.d. variables with mean $$\mu$$ and variance $$\sigma^2$$. Then $$\text{Var}(\bar{X}_n) = \sigma^2/n$$ and $$P(\lvert\bar{X}_n - \mu\rvert \ge \varepsilon) \le \sigma^2/(n\varepsilon^2) \to 0$$, which is the weak law of large numbers.

---

### 4. Simulator

<div class="card py-4 my-4 z-depth-1" style="background-color: transparent; border: 1px solid rgba(150,150,150,0.3);" markdown="0">
    <h5 class="text-center mb-4 font-weight-bold">SDE paths and the multinomial limit</h5>

    <!-- PART A: GBM VS ORNSTEIN-UHLENBECK SIMULATOR -->
    <div class="px-4 mb-5">
        <h5 class="font-weight-bold text-center mb-3" style="color: #3498db;">A. GBM (Sₜ) vs. Ornstein–Uhlenbeck (Xₜ)</h5>

        <div class="row justify-content-center mb-3">
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">GBM drift (μ): <span id="sdeMuVal" style="color: #3498db;">0.15</span></label>
                <input type="range" id="sdeMuRange" class="custom-range" min="-0.20" max="0.40" step="0.05" value="0.15" oninput="document.getElementById('sdeMuVal').innerText = parseFloat(this.value).toFixed(2); runSdeLab();">
            </div>
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">OU reversion speed (θ): <span id="sdeThetaVal" style="color: #9b59b6;">1.50</span></label>
                <input type="range" id="sdeThetaRange" class="custom-range" min="0.20" max="5.00" step="0.20" value="1.50" oninput="document.getElementById('sdeThetaVal').innerText = parseFloat(this.value).toFixed(2); runSdeLab();">
            </div>
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Volatility (σ, both): <span id="sdeSigmaVal" style="color: #e67e22;">0.30</span></label>
                <input type="range" id="sdeSigmaRange" class="custom-range" min="0.05" max="0.70" step="0.05" value="0.30" oninput="document.getElementById('sdeSigmaVal').innerText = parseFloat(this.value).toFixed(2); runSdeLab();">
            </div>
            <div class="col-md-3 text-center">
                <label class="font-weight-bold d-block text-center">Horizon (T): <span id="sdeTVal" style="color: #2ecc71;">5.0</span></label>
                <input type="range" id="sdeTRange" class="custom-range" min="1.0" max="10.0" step="1.0" value="5.0" oninput="document.getElementById('sdeTVal').innerText = parseFloat(this.value).toFixed(1); runSdeLab();">
            </div>
        </div>

        <div class="d-flex flex-column align-items-center mb-3">
            <button type="button" class="btn btn-sm btn-outline-primary px-4" onclick="runSdeLab()">Simulate again</button>
            <small class="text-muted mt-2">Both processes use the same Wiener increments. Settings: S₀ = 1, X₀ = 2, μ<sub>OU</sub> = 1. Moments come from 2000 paths.</small>
        </div>

        <div class="table-responsive my-3">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">Process</th>
                        <th class="text-center">Sample mean at T</th>
                        <th class="text-center">Exact mean</th>
                        <th class="text-center">Sample variance at T</th>
                        <th class="text-center">Exact variance</th>
                        <th class="text-center">Long-run behavior</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #3498db;">GBM (S<sub>T</sub>)</td>
                        <td id="gbmEmpMean" class="font-weight-bold text-center">-</td>
                        <td id="gbmTheoMean" class="text-center">-</td>
                        <td id="gbmEmpVar" class="font-weight-bold text-center">-</td>
                        <td id="gbmTheoVar" class="text-center">-</td>
                        <td class="text-center">Lognormal, no stationary law</td>
                    </tr>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #9b59b6;">OU (X<sub>T</sub>)</td>
                        <td id="ouEmpMean" class="font-weight-bold text-center">-</td>
                        <td id="ouTheoMean" class="text-center">-</td>
                        <td id="ouEmpVar" class="font-weight-bold text-center">-</td>
                        <td id="ouTheoVar" class="text-center">-</td>
                        <td id="ouStatVar" class="text-center">-</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="row mt-4">
            <div class="col-md-6 mb-4">
                <h6 class="font-weight-bold text-center mb-3">GBM paths with 95% lognormal band</h6>
                <div style="position: relative; width: 100%; height: 270px;">
                    <canvas id="gbmPathsChart"></canvas>
                </div>
            </div>
            <div class="col-md-6 mb-4">
                <h6 class="font-weight-bold text-center mb-3">OU paths with 95% Gaussian band</h6>
                <div style="position: relative; width: 100%; height: 270px;">
                    <canvas id="ouPathsChart"></canvas>
                </div>
            </div>
        </div>
    </div>

    <hr class="w-75 mx-auto mb-5" style="border-color: rgba(150,150,150,0.25);">

    <!-- PART B: MULTINOMIAL -> POISSON LIMIT & MARKOV/CHEBYSHEV BOUNDS -->
    <div class="px-4 mb-2">
        <h5 class="font-weight-bold text-center mb-3" style="color: #9b59b6;">B. Multinomial marginal vs. Poisson, and the two inequalities</h5>

        <div class="row justify-content-center mb-3">
            <div class="col-md-4 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Trials (n): <span id="multNVal" style="color: #3498db;">40</span></label>
                <input type="range" id="multNRange" class="custom-range" min="10" max="500" step="5" value="40" oninput="document.getElementById('multNVal').innerText = this.value; runLimitLab();">
            </div>
            <div class="col-md-4 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Rate (λ = n·p): <span id="multLambdaVal" style="color: #9b59b6;">3.0</span></label>
                <input type="range" id="multLambdaRange" class="custom-range" min="0.5" max="8.0" step="0.5" value="3.0" oninput="document.getElementById('multLambdaVal').innerText = parseFloat(this.value).toFixed(1); runLimitLab();">
            </div>
            <div class="col-md-4 text-center">
                <label class="font-weight-bold d-block text-center">Deviation (k standard deviations): <span id="chebKVal" style="color: #e67e22;">2.0</span></label>
                <input type="range" id="chebKRange" class="custom-range" min="1.1" max="4.0" step="0.1" value="2.0" oninput="document.getElementById('chebKVal').innerText = parseFloat(this.value).toFixed(1); runLimitLab();">
            </div>
        </div>

        <div class="table-responsive my-3">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">p = λ/n</th>
                        <th class="text-center">Variance λ(1 − λ/n)</th>
                        <th class="text-center">Total variation distance to Poisson(λ)</th>
                        <th class="text-center">P(|X − λ| ≥ kσ), exact</th>
                        <th class="text-center">Chebyshev bound 1/k²</th>
                        <th class="text-center">P(X ≥ λ + kσ), exact</th>
                        <th class="text-center">Markov bound λ/(λ + kσ)</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td id="multProbP" class="text-center">-</td>
                        <td id="multVarVal" class="text-center" style="color: #3498db; font-weight: bold;">-</td>
                        <td id="multTvDist" class="font-weight-bold text-center" style="color: #2ecc71;">-</td>
                        <td id="chebExactTail" class="font-weight-bold text-center" style="color: #9b59b6;">-</td>
                        <td id="chebUpperBound" class="font-weight-bold text-center" style="color: #e67e22;">-</td>
                        <td id="markovExactTail" class="font-weight-bold text-center" style="color: #9b59b6;">-</td>
                        <td id="markovUpperBound" class="font-weight-bold text-center" style="color: #e67e22;">-</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="row justify-content-center mt-4">
            <div class="col-lg-10">
                <h6 class="font-weight-bold text-center mb-3">PMF of one multinomial cell (n trials, p = λ/n) vs. Poisson(λ)</h6>
                <div style="position: relative; width: 100%; height: 280px;">
                    <canvas id="multPoissonChart"></canvas>
                </div>
            </div>
        </div>

        <div class="mt-3">
            <div id="limitInsightBox" class="p-3 rounded text-center" style="background-color: rgba(128,128,128,0.07); border-top: 3px solid #9b59b6;">
                Loading...
            </div>
        </div>
    </div>
</div>

<!-- Interactive Scripts -->
{% raw %}
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script>
let gbmPathsChartInstance = null;
let ouPathsChartInstance = null;
let multPoissonChartInstance = null;

function applyChartTheme() {
    // Follow the site's current theme (light/dark) for text and grid colors
    Chart.defaults.color = getComputedStyle(document.body).color || "#666";
    Chart.defaults.borderColor = "rgba(150,150,150,0.25)";
}

// --- PART A: GBM VS ORNSTEIN-UHLENBECK ---

function randStandardNormal() {
    let u = 0, v = 0;
    while (u === 0) u = Math.random();
    while (v === 0) v = Math.random();
    return Math.sqrt(-2.0 * Math.log(u)) * Math.cos(2.0 * Math.PI * v);
}

function runSdeLab() {
    const muEl = document.getElementById("sdeMuRange");
    if (!muEl) return;

    const muGbm = parseFloat(muEl.value);
    const theta = parseFloat(document.getElementById("sdeThetaRange").value);
    const sigma = parseFloat(document.getElementById("sdeSigmaRange").value);
    const T = parseFloat(document.getElementById("sdeTRange").value);

    const S0 = 1.0;
    const X0 = 2.0;
    const muOu = 1.0;
    const steps = 120;
    const dt = T / steps;
    const sqrtDt = Math.sqrt(dt);

    const M = 2000;          // paths used for the terminal moments
    const numPlotPaths = 8;  // paths drawn in the charts

    const gbmPlotPaths = [];
    const ouPlotPaths = [];
    const gbmTerminal = new Array(M);
    const ouTerminal = new Array(M);

    const decayOu = Math.exp(-theta * dt);
    const sdStepOu = sigma * Math.sqrt((1.0 - Math.exp(-2.0 * theta * dt)) / (2.0 * theta));

    for (let m = 0; m < M; m++) {
        let sCurr = S0;
        let xCurr = X0;
        const sArr = m < numPlotPaths ? [S0] : null;
        const xArr = m < numPlotPaths ? [X0] : null;

        for (let k = 0; k < steps; k++) {
            const z = randStandardNormal();
            // exact GBM step
            sCurr = sCurr * Math.exp((muGbm - 0.5 * sigma * sigma) * dt + sigma * sqrtDt * z);
            // exact OU step, driven by the same normal draw
            xCurr = xCurr * decayOu + muOu * (1.0 - decayOu) + sdStepOu * z;

            if (sArr) {
                sArr.push(sCurr);
                xArr.push(xCurr);
            }
        }

        gbmTerminal[m] = sCurr;
        ouTerminal[m] = xCurr;
        if (sArr) {
            gbmPlotPaths.push(sArr);
            ouPlotPaths.push(xArr);
        }
    }

    function sampleMoments(arr) {
        const mean = arr.reduce((a, b) => a + b, 0) / arr.length;
        const variance = arr.reduce((a, b) => a + (b - mean) * (b - mean), 0) / Math.max(1, arr.length - 1);
        return { mean, variance };
    }

    const gbmStats = sampleMoments(gbmTerminal);
    const ouStats = sampleMoments(ouTerminal);

    const gbmTheoMean = S0 * Math.exp(muGbm * T);
    const gbmTheoVar = S0 * S0 * Math.exp(2.0 * muGbm * T) * (Math.exp(sigma * sigma * T) - 1.0);

    const ouTheoMean = X0 * Math.exp(-theta * T) + muOu * (1.0 - Math.exp(-theta * T));
    const ouTheoVar = (sigma * sigma / (2.0 * theta)) * (1.0 - Math.exp(-2.0 * theta * T));
    const ouStatVar = (sigma * sigma) / (2.0 * theta);

    document.getElementById("gbmEmpMean").innerText = gbmStats.mean.toFixed(4);
    document.getElementById("gbmTheoMean").innerText = gbmTheoMean.toFixed(4);
    document.getElementById("gbmEmpVar").innerText = gbmStats.variance.toFixed(4);
    document.getElementById("gbmTheoVar").innerText = gbmTheoVar.toFixed(4);

    document.getElementById("ouEmpMean").innerText = ouStats.mean.toFixed(4);
    document.getElementById("ouTheoMean").innerText = ouTheoMean.toFixed(4);
    document.getElementById("ouEmpVar").innerText = ouStats.variance.toFixed(4);
    document.getElementById("ouTheoVar").innerText = ouTheoVar.toFixed(4);
    document.getElementById("ouStatVar").innerText = `Gaussian, stationary variance ${ouStatVar.toFixed(4)}`;

    renderSdeCharts(steps, dt, S0, muGbm, X0, muOu, theta, sigma, gbmPlotPaths, ouPlotPaths);
}

function renderSdeCharts(steps, dt, S0, muGbm, X0, muOu, theta, sigma, gbmPaths, ouPaths) {
    if (typeof Chart === "undefined") return;
    applyChartTheme();

    const tLabels = [];
    const gbmMeanCurve = [], gbmUpper = [], gbmLower = [];
    const ouMeanCurve = [], ouUpper = [], ouLower = [];

    for (let k = 0; k <= steps; k++) {
        const t = k * dt;
        tLabels.push(t.toFixed(2));

        // GBM: exact mean and 95% lognormal quantiles
        gbmMeanCurve.push(S0 * Math.exp(muGbm * t));
        const logMean = Math.log(S0) + (muGbm - 0.5 * sigma * sigma) * t;
        const logSd = sigma * Math.sqrt(t);
        gbmUpper.push(Math.exp(logMean + 1.96 * logSd));
        gbmLower.push(Math.exp(logMean - 1.96 * logSd));

        // OU: exact mean and 95% Gaussian band
        const mOu = X0 * Math.exp(-theta * t) + muOu * (1.0 - Math.exp(-theta * t));
        const sdOu = Math.sqrt((sigma * sigma / (2.0 * theta)) * (1.0 - Math.exp(-2.0 * theta * t)));
        ouMeanCurve.push(mOu);
        ouUpper.push(mOu + 1.96 * sdOu);
        ouLower.push(mOu - 1.96 * sdOu);
    }

    const palette = ["#3498db", "#9b59b6", "#2ecc71", "#e67e22", "#1abc9c", "#f1c40f", "#e84393", "#00cec9"];

    function buildDatasets(paths, meanCurve, upper, lower, meanLabel) {
        const ds = paths.map((p, idx) => ({
            label: `Path ${idx + 1}`,
            data: p,
            borderColor: palette[idx % palette.length],
            borderWidth: 1.5,
            pointRadius: 0,
            fill: false
        }));
        ds.push(
            { label: meanLabel, data: meanCurve, borderColor: "#e74c3c", borderWidth: 2.3, borderDash: [5, 4], pointRadius: 0, fill: false },
            { label: "95% upper", data: upper, borderColor: "rgba(150,150,150,0.55)", borderWidth: 1.2, borderDash: [3, 3], pointRadius: 0, fill: false },
            { label: "95% lower", data: lower, borderColor: "rgba(150,150,150,0.55)", borderWidth: 1.2, borderDash: [3, 3], pointRadius: 0, fill: false }
        );
        return ds;
    }

    const baseOptions = (yTitle) => ({
        responsive: true,
        maintainAspectRatio: false,
        animation: false,
        plugins: { legend: { display: false } },
        scales: {
            x: { title: { display: true, text: "Time (t)" }, ticks: { maxTicksLimit: 8 } },
            y: { title: { display: true, text: yTitle } }
        }
    });

    const ctxGbm = document.getElementById("gbmPathsChart").getContext("2d");
    if (gbmPathsChartInstance) gbmPathsChartInstance.destroy();
    gbmPathsChartInstance = new Chart(ctxGbm, {
        type: "line",
        data: { labels: tLabels, datasets: buildDatasets(gbmPaths, gbmMeanCurve, gbmUpper, gbmLower, "E[S_t]") },
        options: baseOptions("S_t")
    });

    const ctxOu = document.getElementById("ouPathsChart").getContext("2d");
    if (ouPathsChartInstance) ouPathsChartInstance.destroy();
    ouPathsChartInstance = new Chart(ctxOu, {
        type: "line",
        data: { labels: tLabels, datasets: buildDatasets(ouPaths, ouMeanCurve, ouUpper, ouLower, "E[X_t]") },
        options: baseOptions("X_t")
    });
}

// --- PART B: MULTINOMIAL -> POISSON, MARKOV, CHEBYSHEV ---

function runLimitLab() {
    const nEl = document.getElementById("multNRange");
    if (!nEl) return;

    const n = parseInt(nEl.value, 10);
    const lambda = parseFloat(document.getElementById("multLambdaRange").value);
    const k = parseFloat(document.getElementById("chebKRange").value);

    // One cell of the multinomial is Binomial(n, p) with p = lambda / n
    const p = lambda / n;
    const sd = Math.sqrt(n * p * (1.0 - p));
    const eps = k * sd;

    const L = Math.max(n, Math.ceil(lambda + 12 * Math.sqrt(lambda) + 20));
    const maxShown = Math.ceil(lambda + 5 * Math.sqrt(lambda) + 3);

    const xLabels = [];
    const binPmf = [];
    const poisPmf = [];

    let pb = Math.pow(1.0 - p, n);   // Binomial P(X = 0)
    let pp = Math.exp(-lambda);      // Poisson  P(X = 0)
    let tvSum = 0.0;
    let twoSidedTail = 0.0;          // P(|X - lambda| >= k sd)
    let upperTail = 0.0;             // P(X >= lambda + k sd)

    for (let x = 0; x <= L; x++) {
        if (x <= maxShown) {
            xLabels.push(x);
            binPmf.push(pb);
            poisPmf.push(pp);
        }
        tvSum += Math.abs(pb - pp);
        if (Math.abs(x - lambda) >= eps) twoSidedTail += pb;
        if (x >= lambda + eps) upperTail += pb;

        // recurrences for the next index
        pb = x < n ? pb * ((n - x) / (x + 1)) * (p / (1.0 - p)) : 0.0;
        pp = pp * (lambda / (x + 1));
    }

    const tvDistance = 0.5 * tvSum;
    const leCam = (lambda * lambda) / n;       // Le Cam: TV(Bin(n,p), Poisson(np)) <= n p^2
    const chebBound = 1.0 / (k * k);
    const markovBound = lambda / (lambda + eps);

    document.getElementById("multProbP").innerText = p.toFixed(5);
    document.getElementById("multVarVal").innerText = (sd * sd).toFixed(4);
    document.getElementById("multTvDist").innerText = tvDistance.toFixed(5);
    document.getElementById("chebExactTail").innerText = twoSidedTail.toFixed(5);
    document.getElementById("chebUpperBound").innerText = chebBound.toFixed(4);
    document.getElementById("markovExactTail").innerText = upperTail.toFixed(5);
    document.getElementById("markovUpperBound").innerText = markovBound.toFixed(4);

    const box = document.getElementById("limitInsightBox");
    if (box) {
        box.innerHTML = `With n = ${n} and λ = ${lambda.toFixed(1)} (p = ${p.toFixed(4)}), the total variation distance between one multinomial cell and Poisson(${lambda.toFixed(1)}) is <strong>${tvDistance.toFixed(5)}</strong>; Le Cam's bound λ²/n gives ${leCam.toFixed(5)}. Try increasing n with λ fixed and the distance shrinks like 1/n. For k = ${k.toFixed(1)} standard deviations (σ = ${sd.toFixed(3)}), the exact two-sided tail ${twoSidedTail.toFixed(5)} stays below Chebyshev's ${chebBound.toFixed(4)}, and the exact upper tail ${upperTail.toFixed(5)} stays below Markov's ${markovBound.toFixed(4)}. Both bounds are usually far from tight.`;
    }

    renderMultPoissonChart(xLabels, binPmf, poisPmf, n, lambda);
}

function renderMultPoissonChart(labels, binData, poisData, n, lambda) {
    if (typeof Chart === "undefined") return;
    applyChartTheme();

    const ctx = document.getElementById("multPoissonChart").getContext("2d");
    if (multPoissonChartInstance) multPoissonChartInstance.destroy();

    multPoissonChartInstance = new Chart(ctx, {
        type: "bar",
        data: {
            labels: labels,
            datasets: [
                {
                    type: "line",
                    label: `Poisson(λ = ${lambda.toFixed(1)})`,
                    data: poisData,
                    borderColor: "#e74c3c",
                    borderWidth: 2.5,
                    pointRadius: 3.5,
                    pointBackgroundColor: "#e74c3c",
                    fill: false,
                    tension: 0.2,
                    order: 0
                },
                {
                    type: "bar",
                    label: `Multinomial cell (n = ${n}, p = ${(lambda / n).toFixed(4)})`,
                    data: binData,
                    backgroundColor: "rgba(52, 152, 219, 0.5)",
                    borderColor: "#3498db",
                    borderWidth: 1,
                    order: 1
                }
            ]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            animation: false,
            scales: {
                x: { title: { display: true, text: "Count x" } },
                y: { title: { display: true, text: "P(X = x)" }, beginAtZero: true }
            }
        }
    });
}

function tryInitHomework10() {
    if (typeof Chart === "undefined" || !document.getElementById("gbmPathsChart") || !document.getElementById("multPoissonChart")) {
        setTimeout(tryInitHomework10, 50);
        return;
    }
    runSdeLab();
    runLimitLab();
}

if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", tryInitHomework10);
} else {
    tryInitHomework10();
}
</script>
{% endraw %}
