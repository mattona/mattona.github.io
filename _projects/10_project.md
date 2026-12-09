---
layout: page
title: Poisson Processes, Cauchy–Schwarz & Parabolic Regression
description: Simulation and analytical proofs for homogeneous Poisson processes, Cauchy–Schwarz and Hölder inequalities, and quadratic OLS regression vs. R².
img: assets/img/hmw9.jpg
importance: 9
category: Statistics
permalink: /projects/homework9/
---

This assignment addresses three interconnected topics in stochastic modeling, functional inequalities, and least-squares estimation:
1. **Homogeneous Poisson Process (HPP):** Simulating event trajectories at rate $$\lambda$$, deriving and proving the theoretical distributions of interarrival times ($$\text{Exponential}(\lambda)$$) and arrival times ($$\text{Erlang}(n, \lambda)$$), and comparing empirical histograms against analytical densities.
2. **Cauchy–Schwarz & Hölder Inequalities:** Proving $$\lvert\mathbf{x} \cdot \mathbf{y}\rvert \le \lVert\mathbf{x}\rVert_2 \lVert\mathbf{y}\rVert_2$$ to establish the normalization $$r \in [-1, 1]$$ of Pearson's correlation coefficient, together with its $$\ell^p$$–$$\ell^q$$ generalization via Young's inequality.
3. **Parabolic (Quadratic) OLS Regression & $$R^2$$:** Solving the $$3 \times 3$$ normal equations for $$\hat{y} = \beta_0 + \beta_1 x + \beta_2 x^2$$, contrasting $$R^2_{\text{quad}}$$ against the linear case, and determining the exact algebraic conditions under which $$R^2_{\text{quad}}$$ coincides with $$r_{XY}^2$$.

---

### 1. Homogeneous Poisson Process: Simulation & Theoretical Proofs

#### Axiomatic Definition & Inverse-Transform Simulation

A counting process $$\{N(t), \, t \ge 0\}$$ is a **homogeneous Poisson process (HPP)** with rate (intensity) $$\lambda > 0$$ if:
1. $$N(0) = 0$$;
2. **Independent increments:** For any $$0 \le t_0 < t_1 < \dots < t_k$$, the increments $$N(t_1)-N(t_0), \dots, N(t_k)-N(t_{k-1})$$ are mutually independent;
3. **Stationary Poisson increments:** For all $$s \ge 0$$ and $$t > 0$$, the number of events in $$(s, s+t]$$ satisfies:

   $$
   P\left(N(s + t) - N(s) = k\right) = \frac{(\lambda t)^k e^{-\lambda t}}{k!}, \qquad k = 0, 1, 2, \dots
   $$

   with expectation $$\mathbb{E}[N(t)] = \lambda t$$ and variance $$\text{Var}(N(t)) = \lambda t$$.

Let $$S_0 = 0$$ and let $$S_n = \inf\{t \ge 0 : N(t) \ge n\}$$ denote the **$$n$$-th arrival time** (for $$n \ge 1$$), while $$T_n = S_n - S_{n-1}$$ denotes the **$$n$$-th interarrival time**. To simulate exact trajectories on $$[0, T_{\max}]$$, we draw independent uniforms $$U_n \sim \text{Uniform}(0, 1)$$ and generate exponential interarrivals via inverse CDF sampling:

$$
T_n = -\frac{1}{\lambda}\ln(1 - U_n), \qquad S_n = \sum_{i=1}^n T_i, \qquad N(t) = \sum_{n=1}^{\infty} \mathbf{1}_{\{S_n \le t\}}
$$

<div class="my-4 p-4 rounded z-depth-1" style="background-color: rgba(128,128,128,0.03); border: 1px solid rgba(150,150,150,0.25);" markdown="0">
    <div class="text-center mb-2">
        <span class="badge badge-primary px-3 py-2 font-weight-bold" style="background-color: #3498db; font-size: 0.85rem;">
            DUALITY BETWEEN INTERARRIVALS (Tᵢ), ARRIVAL TIMES (Sₙ) & COUNTING PROCESS N(t)
        </span>
        <p class="small text-muted mt-2 mb-0">Fundamental Equivalence: {Sₙ ≤ t} ⇔ {N(t) ≥ n}</p>
    </div>

    <svg viewBox="0 0 760 215" class="w-100" style="max-height: 215px; display: block; overflow: visible;">
        <!-- Axes -->
        <line x1="65" y1="165" x2="710" y2="165" stroke="currentColor" stroke-opacity="0.45" stroke-width="2" />
        <line x1="65" y1="165" x2="65" y2="20" stroke="currentColor" stroke-opacity="0.45" stroke-width="2" />
        <text x="705" y="185" fill="currentColor" font-size="12" font-weight="bold">Time t</text>
        <text x="38" y="26" fill="currentColor" font-size="12" font-weight="bold">N(t)</text>

        <!-- Y ticks -->
        <text x="50" y="168" fill="currentColor" font-size="11" text-anchor="end">0</text>
        <text x="50" y="133" fill="currentColor" font-size="11" text-anchor="end">1</text>
        <text x="50" y="98" fill="currentColor" font-size="11" text-anchor="end">2</text>
        <text x="50" y="63" fill="currentColor" font-size="11" text-anchor="end">3</text>

        <!-- Step Function N(t), right-continuous: closed dot = value taken at the jump -->
        <line x1="65" y1="165" x2="195" y2="165" stroke="#3498db" stroke-width="3" />
        <circle cx="195" cy="165" r="4" fill="none" stroke="#3498db" stroke-width="2" />
        <circle cx="195" cy="130" r="4.5" fill="#3498db" />
        <line x1="195" y1="130" x2="360" y2="130" stroke="#3498db" stroke-width="3" />
        <circle cx="360" cy="130" r="4" fill="none" stroke="#3498db" stroke-width="2" />
        <circle cx="360" cy="95" r="4.5" fill="#3498db" />
        <line x1="360" y1="95" x2="565" y2="95" stroke="#3498db" stroke-width="3" />
        <circle cx="565" cy="95" r="4" fill="none" stroke="#3498db" stroke-width="2" />
        <circle cx="565" cy="60" r="4.5" fill="#3498db" />
        <line x1="565" y1="60" x2="690" y2="60" stroke="#3498db" stroke-width="3" />

        <!-- Vertical dashed drop lines for S1, S2, S3 -->
        <line x1="195" y1="130" x2="195" y2="165" stroke="#9b59b6" stroke-width="1.5" stroke-dasharray="4,3" />
        <line x1="360" y1="95" x2="360" y2="165" stroke="#9b59b6" stroke-width="1.5" stroke-dasharray="4,3" />
        <line x1="565" y1="60" x2="565" y2="165" stroke="#9b59b6" stroke-width="1.5" stroke-dasharray="4,3" />

        <!-- Arrival labels S1, S2, S3 -->
        <text x="195" y="183" fill="#9b59b6" font-size="11" font-weight="bold" text-anchor="middle">S₁</text>
        <text x="360" y="183" fill="#9b59b6" font-size="11" font-weight="bold" text-anchor="middle">S₂</text>
        <text x="565" y="183" fill="#9b59b6" font-size="11" font-weight="bold" text-anchor="middle">S₃</text>

        <!-- Interarrival brackets T1, T2, T3 -->
        <line x1="68" y1="200" x2="192" y2="200" stroke="#2ecc71" stroke-width="2" />
        <text x="130" y="213" fill="#2ecc71" font-size="10" font-weight="bold" text-anchor="middle">T₁ ~ Exp(λ)</text>

        <line x1="198" y1="200" x2="357" y2="200" stroke="#2ecc71" stroke-width="2" />
        <text x="277" y="213" fill="#2ecc71" font-size="10" font-weight="bold" text-anchor="middle">T₂ ~ Exp(λ)</text>

        <line x1="363" y1="200" x2="562" y2="200" stroke="#2ecc71" stroke-width="2" />
        <text x="462" y="213" fill="#2ecc71" font-size="10" font-weight="bold" text-anchor="middle">T₃ ~ Exp(λ)</text>

        <!-- Reference threshold t -->
        <line x1="485" y1="30" x2="485" y2="165" stroke="#e67e22" stroke-width="1.8" stroke-dasharray="5,3" />
        <text x="485" y="24" fill="#e67e22" font-size="11" font-weight="bold" text-anchor="middle">t (here S₂ ≤ t &lt; S₃ ⇔ N(t) = 2)</text>
    </svg>
</div>

#### Theorem 1 & Proof: Distribution of Interarrival Times $$T_n$$

**Theorem 1:** In a homogeneous Poisson process of rate $$\lambda > 0$$, the interarrival times $$T_1, T_2, \dots$$ are **independent and identically distributed** exponential random variables with rate $$\lambda$$:

$$
T_n \stackrel{\text{i.i.d.}}{\sim} \text{Exponential}(\lambda), \qquad f_T(t) = \lambda e^{-\lambda t}\mathbf{1}_{\{t \ge 0\}}, \qquad \mathbb{E}[T_n] = \frac{1}{\lambda}, \quad \text{Var}(T_n) = \frac{1}{\lambda^2}
$$

