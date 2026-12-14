---
layout: page
title: Geometric Brownian Motion, Ornstein–Uhlenbeck & Limit Inequalities
description: Trajectory comparison of GBM and mean-reverting Ornstein–Uhlenbeck SDEs, Multinomial-to-Poisson convergence proof, and proofs of Markov's and Chebyshev's inequalities.
img: assets/img/hmw10.jpg
importance: 10
category: Statistics
permalink: /projects/homework10/
giscus_comments: true
---

This assignment investigates three foundational pillars of stochastic processes and probability bounds:
1. **Continuous-Time Stochastic Processes (GBM vs. Ornstein–Uhlenbeck):** Solving the stochastic differential equations for **Geometric Brownian Motion** and the mean-reverting **Ornstein–Uhlenbeck process** via Itô's lemma, and contrasting their non-stationary versus stationary trajectory dynamics.
2. **Multinomial-to-Poisson Asymptotic Limit:** Proving that as the number of trials $$n \to \infty$$ with fixed arrival rates $$\lambda_j = n p_{j,n}$$, a Multinomial distribution converges to a vector of independent **Poisson($$\lambda_j$$)** random variables.
3. **Concentration Inequalities:** Proving **Markov's** and **Chebyshev's inequalities** via indicator expectations as well as explicit discrete summations and continuous density integrals.

---

### 1. Geometric Brownian Motion vs. Ornstein–Uhlenbeck Processes

#### Standard Wiener Process & Exact SDE Solutions

Let $$\{W_t, \, t \ge 0\}$$ be a standard **Wiener process (Brownian motion)** defined on a filtered probability space $$(\Omega, \mathcal{F}, \{\mathcal{F}_t\}_{t \ge 0}, P)$$, characterized by $$W_0 = 0$$, continuous sample paths almost surely, and independent stationary Gaussian increments $$W_{t+\Delta t} - W_t \sim \mathcal{N}(0, \Delta t)$$.

1. **Geometric Brownian Motion (GBM):**
   GBM models strictly positive quantities (such as asset prices or multiplicative growth processes) whose relative infinitesimal changes are driven by constant drift $$\mu \in \mathbb{R}$$ and volatility $$\sigma > 0$$:
   $$
   dS_t = \mu S_t \, dt + \sigma S_t \, dW_t, \qquad S_0 > 0
   $$
   Applying **Itô's Lemma** to $$f(S_t) = \ln S_t$$ (where $$f'(s) = 1/s$$, $$f''(s) = -1/s^2$$, and $$(dS_t)^2 = \sigma^2 S_t^2 \, dt$$):
   $$
   d(\ln S_t) = \frac{1}{S_t} dS_t - \frac{1}{2 S_t^2}(dS_t)^2 = \left(\mu - \frac{1}{2}\sigma^2\right) dt + \sigma \, dW_t
   $$
   Integrating over $$[0, t]$$ yields the **exact closed-form solution** and exact discrete-time transition on grid $$t_k = k\Delta t$$ with $$Z_k \stackrel{\text{i.i.d.}}{\sim} \mathcal{N}(0, 1)$$:
   $$
   S_t = S_0 \exp\left[\left(\mu - \frac{1}{2}\sigma^2\right) t + \sigma W_t\right], \qquad S_{t_{k+1}} = S_{t_k} \exp\left[\left(\mu - \frac{1}{2}\sigma^2\right)\Delta t + \sigma \sqrt{\Delta t}\, Z_k\right]
   $$
   Because $$\ln(S_t / S_0) \sim \mathcal{N}\left((\mu - \frac{1}{2}\sigma^2)t, \, \sigma^2 t\right)$$, $$S_t$$ is **log-normally distributed** with exponentially growing moments:
   $$
   \mathbb{E}[S_t] = S_0 e^{\mu t}, \qquad \text{Var}(S_t) = S_0^2 e^{2\mu t}\left(e^{\sigma^2 t} - 1\right)
   $$

2. **Mean-Reverting Ornstein–Uhlenbeck (OU) Process:**
   The OU process models physical velocities under friction, interest rates (Vasicek model), and equilibrium-reverting spreads, governed by reversion speed $$\theta > 0$$, long-run equilibrium mean $$\mu_{\text{OU}} \in \mathbb{R}$$, and additive volatility $$\sigma > 0$$:
   $$
   dX_t = \theta (\mu_{\text{OU}} - X_t) \, dt + \sigma \, dW_t, \qquad X_0 \in \mathbb{R}
   $$
   Multiplying by the integrating factor $$e^{\theta t}$$ and applying Itô's product rule gives $$d(e^{\theta t} X_t) = \theta \mu_{\text{OU}} e^{\theta t} \, dt + \sigma e^{\theta t} \, dW_t$$. Integrating from $$0$$ to $$t$$ yields the **exact closed-form solution**:
   $$
   X_t = X_0 e^{-\theta t} + \mu_{\text{OU}}\left(1 - e^{-\theta t}\right) + \sigma \int_0^t e^{-\theta(t - s)} \, dW_s
   $$
   Because the stochastic integral is a linear functional of Brownian increments, $$X_t$$ is **Gaussian at every time $$t > 0$$**, giving an exact discretization without Euler truncation error:
   $$
   X_{t_{k+1}} = X_{t_k} e^{-\theta \Delta t} + \mu_{\text{OU}}\left(1 - e^{-\theta \Delta t}\right) + \sigma \sqrt{\frac{1 - e^{-2\theta \Delta t}}{2\theta}} \, Z_k
   $$
   Its conditional expectation decays exponentially toward $$\mu_{\text{OU}}$$ with half-life $$t_{1/2} = \frac{\ln 2}{\theta}$$, while its variance saturates at a finite equilibrium level:
   $$
   \mathbb{E}[X_t] = X_0 e^{-\theta t} + \mu_{\text{OU}}\left(1 - e^{-\theta t}\right), \qquad \text{Var}(X_t) = \frac{\sigma^2}{2\theta}\left(1 - e^{-2\theta t}\right) \xrightarrow{t \to \infty} \frac{\sigma^2}{2\theta}
   $$

