---
layout: page
title: Correlation, Ordinary Least Squares Regression & Independence
description: Analytical derivation of OLS regression parameters, dual regression lines, geometric mean verification of Pearson's r, and formal proof that statistical independence implies uncorrelation.
img: assets/img/hmw8.jpg
importance: 8
category: Statistics
permalink: /projects/homework8/
giscus_comments: false
---

This assignment examines the mathematical connection between **linear correlation** and **Ordinary Least Squares (OLS) regression**. We derive the closed-form OLS estimators $$(a, b)$$ by minimizing the residual sum of squares, contrast the direct ($$Y$$ on $$X$$) and inverse ($$X$$ on $$Y$$) regression lines, prove that Pearson's correlation coefficient $$r$$ equals the signed geometric mean of the two regression slopes, and demonstrate formally why statistical independence implies uncorrelation while the converse fails in general.

---

### 1. The Concept of Linear Correlation & Its Relationship with Regression

#### Population and Sample Correlation

Let $$(X, Y)$$ be a pair of real-valued random variables with finite, non-zero variances $$\sigma_X^2 = \text{Var}(X) > 0$$ and $$\sigma_Y^2 = \text{Var}(Y) > 0$$. Their **covariance** measures joint linear co-variation:

$$
\text{Cov}(X, Y) = \mathbb{E}\left[(X - \mathbb{E}[X])(Y - \mathbb{E}[Y])\right] = \mathbb{E}[XY] - \mathbb{E}[X]\mathbb{E}[Y]
$$

Because covariance depends on the measurement units of $$X$$ and $$Y$$, normalizing by the product of standard deviations yields the dimensionless **Pearson correlation coefficient** $$\rho_{X,Y}$$:

$$
\rho_{X,Y} = \frac{\text{Cov}(X, Y)}{\sigma_X \sigma_Y}
$$

Given an empirical bivariate sample $$\{(x_i, y_i)\}_{i=1}^n$$ with sample means $$\bar{x} = \frac{1}{n}\sum_{i=1}^n x_i$$ and $$\bar{y} = \frac{1}{n}\sum_{i=1}^n y_i$$, define the centered sums of squares and cross-products:

$$
S_{xx} = \sum_{i=1}^n (x_i - \bar{x})^2, \qquad S_{yy} = \sum_{i=1}^n (y_i - \bar{y})^2, \qquad S_{xy} = \sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})
$$

The **sample Pearson correlation coefficient** $$r$$ is:

$$
r = \frac{S_{xy}}{\sqrt{S_{xx} \, S_{yy}}} = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^n (x_i - \bar{x})^2 \sum_{i=1}^n (y_i - \bar{y})^2}}
$$

#### Core Mathematical Properties of $$r$$

1. **Boundedness via Cauchy–Schwarz ($$-1 \le r \le 1$$):**
   By the Cauchy–Schwarz inequality in $$\mathbb{R}^n$$ applied to the centered vectors $$\tilde{\mathbf{x}} = (x_1 - \bar{x}, \dots, x_n - \bar{x})^\top$$ and $$\tilde{\mathbf{y}} = (y_1 - \bar{y}, \dots, y_n - \bar{y})^\top$$:

   $$
   \lvert\langle \tilde{\mathbf{x}}, \tilde{\mathbf{y}} \rangle\rvert \le \lVert\tilde{\mathbf{x}}\rVert_2 \, \lVert\tilde{\mathbf{y}}\rVert_2 \iff \lvert S_{xy}\rvert \le \sqrt{S_{xx} \, S_{yy}} \iff -1 \le r \le 1
   $$

   Equality $$\lvert r\rvert = 1$$ holds if and only if $$\tilde{\mathbf{y}} = c\,\tilde{\mathbf{x}}$$ for some scalar $$c \neq 0$$, meaning all observations lie strictly on a non-horizontal, non-vertical straight line; in that case $$r = +1$$ if $$c > 0$$ and $$r = -1$$ if $$c < 0$$.
2. **Geometric Interpretation:**
   $$r = \frac{\langle \tilde{\mathbf{x}}, \tilde{\mathbf{y}} \rangle}{\lVert\tilde{\mathbf{x}}\rVert_2 \lVert\tilde{\mathbf{y}}\rVert_2} = \cos\theta$$ is the cosine of the angle $$\theta \in [0, \pi]$$ between the mean-centered data vectors in $$\mathbb{R}^n$$. Orthogonality ($$\theta = \pi/2$$) corresponds to $$r = 0$$.
3. **Affine Invariance:**
   For any linear rescalings $$U = \alpha_1 + \beta_1 X$$ and $$V = \alpha_2 + \beta_2 Y$$ with $$\beta_1, \beta_2 \neq 0$$, $$r_{U,V} = \text{sgn}(\beta_1 \beta_2)\,r_{X,Y}$$. Thus $$r$$ is invariant to unit conversions (e.g., Celsius to Fahrenheit, meters to inches), which have $$\beta_1 \beta_2 > 0$$.

#### Structural Relationship Between Correlation and Linear Regression

While **correlation** treats $$X$$ and $$Y$$ symmetrically to quantify the strength and direction of linear association, **linear regression** is asymmetric: it designates a predictor (explanatory variable) and a response (dependent variable) to predict conditional expectation. Passing to standardized variables $$z_{x,i} = \frac{x_i - \bar{x}}{s_x}$$ and $$z_{y,i} = \frac{y_i - \bar{y}}{s_y}$$ (where $$s_x = \sqrt{S_{xx}/(n-1)}$$ and $$s_y = \sqrt{S_{yy}/(n-1)}$$), the least-squares regression line of $$Y$$ on $$X$$ takes the simple standardized form, with slope equal to $$r$$ and zero intercept:

$$
\hat{z}_y = r \, z_x \qquad \Longleftrightarrow \qquad \frac{\hat{y} - \bar{y}}{s_y} = r \left(\frac{x - \bar{x}}{s_x}\right)
$$