**Proof:**
1. **First Interarrival Time $$T_1$$:** For any $$t \ge 0$$, the first arrival occurs strictly after time $$t$$ if and only if zero events occur in $$[0, t]$$:

   $$
   P(T_1 > t) = P(N(t) = 0) = \frac{(\lambda t)^0 e^{-\lambda t}}{0!} = e^{-\lambda t}
   $$

   Therefore, $$F_{T_1}(t) = 1 - P(T_1 > t) = 1 - e^{-\lambda t}$$ for $$t \ge 0$$, and differentiating gives $$f_{T_1}(t) = \lambda e^{-\lambda t}$$.
2. **Subsequent Interarrival Times $$T_n$$ ($$n \ge 2$$) & Independence:** Condition on the previous arrival times $$S_1 = s_1, \dots, S_{n-1} = s_{n-1}$$ (with $$0 < s_1 < \dots < s_{n-1}$$). By definition, $$T_n > t$$ if and only if no events occur in the interval $$(s_{n-1}, s_{n-1} + t]$$:

   $$
   \begin{aligned}
   P\left(T_n > t \mid S_1 = s_1, \dots, S_{n-1} = s_{n-1}\right) &= P\left(N(s_{n-1} + t) - N(s_{n-1}) = 0 \mid S_1 = s_1, \dots, S_{n-1} = s_{n-1}\right) \\
   &= P\left(N(s_{n-1} + t) - N(s_{n-1}) = 0\right) \qquad \text{(by independent increments)} \\
   &= P\left(N(t) = 0\right) = e^{-\lambda t} \qquad \text{(by stationary increments)}
   \end{aligned}
   $$

   Because this conditional survival function depends neither on $$(s_1, \dots, s_{n-1})$$ nor on $$n$$, $$T_n$$ is independent of $$(T_1, \dots, T_{n-1})$$ and follows $$\text{Exponential}(\lambda)$$. $$\blacksquare$$

   *(Remark on rigor: the event $$\{S_1 = s_1, \dots, S_{n-1} = s_{n-1}\}$$ has probability zero, so the conditioning is meant in the sense of regular conditional probabilities. Equivalently, one uses that $$S_{n-1}$$ is a stopping time and that the process restarted at $$S_{n-1}$$ is again an HPP independent of the past.)*

#### Theorem 2 & Proof: Distribution of Arrival Times $$S_n$$

**Theorem 2:** For every integer $$n \ge 1$$, the $$n$$-th arrival time $$S_n = \sum_{i=1}^n T_i$$ follows an **Erlang (Gamma) distribution** with shape parameter $$n$$ and rate $$\lambda$$:

$$
S_n \sim \text{Erlang}(n, \lambda) \equiv \text{Gamma}(n, \lambda), \qquad f_{S_n}(t) = \frac{\lambda^n t^{n-1} e^{-\lambda t}}{(n - 1)!}\mathbf{1}_{\{t \ge 0\}}, \qquad \mathbb{E}[S_n] = \frac{n}{\lambda}, \quad \text{Var}(S_n) = \frac{n}{\lambda^2}
$$

**Proof 1 (Via Counting-Process Duality):**
For any $$t \ge 0$$, the $$n$$-th event arrives at or before time $$t$$ if and only if at least $$n$$ events have occurred by time $$t$$:

$$
F_{S_n}(t) = P(S_n \le t) = P(N(t) \ge n) = 1 - P(N(t) \le n - 1) = 1 - \sum_{k=0}^{n-1} \frac{(\lambda t)^k e^{-\lambda t}}{k!}
$$

Differentiating $$F_{S_n}(t)$$ with respect to $$t > 0$$ produces a telescoping sum in which all terms cancel except the last:

$$
\begin{aligned}
f_{S_n}(t) = \frac{d}{dt}F_{S_n}(t) &= \lambda e^{-\lambda t} - \sum_{k=1}^{n-1} \left( \frac{\lambda^k k t^{k-1} e^{-\lambda t}}{k!} - \frac{\lambda^{k+1} t^k e^{-\lambda t}}{k!} \right) \\
&= \lambda e^{-\lambda t} - \sum_{k=1}^{n-1} \left( \frac{\lambda^k t^{k-1} e^{-\lambda t}}{(k-1)!} - \frac{\lambda^{k+1} t^k e^{-\lambda t}}{k!} \right) \\
&= \lambda e^{-\lambda t} - \left( \lambda e^{-\lambda t} - \frac{\lambda^n t^{n-1} e^{-\lambda t}}{(n-1)!} \right) = \frac{\lambda^n t^{n-1} e^{-\lambda t}}{(n-1)!} \qquad \blacksquare
\end{aligned}
$$

**Proof 2 (Via Moment Generating Functions):**
Since $$T_1, \dots, T_n \stackrel{\text{i.i.d.}}{\sim} \text{Exponential}(\lambda)$$, each has MGF $$M_{T_i}(u) = \mathbb{E}[e^{u T_i}] = \frac{\lambda}{\lambda - u}$$ for $$u < \lambda$$. By independence, the MGF of $$S_n = \sum_{i=1}^n T_i$$ is:

$$
M_{S_n}(u) = \prod_{i=1}^n M_{T_i}(u) = \left(\frac{\lambda}{\lambda - u}\right)^n, \qquad u < \lambda
$$

which is the MGF of a $$\text{Gamma}(n, \lambda)$$ distribution; since an MGF finite in a neighborhood of $$0$$ determines the distribution uniquely, $$S_n \sim \text{Gamma}(n, \lambda)$$. $$\blacksquare$$

#### Empirical vs. Theoretical Distribution Comparison

When simulating $$M$$ independent realizations of a Poisson process at rate $$\lambda$$:
* **Interarrival Times:** Pooling interarrival durations $$\{T_{m,i}\}$$ yields i.i.d. $$\text{Exponential}(\lambda)$$ samples. By the law of large numbers the empirical mean and variance converge to $$1/\lambda$$ and $$1/\lambda^2$$, and the empirical CDF converges uniformly almost surely to $$1 - e^{-\lambda t}$$ (Glivenko–Cantelli); consequently the normalized histogram approximates the monotonically decreasing density $$f_T(t) = \lambda e^{-\lambda t}$$ (mode at $$t = 0$$) as $$M$$ grows and bin width shrinks. *Caution:* the pool must contain a number of interarrivals per path that does not depend on their values (e.g., always the first $$n$$). Keeping only the interarrivals that end before a fixed horizon $$T$$ biases the sample mean downward, and adding the interval that straddles $$T$$ biases it upward (inspection paradox).
* **Arrival Times:** Recording the $$n$$-th event timestamp $$\{S_{m,n}\}_{m=1}^M$$ across trials yields a right-skewed empirical histogram centered around $$\mathbb{E}[S_n] = n/\lambda$$ with spread $$\text{SD}(S_n) = \sqrt{n}/\lambda$$, matching $$f_{S_n}(t) = \frac{\lambda^n t^{n-1} e^{-\lambda t}}{(n-1)!}$$ (unimodal with mode $$(n-1)/\lambda$$ for $$n \ge 2$$, monotone for $$n = 1$$, and approaching a Gaussian curve $$\mathcal{N}(n/\lambda, n/\lambda^2)$$ for large $$n$$ by the Central Limit Theorem).

---

### 2. Proof of the Cauchy–Schwarz Inequality & Hölder's Generalization

#### Theorem & Proof of the Cauchy–Schwarz Inequality

**Theorem (Cauchy–Schwarz Inequality):** For any two vectors $$\mathbf{x} = (x_1, \dots, x_n)^\top$$ and $$\mathbf{y} = (y_1, \dots, y_n)^\top$$ in $$\mathbb{R}^n$$ (or any real inner product space $$(V, \langle \cdot, \cdot \rangle)$$),

$$
\lvert\mathbf{x} \cdot \mathbf{y}\rvert \le \lVert\mathbf{x}\rVert_2 \, \lVert\mathbf{y}\rVert_2 \qquad \Longleftrightarrow \qquad \left\lvert\sum_{i=1}^n x_i y_i\right\rvert \le \sqrt{\sum_{i=1}^n x_i^2} \, \sqrt{\sum_{i=1}^n y_i^2}
$$

with equality if and only if $$\mathbf{x}$$ and $$\mathbf{y}$$ are linearly dependent.