<div class="my-4 p-4 rounded z-depth-1" style="background-color: rgba(128,128,128,0.03); border: 1px solid rgba(150,150,150,0.25);" markdown="0">
    <div class="row align-items-stretch">

        <!-- LEFT: GEOMETRIC BROWNIAN MOTION -->
        <div class="col-md-6 mb-4 mb-md-0 d-flex flex-column justify-content-between border-right-md" style="border-color: rgba(150,150,150,0.2);">
            <div class="text-center mb-2">
                <span class="badge badge-primary px-3 py-2 font-weight-bold" style="background-color: #3498db; font-size: 0.85rem;">
                    GEOMETRIC BROWNIAN MOTION (Sₜ)
                </span>
                <p class="small text-muted mt-2 mb-0">Multiplicative Noise, Positive Support & Exponential Fan-Out</p>
            </div>

            <svg viewBox="0 0 360 205" class="w-100 mt-auto" style="max-height: 205px; display: block; overflow: visible;">
                <!-- Axes -->
                <line x1="45" y1="170" x2="335" y2="170" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <line x1="45" y1="170" x2="45" y2="20" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <text x="330" y="186" fill="currentColor" font-size="11" font-weight="bold">t</text>
                <text x="28" y="25" fill="currentColor" font-size="11" font-weight="bold">Sₜ</text>

                <!-- Exponential envelope -->
                <path d="M 45 130 Q 190 105, 325 25 L 325 162 Q 190 155, 45 130 Z" fill="#3498db" fill-opacity="0.12" />
                <!-- Mean trajectory S0 * exp(mu * t) -->
                <path d="M 45 130 Q 190 112, 325 75" fill="none" stroke="#e74c3c" stroke-width="2.2" stroke-dasharray="5,3" />
                <text x="265" y="65" fill="#e74c3c" font-size="10" font-weight="bold">E[Sₜ] = S₀e^{μt}</text>

                <!-- Sample paths -->
                <polyline points="45,130 90,122 135,105 180,115 225,82 275,60 325,38" fill="none" stroke="#3498db" stroke-width="1.8" />
                <polyline points="45,130 90,136 135,128 180,140 225,134 275,148 325,154" fill="none" stroke="#1abc9c" stroke-width="1.8" />
                <polyline points="45,130 90,118 135,126 180,98 225,108 275,88 325,94" fill="none" stroke="#9b59b6" stroke-width="1.8" />

                <circle cx="45" cy="130" r="4" fill="#2ecc71" />
                <text x="52" y="144" fill="#2ecc71" font-size="10" font-weight="bold">S₀ &gt; 0</text>
            </svg>
        </div>

        <!-- RIGHT: ORNSTEIN-UHLENBECK -->
        <div class="col-md-6 d-flex flex-column justify-content-between pl-md-4">
            <div class="text-center mb-2">
                <span class="badge badge-primary px-3 py-2 font-weight-bold" style="background-color: #9b59b6; font-size: 0.85rem;">
                    ORNSTEIN–UHLENBECK PROCESS (Xₜ)
                </span>
                <p class="small text-muted mt-2 mb-0">Mean Reversion Toward μ_OU & Stationary Variance Band</p>
            </div>

            <svg viewBox="0 0 360 205" class="w-100 mt-auto" style="max-height: 205px; display: block; overflow: visible;">
                <!-- Axes -->
                <line x1="45" y1="170" x2="335" y2="170" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <line x1="45" y1="170" x2="45" y2="20" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <text x="330" y="186" fill="currentColor" font-size="11" font-weight="bold">t</text>
                <text x="28" y="25" fill="currentColor" font-size="11" font-weight="bold">Xₜ</text>

                <!-- Stationary confidence band -->
                <rect x="45" y="62" width="280" height="66" fill="#9b59b6" fill-opacity="0.12" />
                <line x1="45" y1="62" x2="325" y2="62" stroke="#9b59b6" stroke-width="1.2" stroke-dasharray="3,3" />
                <line x1="45" y1="128" x2="325" y2="128" stroke="#9b59b6" stroke-width="1.2" stroke-dasharray="3,3" />

                <!-- Long-run equilibrium mean -->
                <line x1="45" y1="95" x2="325" y2="95" stroke="#e74c3c" stroke-width="2.2" stroke-dasharray="5,3" />
                <text x="260" y="54" fill="#e74c3c" font-size="10" font-weight="bold">Equilibrium μ_OU</text>

                <!-- Sample paths oscillating inside band -->
                <polyline points="45,95 85,72 125,84 165,112 205,88 245,74 285,104 325,90" fill="none" stroke="#9b59b6" stroke-width="1.8" />
                <polyline points="45,95 85,115 125,102 165,78 205,108 245,118 285,84 325,98" fill="none" stroke="#2ecc71" stroke-width="1.8" />
                <polyline points="45,95 85,88 125,118 165,94 205,70 245,96 285,110 325,82" fill="none" stroke="#e67e22" stroke-width="1.8" />

                <circle cx="45" cy="95" r="4" fill="#2ecc71" />
                <text x="52" y="88" fill="#2ecc71" font-size="10" font-weight="bold">X₀</text>
            </svg>
        </div>

    </div>
</div>

#### Trajectory & Structural Comparison