This reveals **regression toward the mean**: whenever $$\lvert r\rvert < 1$$, a predictor observation $$k$$ standard deviations away from $$\bar{x}$$ predicts a response only $$r \cdot k$$ standard deviations away from $$\bar{y}$$. Furthermore, partitioning total response variation ($$TSS = \sum (y_i - \bar{y})^2$$) into explained variation ($$ESS = \sum (\hat{y}_i - \bar{y})^2$$) and residual variation ($$RSS = \sum (y_i - \hat{y}_i)^2$$) yields, for simple linear regression with an intercept, the **Coefficient of Determination**:

$$
R^2 = \frac{ESS}{TSS} = 1 - \frac{RSS}{TSS} = r^2
$$

Thus, $$r^2 \in [0, 1]$$ equals the exact proportion of sample variance in $$Y$$ explained by linear regression on $$X$$.

<div class="my-4 p-4 rounded z-depth-1" style="background-color: rgba(128,128,128,0.03); border: 1px solid rgba(150,150,150,0.25);" markdown="0">
    <div class="row align-items-stretch">

        <!-- LEFT PANEL: DUAL REGRESSION LINES -->
        <div class="col-md-6 mb-4 mb-md-0 d-flex flex-column justify-content-between">
            <div class="text-center mb-2">
                <span class="badge badge-primary px-3 py-2 font-weight-bold" style="background-color: #3498db; font-size: 0.85rem;">
                    DUAL OLS REGRESSION LINES (0 &lt; r &lt; 1)
                </span>
                <p class="small text-muted mt-2 mb-0">Vertical vs. Horizontal Residual Minimization Intersecting at (x̄, ȳ)</p>
            </div>

            <svg viewBox="0 0 360 215" class="w-100 mt-auto" style="max-height: 215px; display: block; overflow: visible;">
                <!-- Axes -->
                <line x1="45" y1="180" x2="335" y2="180" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <line x1="45" y1="180" x2="45" y2="20" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <text x="330" y="196" fill="currentColor" font-size="11" font-weight="bold">X</text>
                <text x="30" y="25" fill="currentColor" font-size="11" font-weight="bold">Y</text>

                <!-- Scatter points -->
                <circle cx="95" cy="145" r="4" fill="currentColor" fill-opacity="0.65"/>
                <circle cx="125" cy="115" r="4" fill="currentColor" fill-opacity="0.65"/>
                <circle cx="155" cy="130" r="4" fill="currentColor" fill-opacity="0.65"/>
                <circle cx="225" cy="70" r="4" fill="currentColor" fill-opacity="0.65"/>
                <circle cx="255" cy="85" r="4" fill="currentColor" fill-opacity="0.65"/>
                <circle cx="285" cy="48" r="4" fill="currentColor" fill-opacity="0.65"/>

                <!-- Line 1: Y on X (shallower slope r * sy/sx) -->
                <line x1="65" y1="152" x2="315" y2="48" stroke="#3498db" stroke-width="2.4" />
                <text x="225" y="152" fill="#3498db" font-size="10" font-weight="bold">ŷ = a<tspan dy="2.5" font-size="7">Y|X</tspan><tspan dy="-2.5"> + b</tspan><tspan dy="2.5" font-size="7">Y|X</tspan><tspan dy="-2.5"> x</tspan></text>

                <!-- Line 2: X on Y (steeper slope sy / (r * sx)) -->
                <line x1="105" y1="172" x2="275" y2="28" stroke="#9b59b6" stroke-width="2.4" stroke-dasharray="5,3" />
                <text x="195" y="20" fill="#9b59b6" font-size="10" font-weight="bold">x̂ = a<tspan dy="2.5" font-size="7">X|Y</tspan><tspan dy="-2.5"> + b</tspan><tspan dy="2.5" font-size="7">X|Y</tspan><tspan dy="-2.5"> y</tspan></text>

                <!-- Vertical residual illustration -->
                <line x1="155" y1="130" x2="155" y2="115" stroke="#e74c3c" stroke-width="1.8" />
                <text x="159" y="126" fill="#e74c3c" font-size="9" font-weight="bold">eᵢ (vertical)</text>

                <!-- Horizontal residual illustration -->
                <line x1="255" y1="85" x2="208" y2="85" stroke="#e67e22" stroke-width="1.8" />
                <text x="212" y="97" fill="#e67e22" font-size="9" font-weight="bold">dᵢ (horiz.)</text>

                <!-- Centroid (x_bar, y_bar) -->
                <circle cx="190" cy="100" r="5" fill="#2ecc71" stroke="#ffffff" stroke-width="1.2" />
                <text x="198" y="109" fill="#2ecc71" font-size="10" font-weight="bold">(x̄, ȳ)</text>
            </svg>
        </div>

        <!-- RIGHT PANEL: UNCORRELATED != INDEPENDENT -->
        <div class="col-md-6 d-flex flex-column justify-content-between pl-md-4">
            <div class="text-center mb-2">
                <span class="badge badge-primary px-3 py-2 font-weight-bold" style="background-color: #e67e22; font-size: 0.85rem;">
                    UNCORRELATED (ρ = 0) ≠ INDEPENDENT
                </span>
                <p class="small text-muted mt-2 mb-0">Deterministic Dependence Y = X² with Zero Linear Correlation</p>
            </div>

            <svg viewBox="0 0 360 215" class="w-100 mt-auto" style="max-height: 215px; display: block; overflow: visible;">
                <!-- Axes (X axis passes through the vertex of the parabola, i.e. Y = 0) -->
                <line x1="45" y1="160" x2="335" y2="160" stroke="currentColor" stroke-opacity="0.4" stroke-width="2" />
                <line x1="190" y1="185" x2="190" y2="20" stroke="currentColor" stroke-opacity="0.4" stroke-width="1.5" stroke-dasharray="3,3" />
                <text x="330" y="176" fill="currentColor" font-size="11" font-weight="bold">X</text>
                <text x="196" y="25" fill="currentColor" font-size="11" font-weight="bold">Y</text>

                <!-- Parabola curve -->
                <path d="M 80 45 Q 190 275, 300 45" fill="none" stroke="#9b59b6" stroke-width="2" stroke-opacity="0.6" />
                <text x="305" y="40" fill="#9b59b6" font-size="10" font-weight="bold">Y = X²</text>

                <!-- Symmetric points -->
                <circle cx="90" cy="63" r="4" fill="#9b59b6"/>
                <circle cx="120" cy="108" r="4" fill="#9b59b6"/>
                <circle cx="155" cy="145" r="4" fill="#9b59b6"/>
                <circle cx="190" cy="160" r="4" fill="#9b59b6"/>
                <circle cx="225" cy="145" r="4" fill="#9b59b6"/>
                <circle cx="260" cy="108" r="4" fill="#9b59b6"/>
                <circle cx="290" cy="63" r="4" fill="#9b59b6"/>

                <!-- Flat OLS Regression Line y = mean of Y -->
                <line x1="65" y1="113" x2="315" y2="113" stroke="#e74c3c" stroke-width="2.4" stroke-dasharray="6,3" />
                <text x="215" y="103" fill="#e74c3c" font-size="10" font-weight="bold">ŷ = ȳ (slope b = 0, r = 0)</text>
            </svg>
        </div>

    </div>