**Proof (Non-Negative Quadratic Polynomial Method):**
* **Case 1 ($$\mathbf{y} = \mathbf{0}$$):** Both sides equal $$0$$, so the inequality holds trivially with equality.
* **Case 2 ($$\mathbf{y} \neq \mathbf{0}$$):** Then $$\lVert\mathbf{y}\rVert_2^2 = \sum_{i=1}^n y_i^2 > 0$$. For every real scalar $$t \in \mathbb{R}$$, the squared Euclidean norm of $$\mathbf{x} - t\mathbf{y}$$ is non-negative:

  $$
  p(t) = \lVert\mathbf{x} - t\mathbf{y}\rVert_2^2 = \sum_{i=1}^n (x_i - t y_i)^2 = \left(\sum_{i=1}^n y_i^2\right) t^2 - 2\left(\sum_{i=1}^n x_i y_i\right) t + \left(\sum_{i=1}^n x_i^2\right) \ge 0
  $$

  Writing $$A = \lVert\mathbf{y}\rVert_2^2 > 0$$, $$B = -2(\mathbf{x} \cdot \mathbf{y})$$, and $$C = \lVert\mathbf{x}\rVert_2^2$$, the quadratic polynomial $$p(t) = A t^2 + B t + C$$ satisfies $$p(t) \ge 0$$ for all $$t \in \mathbb{R}$$. Consequently, it cannot have two distinct real roots, so its discriminant must satisfy $$\Delta = B^2 - 4AC \le 0$$:

  $$
  \Delta = 4(\mathbf{x} \cdot \mathbf{y})^2 - 4\lVert\mathbf{x}\rVert_2^2 \lVert\mathbf{y}\rVert_2^2 \le 0 \implies (\mathbf{x} \cdot \mathbf{y})^2 \le \lVert\mathbf{x}\rVert_2^2 \lVert\mathbf{y}\rVert_2^2
  $$

  Taking square roots on both sides gives $$\lvert\mathbf{x} \cdot \mathbf{y}\rvert \le \lVert\mathbf{x}\rVert_2 \lVert\mathbf{y}\rVert_2$$. Equality holds iff $$\Delta = 0$$, i.e., iff $$p$$ has a double root $$t_0 = \frac{\mathbf{x} \cdot \mathbf{y}}{\lVert\mathbf{y}\rVert_2^2}$$ with $$\lVert\mathbf{x} - t_0 \mathbf{y}\rVert_2^2 = 0 \iff \mathbf{x} = t_0 \mathbf{y}$$. $$\blacksquare$$

**Role in Normalizing Pearson's $$r$$:**
Applying Cauchy–Schwarz to the mean-centered vectors $$\tilde{x}_i = x_i - \bar{x}$$ and $$\tilde{y}_i = y_i - \bar{y}$$ gives, whenever $$S_{xx}, S_{yy} > 0$$:

$$
\left\lvert\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})\right\rvert \le \sqrt{\sum_{i=1}^n (x_i - \bar{x})^2} \, \sqrt{\sum_{i=1}^n (y_i - \bar{y})^2} \implies \lvert r\rvert = \frac{\lvert S_{xy}\rvert}{\sqrt{S_{xx} S_{yy}}} \le 1 \implies r \in [-1, 1]
$$

#### Generalization: Proof of Hölder's Inequality