| Characteristic | Geometric Brownian Motion (GBM) | Ornstein–Uhlenbeck (OU) Process |
| :--- | :--- | :--- |
| **Stochastic Differential Equation** | $$dS_t = \mu S_t \, dt + \sigma S_t \, dW_t$$ | $$dX_t = \theta(\mu_{\text{OU}} - X_t) \, dt + \sigma \, dW_t$$ |
| **Drift & Diffusion Structure** | Proportional drift $$\mu S_t$$ and multiplicative diffusion $$\sigma S_t$$ | Restoring linear drift $$\theta(\mu_{\text{OU}} - X_t)$$ and constant additive diffusion $$\sigma$$ |
| **State Space & Boundary** | Strictly positive $$(0, \infty)$$; $$0$$ is an unattainable natural boundary | Entire real line $$(-\infty, \infty)$$; trajectories cross $$\mu_{\text{OU}}$$ infinitely often |
| **Marginal Distribution** | Log-normal: $$\ln S_t \sim \mathcal{N}\left(\ln S_0 + (\mu - \frac{1}{2}\sigma^2)t, \, \sigma^2 t\right)$$ | Gaussian: $$X_t \sim \mathcal{N}\left(X_0 e^{-\theta t} + \mu_{\text{OU}}(1 - e^{-\theta t}), \, \frac{\sigma^2}{2\theta}(1 - e^{-2\theta t})\right)$$ |
| **Long-Run Asymptotics ($$t \to \infty$$)** | **Non-stationary:** variance diverges as $$O(e^{(2\mu + \sigma^2)t})$$; trajectories fan out exponentially | **Strictly stationary & ergodic:** converges in distribution to $$\mathcal{N}\left(\mu_{\text{OU}}, \, \frac{\sigma^2}{2\theta}\right)$$ |
| **Typical Applications** | Equity prices (Black–Scholes), geometric population growth | Vasicek interest rates, commodity/pairs-trading spreads, Brownian particle velocity |

---

### 2. Poisson Distribution as the Limit of the Multinomial Distribution

#### Problem Formulation & Asymptotic Theorem

Consider a sequence of $$n$$ independent trials, where each trial results in one of $$k + 1$$ mutually exclusive categories $$\{C_1, C_2, \dots, C_k, C_0\}$$. Categories $$C_1, \dots, C_k$$ represent rare event types occurring with small probabilities scaled inversely with $$n$$:

$$
p_{j,n} = \frac{\lambda_j}{n}, \qquad j = 1, \dots, k, \qquad \text{and} \qquad p_{0,n} = 1 - \sum_{j=1}^k p_{j,n} = 1 - \frac{\Lambda}{n}
$$

where $$\lambda_1, \dots, \lambda_k > 0$$ are fixed finite parameters, $$\Lambda = \sum_{j=1}^k \lambda_j$$ is the fixed total expected rate, and $$n > \Lambda$$ ensures $$p_{0,n} > 0$$. Let $$\mathbf{X}^{(n)} = (X_{1,n}, \dots, X_{k,n}, X_{0,n}) \sim \text{Multinomial}(n; \, p_{1,n}, \dots, p_{k,n}, p_{0,n})$$.

**Theorem (Multivariate Law of Rare Events):** Fix any non-negative integers $$x_1, \dots, x_k \in \mathbb{Z}_{\ge 0}$$ and let $$s = \sum_{j=1}^k x_j$$. As $$n \to \infty$$ while keeping $$\lambda_1, \dots, \lambda_k$$ fixed:

$$
\lim_{n \to \infty} P\left(X_{1,n} = x_1, \dots, X_{k,n} = x_k\right) = \prod_{j=1}^k \frac{\lambda_j^{x_j} e^{-\lambda_j}}{x_j!}
$$

Consequently, $$(X_{1,n}, \dots, X_{k,n})$$ converges in distribution to a vector of **$$k$$ mutually independent Poisson random variables** $$Y_j \stackrel{\text{indep.}}{\sim} \text{Poisson}(\lambda_j)$$, and the aggregate rare-event count $$S_n = \sum_{j=1}^k X_{j,n}$$ converges in distribution to $$\text{Poisson}(\Lambda)$$ (recovering the classical univariate Binomial-to-Poisson limit when $$k = 1$$).

#### Proof 1: Direct Asymptotic Expansion of the Joint PMF

For any $$n \ge s = \sum_{j=1}^k x_j$$, the joint probability mass function of $$(X_{1,n}, \dots, X_{k,n})$$ is:

$$
P\left(X_{1,n} = x_1, \dots, X_{k,n} = x_k\right) = \frac{n!}{x_1! \, x_2! \cdots x_k! \, (n - s)!} \left(\prod_{j=1}^k p_{j,n}^{x_j}\right) \left(1 - \sum_{j=1}^k p_{j,n}\right)^{n - s}
$$

Substituting $$p_{j,n} = \frac{\lambda_j}{n}$$ and $$\sum_{j=1}^k p_{j,n} = \frac{\Lambda}{n}$$ yields:

$$
\begin{aligned}
P\left(X_{1,n} = x_1, \dots, X_{k,n} = x_k\right) &= \frac{n(n-1)\cdots(n-s+1)}{x_1! \cdots x_k!} \left(\prod_{j=1}^k \frac{\lambda_j^{x_j}}{n^{x_j}}\right) \left(1 - \frac{\Lambda}{n}\right)^{n - s} \\
&= \left(\prod_{j=1}^k \frac{\lambda_j^{x_j}}{x_j!}\right) \cdot \underbrace{\frac{n(n-1)\cdots(n-s+1)}{n^s}}_{A_n} \cdot \underbrace{\left(1 - \frac{\Lambda}{n}\right)^n}_{B_n} \cdot \underbrace{\left(1 - \frac{\Lambda}{n}\right)^{-s}}_{C_n}
\end{aligned}
$$