</div>

---

### 2. Solving the OLS Regression Problem & Both Regression Lines

#### Derivation of the OLS Estimators $$(a, b)$$ for $$Y$$ on $$X$$

Consider the simple linear model $$\hat{y}_i = a + b x_i$$ predicting $$Y$$ from $$X$$. We seek the intercept $$a \in \mathbb{R}$$ and slope $$b \in \mathbb{R}$$ that minimize the **Residual Sum of Squares (RSS)**, i.e., the sum of squared vertical distances between observed values $$y_i$$ and fitted values $$\hat{y}_i$$:

$$
\min_{a, b \in \mathbb{R}} \; \mathcal{J}(a, b) = \sum_{i=1}^n e_i^2 = \sum_{i=1}^n (y_i - a - b x_i)^2
$$

**Step 1 — First-Order Necessary Conditions (Normal Equations):**
Taking partial derivatives with respect to $$a$$ and $$b$$ and setting them equal to zero:

$$
\frac{\partial \mathcal{J}}{\partial a} = -2 \sum_{i=1}^n (y_i - a - b x_i) = 0 \implies \sum_{i=1}^n y_i = n a + b \sum_{i=1}^n x_i
$$

$$
\frac{\partial \mathcal{J}}{\partial b} = -2 \sum_{i=1}^n x_i (y_i - a - b x_i) = 0 \implies \sum_{i=1}^n x_i y_i = a \sum_{i=1}^n x_i + b \sum_{i=1}^n x_i^2
$$

Dividing the first normal equation by $$n$$ immediately yields the **intercept formula**, proving that the OLS line passes through the sample centroid $$(\bar{x}, \bar{y})$$:

$$
a = \bar{y} - b\bar{x}
$$

**Step 2 — Solving for the Slope $$b$$:**
Substituting $$a = \bar{y} - b\bar{x}$$ into the second normal equation gives:

$$
\sum_{i=1}^n x_i y_i = (\bar{y} - b\bar{x}) \sum_{i=1}^n x_i + b \sum_{i=1}^n x_i^2 \implies \sum_{i=1}^n x_i y_i - n\bar{x}\bar{y} = b \left(\sum_{i=1}^n x_i^2 - n\bar{x}^2\right)
$$

Using the algebraic identities $$\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^n x_i y_i - n\bar{x}\bar{y} = S_{xy}$$ and $$\sum_{i=1}^n (x_i - \bar{x})^2 = \sum_{i=1}^n x_i^2 - n\bar{x}^2 = S_{xx}$$, assuming $$S_{xx} > 0$$ (i.e., at least two distinct values of $$x_i$$), we obtain:

$$
b_{Y\mid X} = \frac{S_{xy}}{S_{xx}} = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^n (x_i - \bar{x})^2} = r \frac{s_y}{s_x}, \qquad a_{Y\mid X} = \bar{y} - b_{Y\mid X}\bar{x}
$$

**Step 3 — Second-Order Sufficiency (Strict Convexity):**
The Hessian matrix of $$\mathcal{J}(a, b)$$ is constant and positive definite whenever $$S_{xx} > 0$$:

$$
\mathbf{H} = \begin{pmatrix} \frac{\partial^2 \mathcal{J}}{\partial a^2} & \frac{\partial^2 \mathcal{J}}{\partial a \partial b} \\ \frac{\partial^2 \mathcal{J}}{\partial b \partial a} & \frac{\partial^2 \mathcal{J}}{\partial b^2} \end{pmatrix} = \begin{pmatrix} 2n & 2\sum x_i \\ 2\sum x_i & 2\sum x_i^2 \end{pmatrix}, \qquad \det(\mathbf{H}) = 4n \sum_{i=1}^n (x_i - \bar{x})^2 = 4n S_{xx} > 0
$$

Since $$2n > 0$$ and $$\det(\mathbf{H}) > 0$$, $$\mathbf{H}$$ is positive definite, hence $$(a_{Y\mid X}, b_{Y\mid X})$$ is the unique global minimizer of $$\mathcal{J}(a, b)$$.

#### Both Regression Lines & Verification of the Geometric Mean Identity

By symmetry, reversing the roles of predictor and response defines the **inverse regression line of $$X$$ on $$Y$$**, which minimizes the sum of squared **horizontal** residuals $$\sum_{i=1}^n (x_i - a_{X\mid Y} - b_{X\mid Y} y_i)^2$$:

| Regression Direction | Objective Minimized | Regression Equation | Slope Coefficient | Intercept Coefficient |
| :--- | :--- | :--- | :--- | :--- |
| **Direct ($$Y$$ on $$X$$)** | Vertical RSS $$\sum (y_i - \hat{y}_i)^2$$ | $$\hat{y} = a_{Y\mid X} + b_{Y\mid X} x$$ | $$b_{Y\mid X} = \frac{S_{xy}}{S_{xx}} = r \frac{s_y}{s_x}$$ | $$a_{Y\mid X} = \bar{y} - b_{Y\mid X}\bar{x}$$ |
| **Inverse ($$X$$ on $$Y$$)** | Horizontal RSS $$\sum (x_i - \hat{x}_i)^2$$ | $$\hat{x} = a_{X\mid Y} + b_{X\mid Y} y$$ | $$b_{X\mid Y} = \frac{S_{xy}}{S_{yy}} = r \frac{s_x}{s_y}$$ | $$a_{X\mid Y} = \bar{x} - b_{X\mid Y}\bar{y}$$ |

**Algebraic Verification that $$r$$ Equals the Geometric Mean of the Regression Coefficients:**
Multiplying the two regression slopes $$b_{Y\mid X}$$ and $$b_{X\mid Y}$$ yields:

$$
b_{Y\mid X} \cdot b_{X\mid Y} = \left(\frac{S_{xy}}{S_{xx}}\right) \cdot \left(\frac{S_{xy}}{S_{yy}}\right) = \frac{S_{xy}^2}{S_{xx} \, S_{yy}} = \left(\frac{S_{xy}}{\sqrt{S_{xx} \, S_{yy}}}\right)^2 = r^2
$$

Equivalently, in terms of sample standard deviations:

$$
b_{Y\mid X} \cdot b_{X\mid Y} = \left(r \frac{s_y}{s_x}\right)\left(r \frac{s_x}{s_y}\right) = r^2
$$

Since $$S_{xx} > 0$$ and $$S_{yy} > 0$$, both $$b_{Y\mid X}$$ and $$b_{X\mid Y}$$ share the exact same algebraic sign as $$S_{xy}$$ (and hence $$r$$), so their product $$b_{Y\mid X} b_{X\mid Y} = r^2 \ge 0$$ is always non-negative. Taking the signed geometric mean recovers $$r$$ identically:

$$
\text{sgn}(b_{Y\mid X}) \sqrt{b_{Y\mid X} \cdot b_{X\mid Y}} = \text{sgn}(r)\sqrt{r^2} = \text{sgn}(r)\,\lvert r\rvert = r
$$

* **Geometric Consequences:**
  1. When $$r = \pm 1$$, $$b_{X\mid Y} = 1/b_{Y\mid X}$$, so both regression lines collapse onto a single exact line.
  2. When $$0 < \lvert r\rvert < 1$$, plotting the second line in the $$(x, y)$$-plane gives $$y = -\frac{a_{X\mid Y}}{b_{X\mid Y}} + \frac{1}{b_{X\mid Y}} x$$ with slope $$\frac{1}{b_{X\mid Y}} = \frac{s_y}{r s_x}$$. It has the same sign as $$b_{Y\mid X} = r\frac{s_y}{s_x}$$ but is strictly steeper in absolute value, by a factor of $$1/r^2 > 1$$.
  3. When $$r = 0$$, $$b_{Y\mid X} = 0$$ (horizontal line $$y = \bar{y}$$) and $$b_{X\mid Y} = 0$$ (vertical line $$x = \bar{x}$$), making the two regression lines perpendicular.

---

### 3. Proof That Statistical Independence Implies Uncorrelation

#### Theorem & Formal Proof

**Theorem:** Let $$X$$ and $$Y$$ be two random variables defined on a probability space $$(\Omega, \mathcal{F}, P)$$ with finite second moments ($$\mathbb{E}[X^2] < \infty$$, $$\mathbb{E}[Y^2] < \infty$$) and positive variances ($$\sigma_X, \sigma_Y > 0$$). If $$X$$ and $$Y$$ are **statistically independent** ($$X \perp\!\!\!\perp Y$$), then they are **uncorrelated**:

$$
X \perp\!\!\!\perp Y \implies \text{Cov}(X, Y) = 0 \implies \rho_{X,Y} = 0
$$

**Proof (Continuous Case via Joint Density Factorization):**
Independence means $$P(X \in A, Y \in B) = P(X \in A)\,P(Y \in B)$$ for all Borel sets $$A, B$$. When $$(X, Y)$$ admits a joint density, this is equivalent to the factorization, for almost every $$(x, y) \in \mathbb{R}^2$$, of the joint density into the product of the marginal densities:

$$
f_{X,Y}(x, y) = f_X(x) \, f_Y(y)
$$

Because $$\mathbb{E}[\lvert X\rvert] \le \sqrt{\mathbb{E}[X^2]} < \infty$$ and $$\mathbb{E}[\lvert Y\rvert] \le \sqrt{\mathbb{E}[Y^2]} < \infty$$ (Cauchy–Schwarz / Jensen), Tonelli's theorem gives $$\iint \lvert x y\rvert f_X(x) f_Y(y)\,dx\,dy = \mathbb{E}[\lvert X\rvert]\,\mathbb{E}[\lvert Y\rvert] < \infty$$, so the function $$(x, y) \mapsto x y f_X(x) f_Y(y)$$ is integrable on $$\mathbb{R}^2$$. Fubini's theorem then allows us to separate the iterated integral:

$$
\begin{aligned}
\mathbb{E}[XY] &= \iint_{\mathbb{R}^2} x y \, f_{X,Y}(x, y) \, dx \, dy \\
&= \iint_{\mathbb{R}^2} x y \, f_X(x) \, f_Y(y) \, dx \, dy \\
&= \left(\int_{-\infty}^{+\infty} x \, f_X(x) \, dx\right) \left(\int_{-\infty}^{+\infty} y \, f_Y(y) \, dy\right) \\
&= \mathbb{E}[X] \cdot \mathbb{E}[Y]
\end{aligned}
$$

*(For discrete random variables, replacing integrals with double sums over the joint PMF $$p_{X,Y}(x,y) = p_X(x)p_Y(y)$$ yields $$\mathbb{E}[XY] = \sum_x \sum_y x y p_X(x) p_Y(y) = \left(\sum_x x p_X(x)\right)\left(\sum_y y p_Y(y)\right) = \mathbb{E}[X]\mathbb{E}[Y]$$ identically. In full generality, independence means that the joint law of $$(X,Y)$$ is the product measure of the two marginal laws, and the same Fubini argument applies.)*