**Theorem (Hölder's Inequality):** Let $$p, q \in (1, \infty)$$ be **conjugate Hölder exponents** satisfying $$\frac{1}{p} + \frac{1}{q} = 1$$. For any $$\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$$ (and, analogously, for $$f \in L^p(\Omega)$$, $$g \in L^q(\Omega)$$),

$$
\sum_{i=1}^n \lvert x_i y_i\rvert \le \left(\sum_{i=1}^n \lvert x_i\rvert^p\right)^{1/p} \left(\sum_{i=1}^n \lvert y_i\rvert^q\right)^{1/q} = \lVert\mathbf{x}\rVert_p \, \lVert\mathbf{y}\rVert_q
$$

*(Note: Setting $$p = q = 2$$ gives $$\frac{1}{2} + \frac{1}{2} = 1$$ and recovers the Cauchy–Schwarz inequality, since $$\left\lvert\sum_i x_i y_i\right\rvert \le \sum_i \lvert x_i y_i\rvert$$.)*

**Proof (Via Young's Inequality):**
1. **Lemma (Young's Inequality):** For any $$a, b \ge 0$$ and conjugate exponents $$\frac{1}{p} + \frac{1}{q} = 1$$, $$ab \le \frac{a^p}{p} + \frac{b^q}{q}$$.

   *Proof of Lemma:* If $$a = 0$$ or $$b = 0$$, the inequality is trivial. For $$a, b > 0$$, because $$x \mapsto \ln(x)$$ is strictly concave on $$(0, \infty)$$, Jensen's inequality with weights $$\theta = \frac{1}{p}$$ and $$1 - \theta = \frac{1}{q}$$ yields:

   $$
   \ln\left(\frac{a^p}{p} + \frac{b^q}{q}\right) \ge \frac{1}{p}\ln(a^p) + \frac{1}{q}\ln(b^q) = \ln(a) + \ln(b) = \ln(ab)
   $$

   Exponentiating both sides (since $$\exp$$ is strictly increasing) gives $$ab \le \frac{a^p}{p} + \frac{b^q}{q}$$.
2. **Proof of Hölder's Inequality:** If $$\lVert\mathbf{x}\rVert_p = 0$$ or $$\lVert\mathbf{y}\rVert_q = 0$$, both sides vanish. Otherwise, define the normalized vectors $$u_i = \frac{\lvert x_i\rvert}{\lVert\mathbf{x}\rVert_p}$$ and $$v_i = \frac{\lvert y_i\rvert}{\lVert\mathbf{y}\rVert_q}$$ so that $$\sum_{i=1}^n u_i^p = 1$$ and $$\sum_{i=1}^n v_i^q = 1$$. Applying Young's inequality term-by-term and summing over $$i = 1, \dots, n$$:

   $$
   \frac{1}{\lVert\mathbf{x}\rVert_p \lVert\mathbf{y}\rVert_q} \sum_{i=1}^n \lvert x_i y_i\rvert = \sum_{i=1}^n u_i v_i \le \sum_{i=1}^n \left(\frac{u_i^p}{p} + \frac{v_i^q}{q}\right) = \frac{1}{p}\sum_{i=1}^n u_i^p + \frac{1}{q}\sum_{i=1}^n v_i^q = \frac{1}{p}(1) + \frac{1}{q}(1) = 1
   $$

   Multiplying through by $$\lVert\mathbf{x}\rVert_p \lVert\mathbf{y}\rVert_q$$ completes the proof. $$\blacksquare$$

---

### 3. Parabolic Regression & Coefficient of Determination ($$R^2$$)

#### OLS Formulation for Quadratic Regression

Instead of fitting a straight line $$\hat{y}_i = a + b x_i$$, suppose we model the conditional expectation of $$Y$$ given $$X$$ as a **second-degree polynomial (parabola)**:

$$
\hat{y}_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2, \qquad i = 1, \dots, n
$$

In matrix notation, let $$\mathbf{y} = (y_1, \dots, y_n)^\top \in \mathbb{R}^n$$, $$\boldsymbol{\beta} = (\beta_0, \beta_1, \beta_2)^\top \in \mathbb{R}^3$$, and let $$\mathbf{X} \in \mathbb{R}^{n \times 3}$$ be the Vandermonde design matrix whose $$i$$-th row is $$(1, \; x_i, \; x_i^2)$$. Minimizing the **Residual Sum of Squares**:

$$
\min_{\beta_0, \beta_1, \beta_2 \in \mathbb{R}} \; RSS(\boldsymbol{\beta}) = \sum_{i=1}^n \left(y_i - \beta_0 - \beta_1 x_i - \beta_2 x_i^2\right)^2 = \lVert\mathbf{y} - \mathbf{X}\boldsymbol{\beta}\rVert_2^2
$$

sets the gradient $$\nabla_{\boldsymbol{\beta}} RSS(\boldsymbol{\beta}) = -2\mathbf{X}^\top(\mathbf{y} - \mathbf{X}\boldsymbol{\beta}) = \mathbf{0}$$, yielding the **$$3 \times 3$$ system of normal equations** $$(\mathbf{X}^\top \mathbf{X})\hat{\boldsymbol{\beta}} = \mathbf{X}^\top \mathbf{y}$$:

$$
\begin{pmatrix}
n & \sum_{i=1}^n x_i & \sum_{i=1}^n x_i^2 \\
\sum_{i=1}^n x_i & \sum_{i=1}^n x_i^2 & \sum_{i=1}^n x_i^3 \\
\sum_{i=1}^n x_i^2 & \sum_{i=1}^n x_i^3 & \sum_{i=1}^n x_i^4
\end{pmatrix}
\begin{pmatrix}
\hat{\beta}_0 \\
\hat{\beta}_1 \\
\hat{\beta}_2
\end{pmatrix}
=
\begin{pmatrix}
\sum_{i=1}^n y_i \\
\sum_{i=1}^n x_i y_i \\
\sum_{i=1}^n x_i^2 y_i
\end{pmatrix}
$$

Whenever $$X$$ takes at least three distinct values, $$\mathbf{X}$$ has full column rank $$3$$, $$\mathbf{X}^\top \mathbf{X}$$ is strictly positive definite, and $$\hat{\boldsymbol{\beta}} = (\mathbf{X}^\top \mathbf{X})^{-1}\mathbf{X}^\top \mathbf{y}$$ is the unique global minimizer.

#### Coefficient of Determination $$R^2$$: Parabolic vs. Linear Case

Because the parabolic model includes the intercept column $$\mathbf{1}$$, the OLS residual vector $$\mathbf{e} = \mathbf{y} - \hat{\mathbf{y}}_{\text{quad}}$$ is orthogonal to $$\text{col}(\mathbf{X}) = \text{span}\{\mathbf{1}, \mathbf{x}, \mathbf{x}^2\}$$. In particular, $$\sum_{i=1}^n e_i = 0$$, so the mean of the fitted values equals $$\bar{y}$$ and the ANOVA variance decomposition holds identically:

$$
\underbrace{\sum_{i=1}^n (y_i - \bar{y})^2}_{TSS} = \underbrace{\sum_{i=1}^n (\hat{y}_i - \bar{y})^2}_{ESS_{\text{quad}}} + \underbrace{\sum_{i=1}^n (y_i - \hat{y}_i)^2}_{RSS_{\text{quad}}}, \qquad R^2_{\text{quad}} = \frac{ESS_{\text{quad}}}{TSS} = 1 - \frac{RSS_{\text{quad}}}{TSS} \in [0, 1]
$$

| Property | Linear OLS Regression ($$\hat{y} = a + b x$$) | Parabolic OLS Regression ($$\hat{y} = \beta_0 + \beta_1 x + \beta_2 x^2$$) |
| :--- | :--- | :--- |
| **Projection Subspace** | $$\mathcal{V}_1 = \text{span}\{\mathbf{1}, \mathbf{x}\}$$ (dimension 2) | $$\mathcal{V}_2 = \text{span}\{\mathbf{1}, \mathbf{x}, \mathbf{x}^2\}$$ (dimension 3, $$\mathcal{V}_1 \subset \mathcal{V}_2$$) |
| **Relation to Pearson $$r_{XY}$$** | Always satisfies $$R^2_{\text{lin}} = r_{XY}^2$$ | In general, $$R^2_{\text{quad}} \ge r_{XY}^2$$; equality holds **if and only if** $$\hat{\beta}_2 = 0$$ or $$\text{rank}(\mathbf{X}) \le 2$$ |
| **Relation to Fitted Correlation** | $$R^2_{\text{lin}} = r_{Y, \hat{Y}_{\text{lin}}}^2$$ | Always satisfies $$R^2_{\text{quad}} = r_{Y, \hat{Y}_{\text{quad}}}^2$$ (squared multiple correlation) |
| **Behavior on Symmetric Curvature** | Fails on U-shaped trends (e.g., $$y = x^2$$ with $$x$$ symmetric about $$0$$, such as on $$[-3,3]$$, gives $$r_{XY} = 0 \implies R^2_{\text{lin}} = 0$$) | Captures symmetric and asymmetric curvature ($$y = x^2$$ gives $$R^2_{\text{quad}} = 1$$) |
| **Model Complexity Penalty** | Uses $$p = 2$$ parameters ($$n - 2$$ residual d.f.) | Uses $$p = 3$$ parameters ($$n - 3$$ residual d.f.); the **Adjusted $$R^2_{\text{adj}}$$** penalizes the extra parameter to discourage overfitting |
| **Invertibility & Dual Slopes** | Invertible (for $$b \neq 0$$); $$r_{XY}^2 = b_{Y\mid X} \cdot b_{X\mid Y}$$ | Non-invertible when $$\beta_2 \neq 0$$ (two-to-one around vertex $$x^* = -\frac{\beta_1}{2\beta_2}$$); no slope geometric-mean identity |

#### When Does $$R^2_{\text{quad}}$$ Coincide with the Square of Pearson's Correlation $$r_{XY}^2$$?

Let $$\tilde{\mathbf{x}}^{(2)}$$ be the residual vector obtained by regressing $$\mathbf{x}^2$$ onto $$\{\mathbf{1}, \mathbf{x}\}$$ (the component of $$\mathbf{x}^2$$ orthogonal to $$\mathcal{V}_1$$). Then $$\mathcal{V}_2 = \mathcal{V}_1 \oplus \text{span}\{\tilde{\mathbf{x}}^{(2)}\}$$ is an orthogonal decomposition, and the extra explained sum of squares gained by the quadratic term is the squared projection of $$\mathbf{y}$$ on $$\tilde{\mathbf{x}}^{(2)}$$, with $$\hat{\beta}_2 = \frac{\langle \tilde{\mathbf{x}}^{(2)}, \mathbf{y} \rangle}{\lVert\tilde{\mathbf{x}}^{(2)}\rVert_2^2}$$:

$$
R^2_{\text{quad}} = R^2_{\text{lin}} + \frac{RSS_{\text{lin}} - RSS_{\text{quad}}}{TSS} = r_{XY}^2 + \frac{\hat{\beta}_2^2 \, \lVert\tilde{\mathbf{x}}^{(2)}\rVert_2^2}{TSS}
$$

Therefore:

1. **General Inequality:** Because $$\hat{\beta}_2^2 \lVert\tilde{\mathbf{x}}^{(2)}\rVert_2^2 \ge 0$$, we always have $$R^2_{\text{quad}} \ge r_{XY}^2$$. Adding a quadratic term can never decrease $$R^2$$.
2. **Exact Coincidence Conditions ($$R^2_{\text{quad}} = r_{XY}^2$$):** Equality holds **if and only if** $$\hat{\beta}_2^2 \lVert\tilde{\mathbf{x}}^{(2)}\rVert_2^2 = 0$$, which happens in exactly two scenarios:
   * **Condition 1 (Zero Estimated Quadratic Curvature, $$\hat{\beta}_2 = 0$$):** The pure quadratic component $$\tilde{\mathbf{x}}^{(2)}$$ is orthogonal to $$\mathbf{y}$$ (i.e., $$\langle \tilde{\mathbf{x}}^{(2)}, \mathbf{y} \rangle = 0$$). Since $$\langle \tilde{\mathbf{x}}^{(2)}, \mathbf{y} \rangle = \langle \mathbf{x}^2, \mathbf{e}_{\text{lin}} \rangle$$, this occurs in particular when all observations lie on an exact straight line (then $$\mathbf{e}_{\text{lin}} = \mathbf{0}$$), or whenever the linear residuals $$e_{i,\text{lin}} = y_i - a - b x_i$$ are orthogonal to $$x_i^2$$.
   * **Condition 2 (Rank-Deficient Design, $$\lVert\tilde{\mathbf{x}}^{(2)}\rVert_2 = 0$$):** The vector $$\mathbf{x}^2$$ lies inside $$\text{span}\{\mathbf{1}, \mathbf{x}\}$$, which holds if and only if $$X$$ takes at most **two distinct values** (in which case a straight line already passes through both conditional sample means).
3. **Distinction Between $$r_{XY}^2$$ and $$r_{Y, \hat{Y}_{\text{quad}}}^2$$:** While $$R^2_{\text{quad}}$$ generally differs from $$r_{XY}^2$$ (the squared Pearson correlation between $$Y$$ and raw $$X$$), $$R^2_{\text{quad}}$$ **always coincides** with $$r_{Y, \hat{Y}_{\text{quad}}}^2$$, the squared Pearson correlation between observed responses $$Y$$ and the parabolic predictions $$\hat{Y}_{\text{quad}} = \hat{\beta}_0 + \hat{\beta}_1 X + \hat{\beta}_2 X^2$$.

---

### 4. Interactive Poisson Process & Parabolic Regression Lab

<div class="card py-4 my-4 z-depth-1" style="background-color: transparent; border: 1px solid rgba(150,150,150,0.3);" markdown="0">
    <h5 class="text-center mb-4 font-weight-bold">Interactive Stochastic Process & Quadratic OLS Suite</h5>

    <!-- PART A: POISSON PROCESS SIMULATOR -->
    <div class="px-4 mb-5">
        <h5 class="font-weight-bold text-center mb-3" style="color: #3498db;">A. Homogeneous Poisson Process Simulator (Arrival & Interarrival Distributions)</h5>

        <!-- Controls Row 1 -->
        <div class="row justify-content-center mb-3">
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Arrival Rate (λ): <span id="poisLambdaVal" style="color: #3498db;">2.0</span></label>
                <input type="range" id="poisLambdaRange" class="custom-range" min="0.5" max="6.0" step="0.5" value="2.0" oninput="document.getElementById('poisLambdaVal').innerText = parseFloat(this.value).toFixed(1); runPoissonLab();">
            </div>
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Time Horizon (T): <span id="poisTVal" style="color: #2ecc71;">10</span></label>
                <input type="range" id="poisTRange" class="custom-range" min="4" max="25" step="1" value="10" oninput="document.getElementById('poisTVal').innerText = this.value; runPoissonLab();">
            </div>
            <div class="col-md-3 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Target Arrival Index (n): <span id="poisNIdxVal" style="color: #9b59b6;">5</span></label>
                <input type="range" id="poisNIdxRange" class="custom-range" min="1" max="15" step="1" value="5" oninput="document.getElementById('poisNIdxVal').innerText = this.value; runPoissonLab();">
            </div>
            <div class="col-md-3 text-center">
                <label class="font-weight-bold d-block text-center">Simulated Paths (M): <span id="poisMVal" style="color: #e67e22;">600</span></label>
                <input type="range" id="poisMRange" class="custom-range" min="100" max="1500" step="100" value="600" oninput="document.getElementById('poisMVal').innerText = this.value; runPoissonLab();">
            </div>
        </div>

        <!-- Controls Row 2 -->
        <div class="d-flex justify-content-center mb-3">
            <button type="button" class="btn btn-sm btn-outline-primary px-4" onclick="runPoissonLab()">Simulate New Poisson Trajectories</button>
        </div>

        <!-- Empirical vs Theoretical Comparison Table -->
        <div class="table-responsive my-3">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">Random Variable</th>
                        <th class="text-center">Theoretical Law</th>
                        <th class="text-center">Empirical Mean</th>
                        <th class="text-center">Theoretical Mean</th>
                        <th class="text-center">Empirical Variance</th>
                        <th class="text-center">Theoretical Variance</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #2ecc71;">Interarrival Time Tᵢ (first n per path)</td>
                        <td id="poisTheoLawT" class="text-center">Exponential(λ)</td>
                        <td id="poisEmpMeanT" class="font-weight-bold text-center">-</td>
                        <td id="poisTheoMeanT" class="text-center">-</td>
                        <td id="poisEmpVarT" class="font-weight-bold text-center">-</td>
                        <td id="poisTheoVarT" class="text-center">-</td>
                    </tr>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #9b59b6;">n-th Arrival Time Sₙ</td>
                        <td id="poisTheoLawS" class="text-center">Erlang(n, λ)</td>
                        <td id="poisEmpMeanS" class="font-weight-bold text-center">-</td>
                        <td id="poisTheoMeanS" class="text-center">-</td>
                        <td id="poisEmpVarS" class="font-weight-bold text-center">-</td>
                        <td id="poisTheoVarS" class="text-center">-</td>
                    </tr>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #3498db;">Terminal Count N(T)</td>
                        <td id="poisTheoLawN" class="text-center">Poisson(λT)</td>
                        <td id="poisEmpMeanN" class="font-weight-bold text-center">-</td>
                        <td id="poisTheoMeanN" class="text-center">-</td>
                        <td id="poisEmpVarN" class="font-weight-bold text-center">-</td>
                        <td id="poisTheoVarN" class="text-center">-</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- Sample Paths Chart -->
        <div class="row justify-content-center mt-4">
            <div class="col-lg-10 mb-4">
                <h6 class="font-weight-bold text-center mb-3">Simulated Poisson Step Paths N(t) vs. Theoretical Expectation λt ± 1.96√(λt)</h6>
                <div style="position: relative; width: 100%; height: 250px;">
                    <canvas id="poisPathsChart"></canvas>
                </div>
            </div>
        </div>

        <!-- Interarrival & Arrival Distributions Charts -->
        <div class="row">
            <div class="col-md-6 mb-4">
                <h6 class="font-weight-bold text-center mb-3">Interarrival Times Tᵢ: Empirical Density vs. Exponential(λ) PDF</h6>
                <div style="position: relative; width: 100%; height: 260px;">
                    <canvas id="poisInterChart"></canvas>
                </div>
            </div>
            <div class="col-md-6 mb-4">
                <h6 class="font-weight-bold text-center mb-3">n-th Arrival Time Sₙ: Empirical Density vs. Erlang(n, λ) PDF</h6>
                <div style="position: relative; width: 100%; height: 260px;">
                    <canvas id="poisArrivalChart"></canvas>
                </div>
            </div>
        </div>
    </div>

    <hr class="w-75 mx-auto mb-5" style="border-color: rgba(150,150,150,0.25);">

    <!-- PART B: PARABOLIC VS LINEAR REGRESSION & R^2 -->
    <div class="px-4 mb-2">
        <h5 class="font-weight-bold text-center mb-3" style="color: #9b59b6;">B. Parabolic OLS Regression vs. Linear OLS & R² Analysis</h5>

        <!-- Dataset Selector Row -->
        <div class="d-flex flex-column flex-md-row align-items-center justify-content-center mb-3">
            <label for="quadDatasetMode" class="font-weight-bold mb-2 mb-md-0 mr-md-3" style="white-space: nowrap;">
                Bivariate Dataset (X, Y):
            </label>
            <select id="quadDatasetMode" class="form-control" style="max-width: 530px; background-color: rgba(128,128,128,0.05); color: inherit;" onchange="onQuadModeChange()">
                <option value="parabola_noisy">Scenario 1: Asymmetric Quadratic Trend with Noise (β₂ &gt; 0)</option>
                <option value="sym_parabola">Scenario 2: Pure Symmetric Parabola Y = X² (r_XY = 0, R²_quad = 1)</option>
                <option value="pure_linear">Scenario 3: Pure Linear Trend (β̂₂ ≈ 0 ⇒ R²_quad ≈ r_XY²)</option>
                <option value="diminishing">Scenario 4: Concave Diminishing Returns (β₂ &lt; 0)</option>
                <option value="custom">Custom Dataset: Enter Any (x, y) Coordinate Pairs</option>
            </select>
        </div>

        <!-- Sliders Row -->
        <div class="row justify-content-center mb-3" id="quadSlidersRow">
            <div class="col-md-5 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Sample Size (n): <span id="quadNVal" style="color: #3498db;">45</span></label>
                <input type="range" id="quadNRange" class="custom-range" min="10" max="150" step="5" value="45" oninput="document.getElementById('quadNVal').innerText = this.value; runQuadraticLab();">
            </div>
            <div class="col-md-5 text-center" id="quadNoiseCol">
                <label class="font-weight-bold d-block text-center">Noise Dispersion (σ<sub>e</sub>): <span id="quadNoiseVal" style="color: #9b59b6;">1.20</span></label>
                <input type="range" id="quadNoiseRange" class="custom-range" min="0.00" max="4.00" step="0.10" value="1.20" oninput="document.getElementById('quadNoiseVal').innerText = parseFloat(this.value).toFixed(2); runQuadraticLab();">
            </div>
        </div>

        <!-- Custom Dataset Textarea -->
        <div id="quadCustomBox" class="mb-3 mx-auto text-center" style="display: none; max-width: 650px;">
            <label class="font-weight-bold d-block text-center">Enter Bivariate Pairs <code>x, y</code> (one observation per line):</label>
            <textarea id="quadCustomInput" rows="5" class="form-control text-monospace text-center" style="background-color: rgba(128,128,128,0.05); color: inherit; font-size: 0.85rem;" oninput="runQuadraticLab()">-3.0, 9.2
-2.0, 4.1
-1.0, 0.9
0.0, 0.2
1.0, 1.1
2.0, 3.8
3.0, 9.1</textarea>
            <small class="text-muted d-block mt-1">Accepts comma, semicolon, or tab-separated numeric pairs (decimal point; at least 3 distinct x-values required).</small>
        </div>

        <!-- Resample Button Row -->
        <div class="d-flex justify-content-center mb-3" id="quadResampleBtnRow">
            <button type="button" class="btn btn-sm btn-outline-primary px-4" onclick="runQuadraticLab()">Resample Dataset (X, Y)</button>
        </div>

        <!-- Fitted Models Comparison Table -->
        <div class="table-responsive my-3">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">OLS Model</th>
                        <th class="text-center">Fitted Equation</th>
                        <th class="text-center">Residual Sum of Squares (RSS)</th>
                        <th class="text-center">Coefficient of Det. (R²)</th>
                        <th class="text-center">Adjusted R²</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #3498db;">Linear OLS (d = 1)</td>
                        <td id="quadLinEq" class="text-monospace text-center">-</td>
                        <td id="quadLinRss" class="text-center">-</td>
                        <td id="quadLinR2" class="font-weight-bold text-center" style="color: #3498db;">-</td>
                        <td id="quadLinAdjR2" class="text-center">-</td>
                    </tr>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #9b59b6;">Parabolic OLS (d = 2)</td>
                        <td id="quadPolyEq" class="text-monospace text-center">-</td>
                        <td id="quadPolyRss" class="text-center">-</td>
                        <td id="quadPolyR2" class="font-weight-bold text-center" style="color: #9b59b6;">-</td>
                        <td id="quadPolyAdjR2" class="text-center">-</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- R^2 vs Pearson r^2 Comparison Table -->
        <div class="table-responsive my-3">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">Pearson r(X, Y)</th>
                        <th class="text-center">Squared Pearson r²(X, Y)</th>
                        <th class="text-center">Parabolic R²<sub>quad</sub></th>
                        <th class="text-center">Fitted Corr. r²(Y, Ŷ<sub>quad</sub>)</th>
                        <th class="text-center">Quadratic Gain (R²<sub>quad</sub> − r²<sub>XY</sub>)</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td id="quadPearsonR" class="text-center">-</td>
                        <td id="quadPearsonR2" class="font-weight-bold text-center" style="color: #3498db;">-</td>
                        <td id="quadR2Check" class="font-weight-bold text-center" style="color: #9b59b6;">-</td>
                        <td id="quadFittedCorr2" class="font-weight-bold text-center" style="color: #2ecc71;">-</td>
                        <td id="quadGainR2" class="font-weight-bold text-center" style="color: #e67e22;">-</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- Scatter + Linear vs Quadratic Curve Chart -->
        <div class="row justify-content-center mt-4">
            <div class="col-lg-10">
                <h6 class="font-weight-bold text-center mb-3">Scatter Plot: Linear OLS Line vs. Parabolic OLS Curve</h6>
                <div style="position: relative; width: 100%; height: 310px;">
                    <canvas id="quadRegChart"></canvas>
                </div>
            </div>
        </div>

        <!-- Dynamic Analytical Callout -->
        <div class="mt-3">
            <div id="quadInsightBox" class="p-3 rounded text-center" style="background-color: rgba(128,128,128,0.07); border-top: 3px solid #9b59b6;">
                Initializing parabolic regression & R² analyzer...
            </div>
        </div>
    </div>
</div>

<!-- Interactive Scripts -->
{% raw %}
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script>
let poisPathsChartInstance = null;
let poisInterChartInstance = null;
let poisArrivalChartInstance = null;
let quadRegChartInstance = null;

function applyChartTheme() {
    // Follow the site's current theme (light/dark) for text and grid colors
    Chart.defaults.color = getComputedStyle(document.body).color || "#666";
    Chart.defaults.borderColor = "rgba(150,150,150,0.25)";
}

// --- PART 1: HOMOGENEOUS POISSON PROCESS SIMULATOR ---

function factorial(k) {
    let res = 1.0;
    for (let i = 2; i <= k; i++) res *= i;
    return res;
}

function erlangPdf(t, n, lambda) {
    if (t <= 0) return n === 1 ? lambda : 0.0;
    return (Math.pow(lambda, n) * Math.pow(t, n - 1) * Math.exp(-lambda * t)) / factorial(n - 1);
}

function runPoissonLab() {
    const lambdaEl = document.getElementById("poisLambdaRange");
    if (!lambdaEl) return;

    const lambda = parseFloat(lambdaEl.value);
    const T = parseFloat(document.getElementById("poisTRange").value);
    const nIdx = parseInt(document.getElementById("poisNIdxRange").value, 10);
    const M = parseInt(document.getElementById("poisMRange").value, 10);

    const allInterarrivals = [];
    const nthArrivals = new Array(M);
    const terminalCounts = new Array(M);
    const samplePaths = [];
    const numPathsToPlot = 7;

    for (let m = 0; m < M; m++) {
        let tCurr = 0.0;
        let countT = 0;
        let k = 0;
        const pathEvents = [0.0];

        // Generate until both tCurr > T (so N(T) is known) and at least nIdx arrivals exist
        while (tCurr <= T || k < nIdx) {
            let u = Math.random();
            while (u === 0 || u === 1) u = Math.random();
            const dt = -Math.log(1.0 - u) / lambda;
            tCurr += dt;
            k++;

            // Pool exactly the first nIdx interarrivals of every path: a number of draws that does
            // not depend on their values, hence an unbiased i.i.d. Exponential(lambda) sample.
            // (Keeping only the intervals ending before T would bias the mean downward.)
            if (k <= nIdx) allInterarrivals.push(dt);

            if (tCurr <= T) {
                countT++;
                if (m < numPathsToPlot) pathEvents.push(tCurr);
            }
            if (k === nIdx) nthArrivals[m] = tCurr;
        }
        terminalCounts[m] = countT;
        if (m < numPathsToPlot) samplePaths.push(pathEvents);
    }

    function meanAndVar(arr) {
        if (arr.length === 0) return { mean: 0, variance: 0 };
        const mu = arr.reduce((a, b) => a + b, 0) / arr.length;
        const v = arr.reduce((a, b) => a + Math.pow(b - mu, 2), 0) / Math.max(1, arr.length - 1);
        return { mean: mu, variance: v };
    }

    const statsT = meanAndVar(allInterarrivals);
    const statsS = meanAndVar(nthArrivals);
    const statsN = meanAndVar(terminalCounts);

    document.getElementById("poisTheoLawT").innerText = `Exponential(λ = ${lambda.toFixed(1)})`;
    document.getElementById("poisEmpMeanT").innerText = statsT.mean.toFixed(4);
    document.getElementById("poisTheoMeanT").innerText = (1.0 / lambda).toFixed(4);
    document.getElementById("poisEmpVarT").innerText = statsT.variance.toFixed(4);
    document.getElementById("poisTheoVarT").innerText = (1.0 / (lambda * lambda)).toFixed(4);

    document.getElementById("poisTheoLawS").innerText = `Erlang(n = ${nIdx}, λ = ${lambda.toFixed(1)})`;
    document.getElementById("poisEmpMeanS").innerText = statsS.mean.toFixed(4);
    document.getElementById("poisTheoMeanS").innerText = (nIdx / lambda).toFixed(4);
    document.getElementById("poisEmpVarS").innerText = statsS.variance.toFixed(4);
    document.getElementById("poisTheoVarS").innerText = (nIdx / (lambda * lambda)).toFixed(4);

    document.getElementById("poisTheoLawN").innerText = `Poisson(λT = ${(lambda * T).toFixed(1)})`;
    document.getElementById("poisEmpMeanN").innerText = statsN.mean.toFixed(3);
    document.getElementById("poisTheoMeanN").innerText = (lambda * T).toFixed(3);
    document.getElementById("poisEmpVarN").innerText = statsN.variance.toFixed(3);
    document.getElementById("poisTheoVarN").innerText = (lambda * T).toFixed(3);

    renderPoissonCharts(lambda, T, nIdx, samplePaths, allInterarrivals, nthArrivals);
}

function renderPoissonCharts(lambda, T, nIdx, samplePaths, interarrivals, nthArrivals) {
    if (typeof Chart === "undefined") return;
    applyChartTheme();

    // 1. Sample Step Paths N(t)
    const gridSteps = 80;
    const meanLine = [];
    const upperBand = [];
    const lowerBand = [];

    for (let g = 0; g <= gridSteps; g++) {
        const t = (T * g) / gridSteps;
        const mu = lambda * t;
        const sd = Math.sqrt(mu);
        meanLine.push({ x: t, y: mu });
        upperBand.push({ x: t, y: mu + 1.96 * sd });
        lowerBand.push({ x: t, y: Math.max(0, mu - 1.96 * sd) });
    }

    const colors = ["#3498db", "#9b59b6", "#2ecc71", "#e67e22", "#1abc9c", "#f1c40f", "#e84393"];
    const pathDatasets = samplePaths.map((evList, idx) => {
        const pts = [];
        for (let k = 1; k < evList.length; k++) {
            pts.push({ x: evList[k - 1], y: k - 1 });
            pts.push({ x: evList[k], y: k - 1 });
            pts.push({ x: evList[k], y: k });
        }
        const lastT = evList[evList.length - 1];
        const lastCount = evList.length - 1;
        pts.push({ x: lastT, y: lastCount });
        pts.push({ x: T, y: lastCount });

        return {
            label: `Path ${idx + 1}`,
            data: pts,
            borderColor: colors[idx % colors.length],
            borderWidth: 1.6,
            pointRadius: 0,
            fill: false,
            showLine: true
        };
    });

    pathDatasets.push(
        {
            label: "Theoretical Mean E[N(t)] = λt",
            data: meanLine,
            borderColor: "#e74c3c",
            borderWidth: 2.3,
            borderDash: [6, 4],
            pointRadius: 0,
            fill: false,
            showLine: true
        },
        {
            label: "+1.96√(λt)",
            data: upperBand,
            borderColor: "rgba(150,150,150,0.55)",
            borderWidth: 1.2,
            borderDash: [3, 3],
            pointRadius: 0,
            fill: false,
            showLine: true
        },
        {
            label: "−1.96√(λt)",
            data: lowerBand,
            borderColor: "rgba(150,150,150,0.55)",
            borderWidth: 1.2,
            borderDash: [3, 3],
            pointRadius: 0,
            fill: false,
            showLine: true
        }
    );

    const ctxPaths = document.getElementById("poisPathsChart").getContext("2d");
    if (poisPathsChartInstance) poisPathsChartInstance.destroy();
    poisPathsChartInstance = new Chart(ctxPaths, {
        type: "scatter",
        data: { datasets: pathDatasets },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            animation: false,
            plugins: { legend: { display: false } },
            scales: {
                x: { type: "linear", title: { display: true, text: "Time (t)" }, min: 0, max: T },
                y: { type: "linear", title: { display: true, text: "Cumulative Events N(t)" }, beginAtZero: true }
            }
        }
    });

    // 2. Interarrival Histogram vs Exponential(lambda) PDF
    const maxT = 5.0 / lambda;
    const binsT = 24;
    const wT = maxT / binsT;
    const histT = new Array(binsT).fill(0);
    for (const dt of interarrivals) {
        const b = Math.floor(dt / wT);
        if (b >= 0 && b < binsT) histT[b]++;
    }

    const labelsT = [];
    const empDensT = [];
    const theoDensT = [];
    for (let b = 0; b < binsT; b++) {
        const mid = (b + 0.5) * wT;
        labelsT.push(mid.toFixed(2));
        empDensT.push(interarrivals.length > 0 ? histT[b] / (interarrivals.length * wT) : 0);
        theoDensT.push(lambda * Math.exp(-lambda * mid));
    }

    const ctxInter = document.getElementById("poisInterChart").getContext("2d");
    if (poisInterChartInstance) poisInterChartInstance.destroy();
    poisInterChartInstance = new Chart(ctxInter, {
        type: "bar",
        data: {
            labels: labelsT,
            datasets: [
                {
                    type: "line",
                    label: `Theoretical Exp(λ=${lambda.toFixed(1)}) PDF`,
                    data: theoDensT,
                    borderColor: "#e74c3c",
                    borderWidth: 2.3,
                    pointRadius: 0,
                    fill: false,
                    tension: 0.25,
                    order: 0
                },
                {
                    type: "bar",
                    label: "Empirical Interarrival Density",
                    data: empDensT,
                    backgroundColor: "rgba(46, 204, 113, 0.45)",
                    borderColor: "#2ecc71",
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
                x: { title: { display: true, text: "Interarrival Duration (t)" } },
                y: { title: { display: true, text: "Probability Density f_T(t)" }, beginAtZero: true }
            }
        }
    });

    // 3. n-th Arrival Histogram vs Erlang(n, lambda) PDF
    const meanS = nIdx / lambda;
    const sdS = Math.sqrt(nIdx) / lambda;
    const maxS = Math.max(meanS + 4.0 * sdS, 2.0 / lambda);
    const binsS = 26;
    const wS = maxS / binsS;
    const histS = new Array(binsS).fill(0);
    for (const sVal of nthArrivals) {
        const b = Math.floor(sVal / wS);
        if (b >= 0 && b < binsS) histS[b]++;
    }

    const labelsS = [];
    const empDensS = [];
    const theoDensS = [];
    for (let b = 0; b < binsS; b++) {
        const mid = (b + 0.5) * wS;
        labelsS.push(mid.toFixed(2));
        empDensS.push(nthArrivals.length > 0 ? histS[b] / (nthArrivals.length * wS) : 0);
        theoDensS.push(erlangPdf(mid, nIdx, lambda));
    }

    const ctxArr = document.getElementById("poisArrivalChart").getContext("2d");
    if (poisArrivalChartInstance) poisArrivalChartInstance.destroy();
    poisArrivalChartInstance = new Chart(ctxArr, {
        type: "bar",
        data: {
            labels: labelsS,
            datasets: [
                {
                    type: "line",
                    label: `Theoretical Erlang(n=${nIdx}, λ=${lambda.toFixed(1)}) PDF`,
                    data: theoDensS,
                    borderColor: "#e74c3c",
                    borderWidth: 2.3,
                    pointRadius: 0,
                    fill: false,
                    tension: 0.25,
                    order: 0
                },
                {
                    type: "bar",
                    label: `Empirical S_${nIdx} Density`,
                    data: empDensS,
                    backgroundColor: "rgba(155, 89, 182, 0.45)",
                    borderColor: "#9b59b6",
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
                x: { title: { display: true, text: `Arrival Time S_${nIdx} (t)` } },
                y: { title: { display: true, text: "Probability Density f_Sn(t)" }, beginAtZero: true }
            }
        }
    });
}

// --- PART 2: PARABOLIC OLS REGRESSION & R^2 ANALYZER ---

function randNormalQuad() {
    let u = 0, v = 0;
    while (u === 0) u = Math.random();
    while (v === 0) v = Math.random();
    return Math.sqrt(-2.0 * Math.log(u)) * Math.cos(2.0 * Math.PI * v);
}

function generateQuadraticDataset(mode, n, noiseSd) {
    const points = [];
    if (mode === "parabola_noisy") {
        for (let i = 0; i < n; i++) {
            let x = -2.0 + (6.0 * i) / Math.max(1, n - 1);
            let y = 1.5 - 1.2 * x + 0.85 * x * x + noiseSd * randNormalQuad();
            points.push({ x, y });
        }
    } else if (mode === "sym_parabola") {
        for (let i = 0; i < n; i++) {
            let x = -3.0 + (6.0 * i) / Math.max(1, n - 1);
            let y = x * x;
            points.push({ x, y });
        }
    } else if (mode === "pure_linear") {
        for (let i = 0; i < n; i++) {
            let x = 0.0 + (10.0 * i) / Math.max(1, n - 1);
            let y = 2.0 + 1.5 * x + noiseSd * randNormalQuad();
            points.push({ x, y });
        }
    } else if (mode === "diminishing") {
        for (let i = 0; i < n; i++) {
            let x = 0.0 + (8.0 * i) / Math.max(1, n - 1);
            let y = 2.0 + 3.2 * x - 0.35 * x * x + noiseSd * randNormalQuad();
            points.push({ x, y });
        }
    }
    return points;
}

function parseCustomQuadPoints(rawText) {
    const lines = rawText.split(/\r?\n/);
    const points = [];
    for (let line of lines) {
        let trimmed = line.trim();
        if (!trimmed) continue;
        let parts = trimmed.split(/[,;\s]+/);
        if (parts.length >= 2) {
            let xv = parseFloat(parts[0]);
            let yv = parseFloat(parts[1]);
            if (isFinite(xv) && isFinite(yv)) {
                points.push({ x: xv, y: yv });
            }
        }
    }
    return points;
}

function solveLinear3x3(A, b) {
    // Gaussian elimination with partial pivoting for the 3x3 system A * beta = b
    const M = [
        [A[0][0], A[0][1], A[0][2], b[0]],
        [A[1][0], A[1][1], A[1][2], b[1]],
        [A[2][0], A[2][1], A[2][2], b[2]]
    ];
    let maxAbs = 0;
    for (let i = 0; i < 3; i++) for (let j = 0; j < 3; j++) maxAbs = Math.max(maxAbs, Math.abs(A[i][j]));
    const tol = 1e-12 * Math.max(1, maxAbs);

    for (let col = 0; col < 3; col++) {
        let pivotRow = col;
        for (let row = col + 1; row < 3; row++) {
            if (Math.abs(M[row][col]) > Math.abs(M[pivotRow][col])) {
                pivotRow = row;
            }
        }
        [M[col], M[pivotRow]] = [M[pivotRow], M[col]];
        if (Math.abs(M[col][col]) < tol) return null;

        for (let row = col + 1; row < 3; row++) {
            const factor = M[row][col] / M[col][col];
            for (let k = col; k <= 3; k++) {
                M[row][k] -= factor * M[col][k];
            }
        }
    }
    const beta = [0, 0, 0];
    for (let i = 2; i >= 0; i--) {
        let sum = M[i][3];
        for (let j = i + 1; j < 3; j++) {
            sum -= M[i][j] * beta[j];
        }
        beta[i] = sum / M[i][i];
    }
    return beta;
}

function showQuadError(message) {
    const box = document.getElementById("quadInsightBox");
    if (box) {
        box.style.borderTopColor = "#e74c3c";
        box.innerHTML = `<strong>Invalid input:</strong> ${message}`;
    }
}

function onQuadModeChange() {
    const modeEl = document.getElementById("quadDatasetMode");
    if (!modeEl) return;
    const mode = modeEl.value;
    const isCustom = (mode === "custom");
    const isSym = (mode === "sym_parabola");

    document.getElementById("quadCustomBox").style.display = isCustom ? "block" : "none";
    document.getElementById("quadSlidersRow").style.display = isCustom ? "none" : "flex";
    // The symmetric parabola is deterministic: the noise slider has no effect there
    document.getElementById("quadNoiseCol").style.display = isSym ? "none" : "block";
    document.getElementById("quadResampleBtnRow").style.display = (isCustom || isSym) ? "none" : "flex";

    runQuadraticLab();
}

function runQuadraticLab() {
    const modeEl = document.getElementById("quadDatasetMode");
    if (!modeEl) return;
    const mode = modeEl.value;

    let points = [];
    if (mode === "custom") {
        points = parseCustomQuadPoints(document.getElementById("quadCustomInput").value);
    } else {
        const nSamples = parseInt(document.getElementById("quadNRange").value, 10);
        const noiseSd = parseFloat(document.getElementById("quadNoiseRange").value);
        points = generateQuadraticDataset(mode, nSamples, noiseSd);
    }

    const n = points.length;
    const distinctX = new Set(points.map(p => p.x)).size;
    if (n < 3 || distinctX < 3) {
        showQuadError("at least 3 observations with 3 distinct x-values are required to fit a parabola.");
        return;
    }

    // Power sums for the normal equations
    let sx = 0, sx2 = 0, sx3 = 0, sx4 = 0;
    let sy = 0, sxy = 0, sx2y = 0;
    for (const p of points) {
        const x = p.x, y = p.y;
        const x2 = x * x;
        sx += x;
        sx2 += x2;
        sx3 += x2 * x;
        sx4 += x2 * x2;
        sy += y;
        sxy += x * y;
        sx2y += x2 * y;
    }

    const xBar = sx / n;
    const yBar = sy / n;

    let Sxx = 0, Syy = 0, Sxy = 0;
    for (const p of points) {
        const dx = p.x - xBar;
        const dy = p.y - yBar;
        Sxx += dx * dx;
        Syy += dy * dy;
        Sxy += dx * dy;
    }
    if (Sxx === 0 || Syy === 0) {
        showQuadError("x or y is constant, so the correlation and R² are undefined.");
        return;
    }

    // 1. Linear OLS Fit: y_hat = a + b * x
    const bLin = Sxy / Sxx;
    const aLin = yBar - bLin * xBar;
    const rXY = Sxy / Math.sqrt(Sxx * Syy);
    const r2Lin = rXY * rXY;

    let rssLin = 0;
    for (const p of points) {
        const e = p.y - (aLin + bLin * p.x);
        rssLin += e * e;
    }
    const adjR2Lin = n > 2 ? 1.0 - ((1.0 - r2Lin) * (n - 1)) / (n - 2) : r2Lin;

    // 2. Parabolic OLS Fit: y_hat = beta0 + beta1 * x + beta2 * x^2
    const beta = solveLinear3x3(
        [
            [n, sx, sx2],
            [sx, sx2, sx3],
            [sx2, sx3, sx4]
        ],
        [sy, sxy, sx2y]
    );
    if (!beta) {
        showQuadError("the normal equations are numerically singular for this dataset.");
        return;
    }
    const [b0, b1, b2] = beta;

    let rssQuad = 0;
    const yHatQuad = new Array(n);
    for (let i = 0; i < n; i++) {
        const x = points[i].x;
        const yh = b0 + b1 * x + b2 * x * x;
        yHatQuad[i] = yh;
        const e = points[i].y - yh;
        rssQuad += e * e;
    }

    const r2Quad = Math.max(0.0, Math.min(1.0, 1.0 - rssQuad / Syy));
    const adjR2Quad = n > 3 ? 1.0 - ((1.0 - r2Quad) * (n - 1)) / (n - 3) : r2Quad;

    // 3. Verify R^2_quad == r(Y, Y_hat_quad)^2
    const yhBar = yHatQuad.reduce((a, b) => a + b, 0) / n;
    let numCorr = 0, denYh = 0;
    for (let i = 0; i < n; i++) {
        const dy = points[i].y - yBar;
        const dyh = yHatQuad[i] - yhBar;
        numCorr += dy * dyh;
        denYh += dyh * dyh;
    }
    const rFitted2 = denYh > 0 ? Math.pow(numCorr / Math.sqrt(Syy * denYh), 2) : 0.0;
    const gainR2 = r2Quad - r2Lin;

    // Format equations
    const sLin = bLin >= 0 ? "+" : "−";
    const sB1 = b1 >= 0 ? "+" : "−";
    const sB2 = b2 >= 0 ? "+" : "−";
    const eqLin = `ŷ = ${aLin.toFixed(3)} ${sLin} ${Math.abs(bLin).toFixed(3)}x`;
    const eqQuad = `ŷ = ${b0.toFixed(3)} ${sB1} ${Math.abs(b1).toFixed(3)}x ${sB2} ${Math.abs(b2).toFixed(3)}x²`;

    // Update Tables
    document.getElementById("quadLinEq").innerText = eqLin;
    document.getElementById("quadLinRss").innerText = rssLin.toFixed(3);
    document.getElementById("quadLinR2").innerText = r2Lin.toFixed(4);
    document.getElementById("quadLinAdjR2").innerText = adjR2Lin.toFixed(4);

    document.getElementById("quadPolyEq").innerText = eqQuad;
    document.getElementById("quadPolyRss").innerText = rssQuad.toFixed(3);
    document.getElementById("quadPolyR2").innerText = r2Quad.toFixed(4);
    document.getElementById("quadPolyAdjR2").innerText = adjR2Quad.toFixed(4);

    document.getElementById("quadPearsonR").innerText = rXY.toFixed(4);
    document.getElementById("quadPearsonR2").innerText = r2Lin.toFixed(4);
    document.getElementById("quadR2Check").innerText = r2Quad.toFixed(4);
    document.getElementById("quadFittedCorr2").innerText = rFitted2.toFixed(4);
    document.getElementById("quadGainR2").innerText = `+${Math.max(0, gainR2).toFixed(4)}`;

    // Dynamic Analytical Callout
    const box = document.getElementById("quadInsightBox");
    if (box) {
        if (Math.abs(gainR2) < 0.015) {
            box.style.borderTopColor = "#2ecc71";
            box.innerHTML = `<strong>Near-Coincidence (R²<sub>quad</sub> ≈ r²<sub>XY</sub>):</strong> Adding the <em>x²</em> term increases explained variance by only <strong>+${Math.max(0, gainR2).toFixed(4)}</strong> (estimated <em>β̂₂</em> = ${b2.toFixed(4)}). Consequently, <em>R²<sub>quad</sub></em> (${r2Quad.toFixed(4)}) closely coincides with the squared Pearson correlation <em>r²(X, Y)</em> (${r2Lin.toFixed(4)}). Exact equality requires <em>β̂₂ = 0</em> or fewer than three distinct x-values.`;
        } else {
            box.style.borderTopColor = "#9b59b6";
            box.innerHTML = `<strong>Divergence Between R²<sub>quad</sub> and r²<sub>XY</sub>:</strong> Because of substantial quadratic curvature (<em>β̂₂</em> = ${b2.toFixed(4)}), Pearson's linear correlation captures only <em>r²(X, Y) = ${(r2Lin * 100).toFixed(1)}%</em> of variance, whereas parabolic regression explains <strong>R²<sub>quad</sub> = ${(r2Quad * 100).toFixed(1)}%</strong> (+${(gainR2 * 100).toFixed(1)}% gain). Note that <em>R²<sub>quad</sub></em> still equals <em>r²(Y, Ŷ<sub>quad</sub>) = ${rFitted2.toFixed(4)}</em>, the squared correlation between observed and fitted values.`;
        }
    }

    renderQuadraticChart(points, aLin, bLin, b0, b1, b2);
}

function renderQuadraticChart(points, aLin, bLin, b0, b1, b2) {
    if (typeof Chart === "undefined") return;
    applyChartTheme();

    let xMin = Infinity, xMax = -Infinity;
    for (const p of points) {
        if (p.x < xMin) xMin = p.x;
        if (p.x > xMax) xMax = p.x;
    }
    const pad = Math.max(0.3, (xMax - xMin) * 0.06);
    const xStart = xMin - pad;
    const xEnd = xMax + pad;

    const linPts = [
        { x: xStart, y: aLin + bLin * xStart },
        { x: xEnd, y: aLin + bLin * xEnd }
    ];

    const polyPts = [];
    const steps = 80;
    for (let s = 0; s <= steps; s++) {
        const x = xStart + ((xEnd - xStart) * s) / steps;
        polyPts.push({ x: x, y: b0 + b1 * x + b2 * x * x });
    }

    const ctx = document.getElementById("quadRegChart").getContext("2d");
    if (quadRegChartInstance) quadRegChartInstance.destroy();

    quadRegChartInstance = new Chart(ctx, {
        type: "scatter",
        data: {
            datasets: [
                {
                    label: "Observed Data (xᵢ, yᵢ)",
                    data: points,
                    backgroundColor: "rgba(128, 128, 128, 0.6)",
                    borderColor: "rgba(128, 128, 128, 0.9)",
                    pointRadius: 4
                },
                {
                    label: "Linear OLS Fit (ŷ = a + b x)",
                    data: linPts,
                    type: "line",
                    borderColor: "#3498db",
                    borderWidth: 2.3,
                    borderDash: [6, 4],
                    pointRadius: 0,
                    fill: false
                },
                {
                    label: "Parabolic OLS Fit (ŷ = β₀ + β₁x + β₂x²)",
                    data: polyPts,
                    type: "line",
                    borderColor: "#9b59b6",
                    borderWidth: 2.8,
                    pointRadius: 0,
                    fill: false,
                    tension: 0.25
                }
            ]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            animation: false,
            scales: {
                x: { type: "linear", title: { display: true, text: "Predictor Variable (X)" }, min: xStart, max: xEnd },
                y: { type: "linear", title: { display: true, text: "Response Variable (Y)" } }
            }
        }
    });
}

function tryInitHomework9() {
    if (typeof Chart === "undefined" || !document.getElementById("poisPathsChart") || !document.getElementById("quadRegChart")) {
        setTimeout(tryInitHomework9, 50);
        return;
    }
    runPoissonLab();
    onQuadModeChange();
}

if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", tryInitHomework9);
} else {
    tryInitHomework9();
}
</script>
{% endraw %}