Evaluating each factor separately as $$n \to \infty$$ (with $$s$$ and $$\Lambda$$ held constant):
1. **Factorial Ratio:** $$A_n = \prod_{m=0}^{s-1} \left(1 - \frac{m}{n}\right) \longrightarrow \prod_{m=0}^{s-1} 1 = 1$$;
2. **Exponential Limit:** $$B_n = \left(1 - \frac{\Lambda}{n}\right)^n \longrightarrow e^{-\Lambda} = \exp\left(-\sum_{j=1}^k \lambda_j\right) = \prod_{j=1}^k e^{-\lambda_j}$$;
3. **Finite-Exponent Remainder:** $$C_n = \left(1 - \frac{\Lambda}{n}\right)^{-s} \longrightarrow 1^{-s} = 1$$.

Multiplying the limits together establishes the exact product of independent Poisson PMFs:

$$
\lim_{n \to \infty} P\left(X_{1,n} = x_1, \dots, X_{k,n} = x_k\right) = \left(\prod_{j=1}^k \frac{\lambda_j^{x_j}}{x_j!}\right) \prod_{j=1}^k e^{-\lambda_j} = \prod_{j=1}^k \frac{\lambda_j^{x_j} e^{-\lambda_j}}{x_j!} \qquad \blacksquare
$$

*(Note on Asymptotic Independence: For finite $$n$$, Multinomial counts exhibit negative covariance $$\text{Cov}(X_{i,n}, X_{j,n}) = -n p_{i,n} p_{j,n} = -\frac{\lambda_i \lambda_j}{n}$$ due to the fixed sample size constraint $$\sum X_{j,n} \le n$$. As $$n \to \infty$$, this covariance vanishes at rate $$O(1/n)$$, decoupling the counts into independent Poisson variables.)*

#### Proof 2: Joint Moment Generating Function (MGF) Convergence

The joint MGF of $$(X_{1,n}, \dots, X_{k,n})$$ evaluated at $$\mathbf{t} = (t_1, \dots, t_k) \in \mathbb{R}^k$$ is:

$$
M_{\mathbf{X}^{(n)}}(t_1, \dots, t_k) = \mathbb{E}\left[\exp\left(\sum_{j=1}^k t_j X_{j,n}\right)\right] = \left(p_{0,n} + \sum_{j=1}^k p_{j,n} e^{t_j}\right)^n = \left(1 + \frac{1}{n}\sum_{j=1}^k \lambda_j (e^{t_j} - 1)\right)^n
$$

Taking the limit as $$n \to \infty$$ via the standard identity $$\lim_{n \to \infty} (1 + z/n)^n = e^z$$:

$$
\lim_{n \to \infty} M_{\mathbf{X}^{(n)}}(t_1, \dots, t_k) = \exp\left(\sum_{j=1}^k \lambda_j (e^{t_j} - 1)\right) = \prod_{j=1}^k \exp\left(\lambda_j (e^{t_j} - 1)\right)
$$

By Lévy's continuity / MGF uniqueness theorem, $$(X_{1,n}, \dots, X_{k,n}) \xrightarrow{d} (Y_1, \dots, Y_k)$$ where $$Y_j \stackrel{\text{indep.}}{\sim} \text{Poisson}(\lambda_j)$$. $$\blacksquare$$

---

### 3. Proofs of Markov's and Chebyshev's Inequalities

#### Markov's Inequality (Unified, Discrete & Continuous Proofs)