Substituting $$\mathbb{E}[XY] = \mathbb{E}[X]\mathbb{E}[Y]$$ into the covariance identity gives:

$$
\text{Cov}(X, Y) = \mathbb{E}[XY] - \mathbb{E}[X]\mathbb{E}[Y] = \mathbb{E}[X]\mathbb{E}[Y] - \mathbb{E}[X]\mathbb{E}[Y] = 0
$$

Consequently, the Pearson correlation coefficient vanishes:

$$
\rho_{X,Y} = \frac{\text{Cov}(X, Y)}{\sigma_X \sigma_Y} = \frac{0}{\sigma_X \sigma_Y} = 0 \qquad \blacksquare
$$

#### Why the Converse Is False (Counterexample & Gaussian Exception)

Uncorrelatedness ($$\rho_{X,Y} = 0$$) rules out *linear* association only; it does **not** imply statistical independence:

* **Explicit Counterexample:** Let $$X \sim \text{Uniform}(-1, 1)$$ (so $$f_X(x) = \frac{1}{2}$$ on $$[-1, 1]$$, symmetric around $$0$$) and define $$Y = X^2$$. Then $$Y$$ is completely determined by $$X$$, so the two variables are not independent. Formally, since $$Y > 0.25 \iff \lvert X\rvert > 0.5$$:

  $$
  P(X \in [0, 0.1],\; Y > 0.25) = 0 \;\neq\; P(X \in [0, 0.1])\,P(Y > 0.25) = 0.05 \cdot 0.5 = 0.025
  $$

  Yet by odd-function symmetry:

  $$
  \mathbb{E}[X] = \int_{-1}^1 \frac{x}{2}\,dx = 0, \qquad \mathbb{E}[XY] = \mathbb{E}[X^3] = \int_{-1}^1 \frac{x^3}{2}\,dx = 0 \implies \text{Cov}(X, Y) = 0 \implies \rho_{X,Y} = 0
  $$

* **Bivariate Normal Exception:** If $$(X, Y)$$ are **jointly** bivariate normal, $$\mathcal{N}_2(\boldsymbol{\mu}, \boldsymbol{\Sigma})$$ with $$\sigma_X, \sigma_Y > 0$$ and $$\lvert\rho\rvert < 1$$, the off-diagonal covariance entry $$\Sigma_{12} = \rho \sigma_X \sigma_Y = 0$$ causes the joint density to factorize into the product of the marginals, making $$\rho_{X,Y} = 0 \iff X \perp\!\!\!\perp Y$$ an exact equivalence. Joint normality is essential: two variables that are each normally distributed *marginally* can be uncorrelated yet dependent.

---

### 4. Interactive Dual-Regression & Correlation Verification Suite

Select a preset bivariate dataset or enter **any custom set of `(x, y)` pairs** below to compute both OLS regression lines ($$Y$$ on $$X$$ and $$X$$ on $$Y$$), visualize their intersection at the centroid $$(\bar{x}, \bar{y})$$, and verify numerically that $$r = \text{sgn}(b_{Y\mid X})\sqrt{b_{Y\mid X} \cdot b_{X\mid Y}}$$.

<div class="card py-4 my-4 z-depth-1" style="background-color: transparent; border: 1px solid rgba(150,150,150,0.3);" markdown="0">
    <h5 class="text-center mb-4 font-weight-bold">Bivariate Regression & Correlation Geometric Mean Engine</h5>

    <!-- Controls (3 Structured Rows) -->
    <div class="px-4 mb-3">
        <!-- ROW 1: Dataset Selector -->
        <div class="d-flex flex-column flex-md-row align-items-center justify-content-center mb-3">
            <label for="regDatasetMode" class="font-weight-bold mb-2 mb-md-0 mr-md-3" style="white-space: nowrap;">
                Bivariate Dataset (X, Y):
            </label>
            <select id="regDatasetMode" class="form-control" style="max-width: 520px; background-color: rgba(128,128,128,0.05); color: inherit;" onchange="onRegModeChange()">
                <option value="pos_linear">Dataset 1: Positive Linear Association (CPU Load vs. Power Draw)</option>
                <option value="neg_linear">Dataset 2: Negative Linear Association (Cache Size vs. Miss Rate)</option>
                <option value="weak_noisy">Dataset 3: Moderate Correlation (Study Hours vs. Exam Score)</option>
                <option value="quad_uncorr">Dataset 4: Uncorrelated Non-Linear Y = X² (r = 0, Dependent)</option>
                <option value="custom">Custom Dataset: Enter Any (x, y) Coordinate Pairs</option>
            </select>
        </div>

        <!-- ROW 2: Sliders for Synthetic Dataset Generation -->
        <div class="row justify-content-center mb-3" id="regSlidersRow">
            <div class="col-md-5 mb-2 mb-md-0 text-center">
                <label class="font-weight-bold d-block text-center">Sample Size (n): <span id="regNVal" style="color: #3498db;">40</span></label>
                <input type="range" id="regNRange" class="custom-range" min="10" max="150" step="5" value="40" oninput="document.getElementById('regNVal').innerText = this.value; runRegressionEngine();">
            </div>
            <div class="col-md-5 text-center" id="regNoiseCol">
                <label class="font-weight-bold d-block text-center">Noise Dispersion (σ<sub>e</sub>): <span id="regNoiseVal" style="color: #9b59b6;">1.20</span></label>
                <input type="range" id="regNoiseRange" class="custom-range" min="0.10" max="4.00" step="0.10" value="1.20" oninput="document.getElementById('regNoiseVal').innerText = parseFloat(this.value).toFixed(2); runRegressionEngine();">
            </div>
        </div>

        <!-- Custom Dataset Textarea (Shown when 'custom' is selected) -->
        <div id="regCustomBox" class="mb-3 mx-auto text-center" style="display: none; max-width: 650px;">
            <label class="font-weight-bold d-block text-center">Enter Bivariate Pairs <code>x, y</code> (one observation per line):</label>
            <textarea id="regCustomInput" rows="5" class="form-control text-monospace text-center" style="background-color: rgba(128,128,128,0.05); color: inherit; font-size: 0.85rem;" oninput="runRegressionEngine()">1.0, 2.3
2.0, 3.8
3.0, 5.1
4.0, 6.9
5.0, 8.2
6.0, 9.5
7.0, 11.4
8.0, 12.6
9.0, 14.1
10.0, 15.8</textarea>
            <small class="text-muted d-block mt-1">Accepts comma, semicolon, or tab-separated numeric pairs (decimal point, not decimal comma). Requires at least 2 distinct x values and 2 distinct y values.</small>
        </div>

        <!-- ROW 3: Resample Button -->
        <div class="d-flex justify-content-center mb-2" id="regResampleBtnRow">
            <button type="button" class="btn btn-sm btn-outline-primary px-4" onclick="runRegressionEngine()">Generate New Sample (X, Y)</button>
        </div>
    </div>

    <!-- Summary Sufficient Statistics Table -->
    <div class="px-4 mb-4">
        <div class="table-responsive">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">Sample Size (n)</th>
                        <th class="text-center">Centroid (x̄, ȳ)</th>
                        <th class="text-center">S<sub>xx</sub></th>
                        <th class="text-center">S<sub>yy</sub></th>
                        <th class="text-center">S<sub>xy</sub></th>
                        <th class="text-center">Coefficient of Det. (R² = r²)</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td id="regStatN" class="font-weight-bold text-center">-</td>
                        <td id="regStatCentroid" class="text-center" style="color: #2ecc71; font-weight: bold;">-</td>
                        <td id="regStatSxx" class="text-center">-</td>
                        <td id="regStatSyy" class="text-center">-</td>
                        <td id="regStatSxy" class="text-center">-</td>
                        <td id="regStatR2" class="font-weight-bold text-center" style="color: #e67e22;">-</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <!-- Both Regression Lines Comparison Table -->
    <div class="px-4 mb-4">
        <h6 class="font-weight-bold text-center mb-2">1. Computed OLS Regression Lines (Direct vs. Inverse)</h6>
        <div class="table-responsive">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">Regression Model</th>
                        <th class="text-center">Intercept (a)</th>
                        <th class="text-center">Slope Coefficient (b)</th>
                        <th class="text-center">Fitted Line Equation</th>
                        <th class="text-center">Minimized Residual Sum of Squares (vertical for Line 1, horizontal for Line 2)</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #3498db;">Line 1: Y on X (Vertical OLS)</td>
                        <td id="line1A" class="text-center">-</td>
                        <td id="line1B" class="font-weight-bold text-center" style="color: #3498db;">-</td>
                        <td id="line1Eq" class="text-monospace text-center">-</td>
                        <td id="line1Rss" class="text-center">-</td>
                    </tr>
                    <tr>
                        <td class="font-weight-bold text-center" style="color: #9b59b6;">Line 2: X on Y (Horizontal OLS)</td>
                        <td id="line2A" class="text-center">-</td>
                        <td id="line2B" class="font-weight-bold text-center" style="color: #9b59b6;">-</td>
                        <td id="line2Eq" class="text-monospace text-center">-</td>
                        <td id="line2Rss" class="text-center">-</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <!-- Geometric Mean Verification Table -->
    <div class="px-4 mb-4">
        <h6 class="font-weight-bold text-center mb-2">2. Verification: Pearson's r vs. Geometric Mean of Regression Coefficients</h6>
        <div class="table-responsive">
            <table class="table table-sm table-bordered text-center mb-0" style="color: inherit; border-color: rgba(150,150,150,0.3);">
                <thead style="background-color: rgba(128,128,128,0.1);">
                    <tr>
                        <th class="text-center">Slope Product (b<sub>Y|X</sub> · b<sub>X|Y</sub>)</th>
                        <th class="text-center">Signed Geometric Mean sgn(b)·√(b<sub>Y|X</sub>·b<sub>X|Y</sub>)</th>
                        <th class="text-center">Direct Pearson r = S<sub>xy</sub> / √(S<sub>xx</sub>·S<sub>yy</sub>)</th>
                        <th class="text-center">Absolute Discrepancy |r − GeomMean|</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td id="verProd" class="text-center">-</td>
                        <td id="verGeomMean" class="font-weight-bold text-center" style="color: #2ecc71;">-</td>
                        <td id="verDirectR" class="font-weight-bold text-center" style="color: #3498db;">-</td>
                        <td id="verDiff" class="text-monospace text-center">-</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <hr class="w-75 mx-auto mb-4" style="border-color: rgba(150,150,150,0.2);">

    <!-- Scatter + Dual Regression Plot -->
    <div class="px-4">
        <div class="row justify-content-center">
            <div class="col-lg-10">
                <h6 class="font-weight-bold text-center mb-3">Scatter Plot, Centroid (x̄, ȳ) & Dual OLS Regression Lines</h6>
                <div style="position: relative; width: 100%; height: 320px;">
                    <canvas id="dualRegChart"></canvas>
                </div>
            </div>
        </div>
    </div>

    <!-- Dynamic Interpretation Box -->
    <div class="px-4 mt-3">
        <div id="regInterpretationBox" class="p-3 rounded text-center" style="background-color: rgba(128,128,128,0.07); border-top: 3px solid #3498db;">
            Initializing bivariate regression & correlation engine...
        </div>
    </div>
</div>

<!-- Interactive Scripts -->
{% raw %}
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script>
let dualRegChartInstance = null;

function randNormal() {
    let u = 0, v = 0;
    while (u === 0) u = Math.random();
    while (v === 0) v = Math.random();
    return Math.sqrt(-2.0 * Math.log(u)) * Math.cos(2.0 * Math.PI * v);
}