**Theorem (Markov's Inequality):** Let $$X$$ be a non-negative random variable ($$P(X \ge 0) = 1$$) with finite expectation $$\mathbb{E}[X] < \infty$$. Then for every real threshold $$a > 0$$:

$$
P(X \ge a) \le \frac{\mathbb{E}[X]}{a}
$$

**Proof 1 (Indicator Random Variable — Unified Measure-Theoretic Argument):**
Define the indicator random variable $$\mathbf{1}_{\{X \ge a\}}$$, which equals $$1$$ if $$X(\omega) \ge a$$ and $$0$$ otherwise. Because $$X \ge 0$$ almost surely and $$a > 0$$, the pointwise inequality

$$
a \, \mathbf{1}_{\{X \ge a\}}(\omega) \le X(\omega)
$$

holds for all $$\omega$$ outside a null set (when $$X(\omega) \ge a$$, the left-hand side is $$a \le X(\omega)$$; when $$0 \le X(\omega) < a$$, the left-hand side is $$0 \le X(\omega)$$). By monotonicity and linearity of expectation:

$$
a \, P(X \ge a) = a \, \mathbb{E}\left[\mathbf{1}_{\{X \ge a\}}\right] = \mathbb{E}\left[a \, \mathbf{1}_{\{X \ge a\}}\right] \le \mathbb{E}[X] \implies P(X \ge a) \le \frac{\mathbb{E}[X]}{a} \qquad \blacksquare
$$

**Proof 2 (Explicit Extension to Discrete PMFs & Continuous PDFs):**
* **Discrete Distribution:** Suppose $$X$$ takes values in a countable set $$\mathcal{X} \subseteq [0, \infty)$$ with PMF $$p_X(x) = P(X = x)$$. Partitioning $$\mathcal{X}$$ at $$a > 0$$:
  $$
  \mathbb{E}[X] = \sum_{x \in \mathcal{X}} x \, p_X(x) = \sum_{x < a} x \, p_X(x) + \sum_{x \ge a} x \, p_X(x) \ge 0 + \sum_{x \ge a} a \, p_X(x) = a \sum_{x \ge a} p_X(x) = a \, P(X \ge a)
  $$
* **Continuous Distribution:** Suppose $$X$$ admits a probability density function $$f_X(x)$$ supported on $$[0, \infty)$$. Splitting the expectation integral at $$a > 0$$ and using $$x \, f_X(x) \ge 0$$ on $$[0, a)$$ and $$x \, f_X(x) \ge a \, f_X(x)$$ on $$[a, \infty)$$:
  $$
  \mathbb{E}[X] = \int_0^{\infty} x \, f_X(x) \, dx = \int_0^a x \, f_X(x) \, dx + \int_a^{\infty} x \, f_X(x) \, dx \ge 0 + \int_a^{\infty} a \, f_X(x) \, dx = a \int_a^{\infty} f_X(x) \, dx = a \, P(X \ge a)
  $$

Dividing both sides by $$a > 0$$ yields $$P(X \ge a) \le \frac{\mathbb{E}[X]}{a}$$ in both cases. $$\blacksquare$$

#### Chebyshev's Inequality & Continuous Integral Extension

**Theorem (Chebyshev's Inequality):** Let $$Y$$ be any real-valued random variable with finite mean $$\mu = \mathbb{E}[Y]$$ and finite variance $$\sigma^2 = \text{Var}(Y) = \mathbb{E}[(Y - \mu)^2] < \infty$$. Then for every $$\varepsilon > 0$$ (or equivalently $$\varepsilon = k\sigma$$ for $$k > 0$$):

$$
P\left(|Y - \mu| \ge \varepsilon\right) \le \frac{\sigma^2}{\varepsilon^2} \qquad \Longleftrightarrow \qquad P\left(|Y - \mu| \ge k\sigma\right) \le \frac{1}{k^2}
$$

**Proof (Via Markov's Inequality):**
Define the non-negative random variable $$X = (Y - \mu)^2 \ge 0$$, whose expectation is $$\mathbb{E}[X] = \mathbb{E}[(Y - \mu)^2] = \sigma^2 < \infty$$. Since the function $$u \mapsto u^2$$ is strictly increasing on $$[0, \infty)$$, the events $$\{|Y - \mu| \ge \varepsilon\}$$ and $$\{(Y - \mu)^2 \ge \varepsilon^2\}$$ are identical. Applying Markov's inequality to $$X = (Y - \mu)^2$$ with threshold $$a = \varepsilon^2 > 0$$ gives:

$$
P\left(|Y - \mu| \ge \varepsilon\right) = P\left((Y - \mu)^2 \ge \varepsilon^2\right) \le \frac{\mathbb{E}[(Y - \mu)^2]}{\varepsilon^2} = \frac{\sigma^2}{\varepsilon^2} \qquad \blacksquare
$$

**Direct Continuous Density Proof:**
If $$Y$$ is a continuous random variable on $$\mathbb{R}$$ with PDF $$f_Y(y)$$, restricting the variance integral to the tail region $$\{y \in \mathbb{R} : |y - \mu| \ge \varepsilon\}$$ gives:

$$
\sigma^2 = \int_{-\infty}^{+\infty} (y - \mu)^2 f_Y(y) \, dy \ge \int_{|y - \mu| \ge \varepsilon} (y - \mu)^2 f_Y(y) \, dy \ge \varepsilon^2 \int_{|y - \mu| \ge \varepsilon} f_Y(y) \, dy = \varepsilon^2 \, P\left(|Y - \mu| \ge \varepsilon\right)
$$

Dividing by $$\varepsilon^2 > 0$$ recovers $$P(|Y - \mu| \ge \varepsilon) \le \sigma^2 / \varepsilon^2$$. (In particular, setting $$Y = \bar{X}_n$$ yields $$P(|\bar{X}_n - \mu| \ge \varepsilon) \le \frac{\sigma^2}{n\varepsilon^2} \to 0$$, proving the Weak Law of Large Numbers.) $$\blacksquare$$

---

### 4. Interactive Stochastic SDE & Multinomial-to-Poisson Lab

<div class="card py-4 my-4 z-depth-1" style="background-color: transparent; border: 1px solid rgba(150,150,150,0.3);" markdown="0">
    <h5 class="text-center mb-4 font-weight-bold">Interactive SDE Trajectory Comparison & Multinomial Limit Suite</h5>

    <!-- PART A: GBM VS ORNSTEIN-UHLENBECK SIMULATOR -->
    <div class="px-4 mb-5">
        <h5 class="font-weight-bold text-center mb-3" style="color: #3498db;">1. Geometric Brownian Motion (Sₜ) vs. Ornstein–Uhlenbeck (Xₜ) Trajectory Simulator</h5>

        <!-- Controls Row 1 -->
        <div class="row justify-content-center mb-3">
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">GBM Drift (μ): <span id="sdeMuVal" style="color: #3498db;">0.15</span></label>
                <input type="range" id="sdeMuRange" class="custom-range" min="-0.20" max="0.40" step="0.05" value="0.15" oninput="document.getElementById('sdeMuVal').innerText = parseFloat(this.value).toFixed(2); runSdeLab();">
            </div>
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">OU Reversion (θ): <span id="sdeThetaVal" style="color: #9b59b6;">1.50</span></label>
                <input type="range" id="sdeThetaRange" class="custom-range" min="0.20" max="5.00" step="0.20" value="1.50" oninput="document.getElementById('sdeThetaVal').innerText = parseFloat(this.value).toFixed(2); runSdeLab();">
            </div>
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Shared Volatility (σ): <span id="sdeSigmaVal" style="color: #e67e22;">0.30</span></label>
                <input type="range" id="sdeSigmaRange" class="custom-range" min="0.05" max="0.70" step="0.05" value="0.30" oninput="document.getElementById('sdeSigmaVal').innerText = parseFloat(this.value).toFixed(2); runSdeLab();">
            </div>
            <div class="col-md-3 text-center">
                <label class="font-weight-bold d-block text-center">Time Horizon (T): <span id="sdeTVal" style="color: #2ecc71;">5.0</span></label>
                <input type="range" id="sdeTRange" class="custom-range" min="1.0" max="10.0" step="1.0" value="5.0" oninput="document.getElementById('sdeTVal').innerText = parseFloat(this.value).toFixed(1); runSdeLab();">
            </div>
        </div>

        <!-- Controls Row 2 -->
        <div class="d-flex justify-content-center mb-3">
            <button type="button" class="btn btn-sm btn-outline-primary px-4" onclick="runSdeLab()">Simulate New Coupled Wiener Paths (S₀ = X₀ = 1.0, μ_OU = 1.0)</button>
        </div>

        <!-- Terminal Moments Comparison Table -->
        <div class="table-responsive my-3">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">Stochastic Process</th>
                        <th class="text-center">Empirical Mean at T</th>
                        <th class="text-center">Theoretical Mean E[·]</th>
                        <th class="text-center">Empirical Variance at T</th>
                        <th class="text-center">Theoretical Variance Var(·)</th>
                        <th class="text-center">Asymptotic Regime</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #3498db;">Geometric Brownian Motion (S_T)</td>
                        <td id="gbmEmpMean" class="font-weight-bold text-center">-</td>
                        <td id="gbmTheoMean" class="text-center">-</td>
                        <td id="gbmEmpVar" class="font-weight-bold text-center">-</td>
                        <td id="gbmTheoVar" class="text-center">-</td>
                        <td class="text-center">Non-Stationary (Log-Normal)</td>
                    </tr>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #9b59b6;">Ornstein–Uhlenbeck (X_T)</td>
                        <td id="ouEmpMean" class="font-weight-bold text-center">-</td>
                        <td id="ouTheoMean" class="text-center">-</td>
                        <td id="ouEmpVar" class="font-weight-bold text-center">-</td>
                        <td id="ouTheoVar" class="text-center">-</td>
                        <td id="ouStatVar" class="text-center">-</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- Side-by-Side Trajectory Charts -->
        <div class="row mt-4">
            <div class="col-md-6 mb-4">
                <h6 class="font-weight-bold text-center mb-3">Geometric Brownian Motion Sₜ (Exponential Growth & Fan-Out)</h6>
                <div style="position: relative; width: 100%; height: 270px;">
                    <canvas id="gbmPathsChart"></canvas>
                </div>
            </div>
            <div class="col-md-6 mb-4">
                <h6 class="font-weight-bold text-center mb-3">Ornstein–Uhlenbeck Xₜ (Mean Reversion & Stationary Band)</h6>
                <div style="position: relative; width: 100%; height: 270px;">
                    <canvas id="ouPathsChart"></canvas>
                </div>
            </div>
        </div>
    </div>

    <hr class="w-75 mx-auto mb-5" style="border-color: rgba(150,150,150,0.25);">

    <!-- PART B: MULTINOMIAL -> POISSON LIMIT & MARKOV/CHEBYSHEV BOUNDS -->
    <div class="px-4 mb-2">
        <h5 class="font-weight-bold text-center mb-3" style="color: #9b59b6;">2. Multinomial → Poisson(λ) Limit & Markov / Chebyshev Inequality Verifier</h5>

        <!-- Controls Row -->
        <div class="row justify-content-center mb-3">
            <div class="col-md-4 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Multinomial Trials (n): <span id="multNVal" style="color: #3498db;">40</span></label>
                <input type="range" id="multNRange" class="custom-range" min="10" max="500" step="5" value="40" oninput="document.getElementById('multNVal').innerText = this.value; runLimitLab();">
            </div>
            <div class="col-md-4 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Fixed Rate (λ = n·p): <span id="multLambdaVal" style="color: #9b59b6;">3.0</span></label>
                <input type="range" id="multLambdaRange" class="custom-range" min="0.5" max="8.0" step="0.5" value="3.0" oninput="document.getElementById('multLambdaVal').innerText = parseFloat(this.value).toFixed(1); runLimitLab();">
            </div>
            <div class="col-md-4 text-center">
                <label class="font-weight-bold d-block text-center">Chebyshev Deviation (k·σ): <span id="chebKVal" style="color: #e67e22;">2.0</span></label>
                <input type="range" id="chebKRange" class="custom-range" min="1.1" max="4.0" step="0.1" value="2.0" oninput="document.getElementById('chebKVal').innerText = parseFloat(this.value).toFixed(1); runLimitLab();">
            </div>
        </div>

        <!-- Convergence & Inequality Bounds Table -->
        <div class="table-responsive my-3">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">Category Prob. p = λ/n</th>
                        <th class="text-center">Multinomial Var λ(1 − λ/n)</th>
                        <th class="text-center">Total Variation Distance</th>
                        <th class="text-center">Exact Tail P(|X − λ| ≥ kσ)</th>
                        <th class="text-center">Chebyshev Bound (1 / k²)</th>
                        <th class="text-center">Markov Bound P(X ≥ λ + kσ)</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td id="multProbP" class="text-center">-</td>
                        <td id="multVarVal" class="text-center" style="color: #3498db; font-weight: bold;">-</td>
                        <td id="multTvDist" class="font-weight-bold text-center" style="color: #2ecc71;">-</td>
                        <td id="chebExactTail" class="font-weight-bold text-center" style="color: #9b59b6;">-</td>
                        <td id="chebUpperBound" class="font-weight-bold text-center" style="color: #e67e22;">-</td>
                        <td id="markovUpperBound" class="text-center">-</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- PMF Comparison Chart -->
        <div class="row justify-content-center mt-4">
            <div class="col-lg-10">
                <h6 class="font-weight-bold text-center mb-3">Multinomial Marginal PMF (n trials, p = λ/n) vs. Limiting Poisson(λ) PMF</h6>
                <div style="position: relative; width: 100%; height: 280px;">
                    <canvas id="multPoissonChart"></canvas>
                </div>
            </div>
        </div>

        <!-- Insight Box -->
        <div class="mt-3">
            <div id="limitInsightBox" class="p-3 rounded text-center" style="background-color: rgba(128,128,128,0.07); border-top: 3px solid #9b59b6;">
                Initializing Multinomial-to-Poisson convergence analyzer...
            </div>
        </div>
    </div>
</div>

<!-- Interactive Scripts -->
{% raw %}
<script src="[https://cdn.jsdelivr.net/npm/chart.js](https://cdn.jsdelivr.net/npm/chart.js)"></script>
<script>
let gbmPathsChartInstance = null;
let ouPathsChartInstance = null;
let multPoissonChartInstance = null;

// --- PART 1: GBM VS ORNSTEIN-UHLENBECK SIMULATOR ---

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
    const X0 = 1.0;
    const muOu = 1.0;
    const steps = 120;
    const dt = T / steps;
    const sqrtDt = Math.sqrt(dt);

    const M = 400; // Monte Carlo ensemble for terminal moments
    const numPlotPaths = 8;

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
            // Exact GBM update
            sCurr = sCurr * Math.exp((muGbm - 0.5 * sigma * sigma) * dt + sigma * sqrtDt * z);
            // Exact OU transition update driven by the same Wiener shock z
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
        const variance = arr.reduce((a, b) => a + Math.pow(b - mean, 2), 0) / Math.max(1, arr.length - 1);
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
    document.getElementById("ouStatVar").innerText = `Stationary Var = ${ouStatVar.toFixed(4)}`;

    renderSdeCharts(steps, dt, S0, muGbm, X0, muOu, theta, sigma, gbmPlotPaths, ouPlotPaths);
}

function renderSdeCharts(steps, dt, S0, muGbm, X0, muOu, theta, sigma, gbmPaths, ouPaths) {
    if (typeof Chart === "undefined") return;

    const tLabels = [];
    const gbmMeanCurve = [];
    const gbmUpper = [];
    const gbmLower = [];

    const ouMeanCurve = [];
    const ouUpper = [];
    const ouLower = [];

    for (let k = 0; k <= steps; k++) {
        const t = k * dt;
        tLabels.push(t.toFixed(2));

        // GBM theoretical mean and 95% log-normal quantiles
        gbmMeanCurve.push(S0 * Math.exp(muGbm * t));
        const logMean = Math.log(S0) + (muGbm - 0.5 * sigma * sigma) * t;
        const logSd = sigma * Math.sqrt(t);
        gbmUpper.push(Math.exp(logMean + 1.96 * logSd));
        gbmLower.push(Math.exp(logMean - 1.96 * logSd));

        // OU theoretical mean and 95% Gaussian quantiles
        const mOu = X0 * Math.exp(-theta * t) + muOu * (1.0 - Math.exp(-theta * t));
        const sdOu = Math.sqrt((sigma * sigma / (2.0 * theta)) * (1.0 - Math.exp(-2.0 * theta * t)));
        ouMeanCurve.push(mOu);
        ouUpper.push(mOu + 1.96 * sdOu);
        ouLower.push(mOu - 1.96 * sdOu);
    }

    const palette = ["#3498db", "#9b59b6", "#2ecc71", "#e67e22", "#1abc9c", "#f1c40f", "#e84393", "#00cec9"];

    // Chart 1: GBM
    const gbmDatasets = gbmPaths.map((p, idx) => ({
        label: `Path ${idx + 1}`,
        data: p,
        borderColor: palette[idx % palette.length],
        borderWidth: 1.5,
        pointRadius: 0,
        fill: false
    }));
    gbmDatasets.push(
        {
            label: "Theoretical Mean E[Sₜ]",
            data: gbmMeanCurve,
            borderColor: "#e74c3c",
            borderWidth: 2.3,
            borderDash: [5, 4],
            pointRadius: 0,
            fill: false
        },
        {
            label: "95% Upper Quantile",
            data: gbmUpper,
            borderColor: "rgba(150,150,150,0.55)",
            borderWidth: 1.2,
            borderDash: [3, 3],
            pointRadius: 0,
            fill: false
        },
        {
            label: "95% Lower Quantile",
            data: gbmLower,
            borderColor: "rgba(150,150,150,0.55)",
            borderWidth: 1.2,
            borderDash: [3, 3],
            pointRadius: 0,
            fill: false
        }
    );

    const ctxGbm = document.getElementById("gbmPathsChart").getContext("2d");
    if (gbmPathsChartInstance) gbmPathsChartInstance.destroy();
    gbmPathsChartInstance = new Chart(ctxGbm, {
        type: "line",
        data: { labels: tLabels, datasets: gbmDatasets },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: { legend: { display: false } },
            scales: {
                x: { title: { display: true, text: "Time (t)" } },
                y: { title: { display: true, text: "Process Value Sₜ" } }
            }
        }
    });

    // Chart 2: OU
    const ouDatasets = ouPaths.map((p, idx) => ({
        label: `Path ${idx + 1}`,
        data: p,
        borderColor: palette[idx % palette.length],
        borderWidth: 1.5,
        pointRadius: 0,
        fill: false
    }));
    ouDatasets.push(
        {
            label: "Equilibrium Mean μ_OU",
            data: ouMeanCurve,
            borderColor: "#e74c3c",
            borderWidth: 2.3,
            borderDash: [5, 4],
            pointRadius: 0,
            fill: false
        },
        {
            label: "+1.96 SD Band",
            data: ouUpper,
            borderColor: "rgba(150,150,150,0.55)",
            borderWidth: 1.2,
            borderDash: [3, 3],
            pointRadius: 0,
            fill: false
        },
        {
            label: "-1.96 SD Band",
            data: ouLower,
            borderColor: "rgba(150,150,150,0.55)",
            borderWidth: 1.2,
            borderDash: [3, 3],
            pointRadius: 0,
            fill: false
        }
    );

    const ctxOu = document.getElementById("ouPathsChart").getContext("2d");
    if (ouPathsChartInstance) ouPathsChartInstance.destroy();
    ouPathsChartInstance = new Chart(ctxOu, {
        type: "line",
        data: { labels: tLabels, datasets: ouDatasets },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: { legend: { display: false } },
            scales: {
                x: { title: { display: true, text: "Time (t)" } },
                y: { title: { display: true, text: "Process Value Xₜ" } }
            }
        }
    });
}