function generateRegressionDataset(mode, n, noiseSd) {
    const points = [];
    if (mode === "pos_linear") {
        for (let i = 0; i < n; i++) {
            let x = 1.0 + (9.0 * i) / Math.max(1, n - 1);
            let y = 3.0 + 1.4 * x + noiseSd * randNormal();
            points.push({ x, y });
        }
    } else if (mode === "neg_linear") {
        for (let i = 0; i < n; i++) {
            let x = 1.0 + (9.0 * i) / Math.max(1, n - 1);
            let y = 18.0 - 1.3 * x + noiseSd * randNormal();
            points.push({ x, y });
        }
    } else if (mode === "weak_noisy") {
        for (let i = 0; i < n; i++) {
            let x = 1.0 + (9.0 * i) / Math.max(1, n - 1);
            let y = 8.0 + 0.65 * x + (noiseSd * 1.8) * randNormal();
            points.push({ x, y });
        }
    } else if (mode === "quad_uncorr") {
        // Exact symmetric x grid on [-3, 3] so S_xy = 0 (r = 0) while Y = X^2
        for (let i = 0; i < n; i++) {
            let x = -3.0 + (6.0 * i) / Math.max(1, n - 1);
            let y = x * x;
            points.push({ x, y });
        }
    }
    return points;
}

function parseCustomRegressionPoints(rawText) {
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

function onRegModeChange() {
    const modeEl = document.getElementById("regDatasetMode");
    if (!modeEl) return;
    const mode = modeEl.value;
    const isCustom = (mode === "custom");
    const isQuad = (mode === "quad_uncorr");

    document.getElementById("regCustomBox").style.display = isCustom ? "block" : "none";
    document.getElementById("regSlidersRow").style.display = isCustom ? "none" : "flex";
    // Dataset 4 is deterministic: the noise slider has no effect there
    document.getElementById("regNoiseCol").style.display = isQuad ? "none" : "block";
    document.getElementById("regResampleBtnRow").style.display = (isCustom || isQuad) ? "none" : "flex";

    runRegressionEngine();
}

function showRegError(message) {
    const box = document.getElementById("regInterpretationBox");
    if (box) {
        box.style.borderTopColor = "#e74c3c";
        box.innerHTML = `<strong>Invalid input:</strong> ${message}`;
    }
}

function runRegressionEngine() {
    const modeEl = document.getElementById("regDatasetMode");
    if (!modeEl) return;
    const mode = modeEl.value;

    let points = [];
    if (mode === "custom") {
        points = parseCustomRegressionPoints(document.getElementById("regCustomInput").value);
    } else {
        const nSamples = parseInt(document.getElementById("regNRange").value, 10);
        const noiseSd = parseFloat(document.getElementById("regNoiseRange").value);
        points = generateRegressionDataset(mode, nSamples, noiseSd);
    }

    const n = points.length;
    if (n < 2) {
        showRegError("at least 2 valid (x, y) pairs are required.");
        return;
    }

    // 1. Sample Means
    let sumX = 0.0, sumY = 0.0;
    for (let p of points) {
        sumX += p.x;
        sumY += p.y;
    }
    const xBar = sumX / n;
    const yBar = sumY / n;

    // 2. Sums of Squares & Cross-Products
    let Sxx = 0.0, Syy = 0.0, Sxy = 0.0;
    for (let p of points) {
        let dx = p.x - xBar;
        let dy = p.y - yBar;
        Sxx += dx * dx;
        Syy += dy * dy;
        Sxy += dx * dy;
    }

    if (Sxx === 0) {
        showRegError("all x values are identical (S<sub>xx</sub> = 0), so the regression of Y on X is undefined.");
        return;
    }
    if (Syy === 0) {
        showRegError("all y values are identical (S<sub>yy</sub> = 0), so r and the regression of X on Y are undefined.");
        return;
    }

    // 3. Direct Pearson r
    const rDirect = Sxy / Math.sqrt(Sxx * Syy);
    const r2 = rDirect * rDirect;

    // 4. Regression Line 1: Y on X (y_hat = a1 + b1 * x)
    const b1 = Sxy / Sxx;
    const a1 = yBar - b1 * xBar;

    // 5. Regression Line 2: X on Y (x_hat = a2 + b2 * y)
    const b2 = Sxy / Syy;
    const a2 = xBar - b2 * yBar;

    // 6. Residual Sums of Squares
    let rss1 = 0.0, rss2 = 0.0;
    for (let p of points) {
        let ey = p.y - (a1 + b1 * p.x);
        let ex = p.x - (a2 + b2 * p.y);
        rss1 += ey * ey;
        rss2 += ex * ex;
    }

    // 7. Geometric Mean Verification
    const slopeProduct = b1 * b2;
    const signFactor = Math.abs(Sxy) < 1e-12 ? 0.0 : (Sxy > 0 ? 1.0 : -1.0);
    const geomMean = signFactor * Math.sqrt(Math.max(0.0, slopeProduct));
    const discrepancy = Math.abs(rDirect - geomMean);

    // Format equations
    const sign1 = b1 >= 0 ? "+" : "−";
    const sign2 = b2 >= 0 ? "+" : "−";
    const eq1 = `ŷ = ${a1.toFixed(3)} ${sign1} ${Math.abs(b1).toFixed(3)}x`;
    const eq2 = `x̂ = ${a2.toFixed(3)} ${sign2} ${Math.abs(b2).toFixed(3)}y`;

    // Update Summary Tables
    document.getElementById("regStatN").innerText = n;
    document.getElementById("regStatCentroid").innerText = `(${xBar.toFixed(3)}, ${yBar.toFixed(3)})`;
    document.getElementById("regStatSxx").innerText = Sxx.toFixed(3);
    document.getElementById("regStatSyy").innerText = Syy.toFixed(3);
    document.getElementById("regStatSxy").innerText = Sxy.toFixed(3);
    document.getElementById("regStatR2").innerText = `${r2.toFixed(4)} (${(r2 * 100).toFixed(1)}%)`;

    document.getElementById("line1A").innerText = a1.toFixed(4);
    document.getElementById("line1B").innerText = b1.toFixed(4);
    document.getElementById("line1Eq").innerText = eq1;
    document.getElementById("line1Rss").innerText = rss1.toFixed(3);

    document.getElementById("line2A").innerText = a2.toFixed(4);
    document.getElementById("line2B").innerText = b2.toFixed(4);
    document.getElementById("line2Eq").innerText = eq2;
    document.getElementById("line2Rss").innerText = rss2.toFixed(3);

    document.getElementById("verProd").innerText = slopeProduct.toFixed(6);
    document.getElementById("verGeomMean").innerText = geomMean.toFixed(6);
    document.getElementById("verDirectR").innerText = rDirect.toFixed(6);
    document.getElementById("verDiff").innerText = discrepancy.toExponential(2);

    // Dynamic Interpretation
    const box = document.getElementById("regInterpretationBox");
    if (box) {
        if (Math.abs(rDirect) < 1e-6) {
            box.style.borderTopColor = "#e67e22";
            box.innerHTML = `<strong>Zero Linear Correlation (r ≈ 0):</strong> Both regression slopes vanish (<em>b<sub>Y|X</sub></em> = 0 and <em>b<sub>X|Y</sub></em> = 0), making the direct line <em>ŷ = ${yBar.toFixed(2)}</em> (horizontal) and the inverse line <em>x̂ = ${xBar.toFixed(2)}</em> (vertical) mutually perpendicular at centroid <strong>(${xBar.toFixed(2)}, ${yBar.toFixed(2)})</strong>. Note that <em>r = 0</em> indicates absence of a linear trend only: nonlinear deterministic structure (such as <em>Y = X²</em>) may still exist.`;
        } else {
            box.style.borderTopColor = "#2ecc71";
            box.innerHTML = `<strong>Geometric Mean Identity Verified:</strong> The product of the two regression slopes is <em>b<sub>Y|X</sub> · b<sub>X|Y</sub> = (${b1.toFixed(4)})(${b2.toFixed(4)}) = ${slopeProduct.toFixed(6)} = r²</em>. Taking the signed geometric mean yields <strong>${geomMean.toFixed(6)}</strong>, matching Pearson's correlation coefficient <strong>r = ${rDirect.toFixed(6)}</strong> up to machine precision. Both lines intersect at the centroid <strong>(${xBar.toFixed(2)}, ${yBar.toFixed(2)})</strong>.`;
        }
    }

    renderDualRegressionChart(points, xBar, yBar, a1, b1, a2, b2);
}

function renderDualRegressionChart(points, xBar, yBar, a1, b1, a2, b2) {
    if (typeof Chart === "undefined") return;

    let xMin = Infinity, xMax = -Infinity, yMin = Infinity, yMax = -Infinity;
    for (let p of points) {
        if (p.x < xMin) xMin = p.x;
        if (p.x > xMax) xMax = p.x;
        if (p.y < yMin) yMin = p.y;
        if (p.y > yMax) yMax = p.y;
    }

    const xPad = Math.max(0.5, (xMax - xMin) * 0.08);
    const yPad = Math.max(0.5, (yMax - yMin) * 0.08);
    const xStart = xMin - xPad;
    const xEnd = xMax + xPad;
    const yStart = yMin - yPad;
    const yEnd = yMax + yPad;

    // Line 1 endpoints: (x, a1 + b1 * x)
    const line1Pts = [
        { x: xStart, y: a1 + b1 * xStart },
        { x: xEnd, y: a1 + b1 * xEnd }
    ];

    // Line 2 endpoints: (a2 + b2 * y, y) — parametric form handles even b2 = 0 (vertical line) cleanly
    const line2Pts = [
        { x: a2 + b2 * yStart, y: yStart },
        { x: a2 + b2 * yEnd, y: yEnd }
    ];

    // Follow the site's current theme (light/dark) for text and grid colors
    const themeColor = getComputedStyle(document.body).color || "#666";
    Chart.defaults.color = themeColor;
    Chart.defaults.borderColor = "rgba(150,150,150,0.25)";

    const ctx = document.getElementById("dualRegChart").getContext("2d");
    if (dualRegChartInstance) dualRegChartInstance.destroy();

    dualRegChartInstance = new Chart(ctx, {
        type: "scatter",
        data: {
            datasets: [
                {
                    label: "Observed Data (xᵢ, yᵢ)",
                    data: points,
                    backgroundColor: "rgba(128, 128, 128, 0.55)",
                    borderColor: "rgba(128, 128, 128, 0.85)",
                    pointRadius: 4
                },
                {
                    label: "Line 1: Y on X (ŷ = a + b·x)",
                    data: line1Pts,
                    type: "line",
                    borderColor: "#3498db",
                    borderWidth: 2.5,
                    pointRadius: 0,
                    fill: false
                },
                {
                    label: "Line 2: X on Y (x̂ = a′ + b′·y)",
                    data: line2Pts,
                    type: "line",
                    borderColor: "#9b59b6",
                    borderWidth: 2.5,
                    borderDash: [6, 4],
                    pointRadius: 0,
                    fill: false
                },
                {
                    label: `Centroid (x̄=${xBar.toFixed(2)}, ȳ=${yBar.toFixed(2)})`,
                    data: [{ x: xBar, y: yBar }],
                    backgroundColor: "#2ecc71",
                    borderColor: "#ffffff",
                    borderWidth: 1.5,
                    pointRadius: 7,
                    pointStyle: "rectRot"
                }
            ]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            scales: {
                x: {
                    type: "linear",
                    title: { display: true, text: "Variable X" },
                    min: xStart,
                    max: xEnd
                },
                y: {
                    type: "linear",
                    title: { display: true, text: "Variable Y" },
                    min: yStart,
                    max: yEnd
                }
            }
        }
    });
}

function tryInitHomework8() {
    if (typeof Chart === "undefined" || !document.getElementById("dualRegChart")) {
        setTimeout(tryInitHomework8, 50);
        return;
    }
    onRegModeChange();
}

if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", tryInitHomework8);
} else {
    tryInitHomework8();
}
</script>
{% endraw %}