// --- PART 2: MULTINOMIAL -> POISSON LIMIT & CHEBYSHEV/MARKOV BOUNDS ---

function runLimitLab() {
    const nEl = document.getElementById("multNRange");
    if (!nEl) return;

    const n = parseInt(nEl.value, 10);
    const lambda = parseFloat(document.getElementById("multLambdaRange").value);
    const kCheb = parseFloat(document.getElementById("chebKRange").value);

    const p = Math.min(0.99, lambda / n);
    const maxK = Math.min(n, Math.max(15, Math.ceil(lambda + 4.5 * Math.sqrt(lambda))));

    const xLabels = [];
    const multPmfs = [];
    const poisPmfs = [];

    // Compute exact Binomial/Multinomial marginal PMF iteratively: P(0) = (1-p)^n
    let pMult = Math.pow(1.0 - p, n);
    let pPois = Math.exp(-lambda);
    let tvSum = 0.0;

    // Also compute exact tail probabilities for Chebyshev & Markov on Poisson(lambda)
    const sigma = Math.sqrt(lambda);
    const eps = kCheb * sigma;
    const markovThresh = lambda + eps;
    let exactChebTail = 0.0;

    const fullLimit = Math.max(maxK, Math.ceil(lambda + 8 * sigma));
    let pm = Math.pow(1.0 - p, n);
    let pp = Math.exp(-lambda);

    for (let x = 0; x <= fullLimit; x++) {
        if (x <= maxK) {
            xLabels.push(x);
            multPmfs.push(pm);
            poisPmfs.push(pp);
        }
        tvSum += Math.abs(pm - pp);
        if (Math.abs(x - lambda) >= eps) {
            exactChebTail += pp;
        }

        // Next step x -> x + 1
        pm = x < n ? pm * ((n - x) / (x + 1)) * (p / (1.0 - p)) : 0.0;
        pp = pp * (lambda / (x + 1));
    }

    const tvDistance = 0.5 * tvSum;
    const leCamBound = (lambda * lambda) / n;
    const chebBound = 1.0 / (kCheb * kCheb);
    const markovBound = lambda / markovThresh;

    document.getElementById("multProbP").innerText = p.toFixed(5);
    document.getElementById("multVarVal").innerText = (n * p * (1.0 - p)).toFixed(4);
    document.getElementById("multTvDist").innerText = tvDistance.toFixed(5);
    document.getElementById("chebExactTail").innerText = exactChebTail.toFixed(5);
    document.getElementById("chebUpperBound").innerText = chebBound.toFixed(4);
    document.getElementById("markovUpperBound").innerText = markovBound.toFixed(4);

    const insightBox = document.getElementById("limitInsightBox");
    if (insightBox) {
        insightBox.innerHTML = `<strong>Asymptotic & Concentration Summary:</strong> With <em>n</em> = ${n} trials and fixed rate <em>λ</em> = ${lambda.toFixed(1)} (<em>p</em> = ${p.toFixed(4)}), the Total Variation distance between the Multinomial marginal and <strong>Poisson(${lambda.toFixed(1)})</strong> is <strong>${tvDistance.toFixed(5)}</strong> (bounded by Le Cam's inequality <em>λ²/n</em> = ${leCamBound.toFixed(5)}). For <em>k</em> = ${kCheb.toFixed(1)} SDs, the exact tail probability <em>P(|X − λ| ≥ kσ) = ${exactChebTail.toFixed(5)}</em> strictly obeys Chebyshev's bound (<em>1/k²</em> = ${chebBound.toFixed(4)}) and Markov's bound (<em>λ/(λ + kσ)</em> = ${markovBound.toFixed(4)}).`;
    }

    renderMultPoissonChart(xLabels, multPmfs, poisPmfs, n, lambda);
}

function renderMultPoissonChart(labels, multData, poisData, n, lambda) {
    if (typeof Chart === "undefined") return;

    const ctx = document.getElementById("multPoissonChart").getContext("2d");
    if (multPoissonChartInstance) multPoissonChartInstance.destroy();

    multPoissonChartInstance = new Chart(ctx, {
        data: {
            labels: labels,
            datasets: [
                {
                    type: "line",
                    label: `Limiting Poisson(λ = ${lambda.toFixed(1)}) PMF`,
                    data: poisData,
                    borderColor: "#e74c3c",
                    borderWidth: 2.5,
                    pointRadius: 3.5,
                    pointBackgroundColor: "#e74c3c",
                    fill: false,
                    tension: 0.2
                },
                {
                    type: "bar",
                    label: `Multinomial Marginal (n = ${n}, p = ${(lambda / n).toFixed(4)})`,
                    data: multData,
                    backgroundColor: "rgba(52, 152, 219, 0.5)",
                    borderColor: "#3498db",
                    borderWidth: 1
                }
            ]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            scales: {
                x: { title: { display: true, text: "Event Count (x)" } },
                y: { title: { display: true, text: "Probability Mass P(X = x)" }, beginAtZero: true }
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
