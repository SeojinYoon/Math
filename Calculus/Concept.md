
# Terms

- integral: 적분
- integrand: 피적분함수
- derivative: 도함수
- antiderivative: 역도함수

# L'Hôpital's rule

L'Hôpital's rule is a method in calculus used to evaluate limits of indeterminate forms (specifically $\frac{0}{0}$ or $\frac{\pm\infty}{\pm\infty}$) by differentiating the numerator and the denominator separately.

## Mathematical Definition

Suppose $f(x)$ and $g(x)$ are differentiable near a point $c$ (or as $x \to \pm\infty$), with $g'(x) \ne 0$ near $c$.

- Indeterminate Form Condition:$$\lim_{x \to c} f(x) = 0 \quad \text{and} \quad \lim_{x \to c} g(x) = 0$$or$$\lim_{x \to c} f(x) = \pm\infty \quad \text{and} \quad \lim_{x \to c} g(x) = \pm\infty$$

- Existence of Derivative Limit:$$\lim_{x \to c} \frac{f'(x)}{g'(x)} = L \quad (\text{where } L \text{ is finite or } \pm\infty)$$

If these conditions hold, then:$$\lim_{x \to c} \frac{f(x)}{g(x)} = \lim_{x \to c} \frac{f'(x)}{g'(x)}$$

Key Point: Do not use the Quotient Rule on $\frac{f(x)}{g(x)}$; instead, take the derivative of the numerator $f'(x)$ and the derivative of the denominator $g'(x)$ independently.

## Why Is It Called a "Rule" Instead of a "Theorem"?

In calculus, procedural techniques and computation recipes that simplify algebraic manipulation are traditionally called "rules" (e.g., the Chain Rule, Product Rule, Quotient Rule, and Cramer's Rule), even though they are all mathematically proven theorems.

## When Not to Use L'Hôpital's Rule

If the functions are continuous at $x = c$ and their direct substitution values are easily determined without yielding indeterminate forms, L'Hôpital's rule is completely unnecessary.

### 1. Determinate Forms (Direct Substitution)
When direct evaluation yields a clear, well-defined finite value:
$$\lim_{x \to 2} \frac{x^2 + 1}{x + 3} = \frac{2^2 + 1}{2 + 3} = \frac{5}{5} = 1$$
Here, both $f(c)$ and $g(c)$ are known and the denominator is non-zero ($g(c) \ne 0$). Applying L'Hôpital's rule here would lead to an incorrect result:
$$\frac{(x^2+1)'}{(x+3)'} = \frac{2x}{1} \xrightarrow{x=2} 4 \quad (\text{Incorrect})$$

### 2. Simple Non-Zero over Zero ($\frac{k}{0}$ where $k \ne 0$)
When the numerator approaches a non-zero number while the denominator approaches zero:
$$\lim_{x \to 0} \frac{\cos x}{x} = \frac{1}{0} \implies \text{Diverges to } \pm\infty$$
This is an asymptotic vertical behavior, not an indeterminate form. L'Hôpital's rule must not be applied.

---

### Key Takeaway
> **L'Hôpital's rule is specifically a tool for uncertainty.**  
> When the destination values ($f(c)$ and $g(c)$) are obvious and determinate, simply evaluate them directly. L'Hôpital's rule becomes indispensable only when direct evaluation collapses into the indeterminate forms $\frac{0}{0}$ or $\frac{\pm\infty}{\pm\infty}$, leaving the relative scale of the two functions hidden.

### Why Does It Work Only for Indeterminate Forms?

1. **When Values Are Well-Defined (Non-Zero):**
   If two runners are at the 100m and 20m marks respectively, their relative position is simply $\frac{100}{20} = 5$. Their instantaneous running speeds (derivatives) do not determine their current ratio because their absolute positions dominate.

2. **When Indeterminate Forms Appear ($0/0$):**
   If both runners start simultaneously from the origin ($0$m), their positions give no meaningful proportion ($\frac{0}{0}$). As time progresses infinitesimally ($t > 0$), their relative distance is determined entirely by how fast each runner accelerates away from zero. 
   
> **Key Intuition:** 
> When absolute positions vanish ($0/0$), the ratio of their values is entirely governed by the ratio of their rates of change (velocities, $f'(x)/g'(x)$).

## Their Relative Relationship

**A Ratio of Two Functions**

Consider two functions expressed as a ratio:

$$\frac{f(x)}{g(x)}$$

Rather than thinking of the two functions as directly influencing each other, we can interpret this ratio as describing how one function changes relative to the other.

An interesting problem arises when both functions approach zero or both approach infinity.

$$0/0$$
Both functions are pushed toward zero.

However, simply knowing that both disappear does not tell us which one disappears faster, or whether they disappear at approximately the same rate.

$$\infty/\infty$$
Both functions expand without bound.

But simply knowing that both become infinitely large does not tell us which one grows faster, or whether they grow while maintaining some stable relative proportion.

Therefore, the important question is no longer simply:

“Where are the two functions going?”

Instead, it becomes:

“As they approach that state, how are they growing or diminishing relative to each other?”

**L’Hôpital’s Rule — Looking at Relative Change**

In the indeterminate forms $0/0$ and $\infty/\infty$, the values of the functions alone are not sufficient to determine their relationship.

L’Hôpital’s rule therefore shifts our attention from where the functions are to how the functions are changing.

We differentiate the two functions,

$f'(x), g'(x) $

and examine

$$ \frac{f'(x)}{g'(x)} $$

This allows us to compare their relative rates of change.

In other words, as we approach a particular point, we examine how rapidly one function grows or diminishes relative to the other, and use this relationship to determine what their ratio ultimately approaches.

The central intuition behind L’Hôpital’s rule can therefore be expressed as:

    When the absolute states of two functions are insufficient to reveal their relationship, we compare how they change in order to understand their relative relationship in the limit.

- Both functions may disappear toward zero.
- Both may expand toward infinity.

But the important question is not only where they are going. It is how they are changing relative to each other as they approach that state.

If this relative relationship approaches some value L,

$$\lim_{x\to a}\frac{f(x)}{g(x)} = L$$

then near the point a

$$f(x) \approx L\,g(x)$$

So L does not mean that a function “increases by L.” Rather, it tells us the relative scale of one function compared with the other near the limit.

- If $L=2$, then $f(x)$ is approximately twice the size of $g(x)$ near the limit.
- If $L=0$, then $f(x)$ becomes negligible compared with $g(x)$.
- If $L=\infty$, then $f(x)$ grows or dominates much more strongly than $g(x)$.

**Summary**

L’Hôpital’s rule is not about determining the state of a function at a particular point from its slope. Rather, when two functions approach a limiting state, it examines the relationship between their rates of change to reveal the relative relationship that remains between them in the limit.

**Engineering view point**

The result obtained through L’Hôpital’s rule can be interpreted as representing the relative magnitude or dominance between two components of a system as the system approaches a particular limiting condition.

**Philosophical view point - relative order**

Philosophically, L’Hôpital’s rule can be viewed as revealing the relative relationship between two competing wills within a person as that person approaches an extreme or limiting state. At the limit, what remains is not the absolute state of each will, but the relationship between them.

# Differentiable

## Trackable

A function being differentiable can be understood as its change being trackable.

Instead of merely observing the current state of a function, differentiation allows us to track in which direction and how rapidly the function is changing at a particular point.

# Limit

## Phylosophical interpretation: Pushing the Will to Its End

A limit describes the process of continuously approaching a particular point.

From the perspective of “will,” we can think of it as asking:

If we keep pushing something toward a particular direction or state, where does it ultimately tend to go?

**The left-hand and right-hand limits are equal**
Even when approaching from two different directions or states, if both processes are pushed toward the same point, they eventually converge to the same state.

**The limit approaches infinity**
As the process is pushed further and further, the value does not settle at any finite state but continues to expand without bound.

**The limit approaches zero**
As the process is pushed further and further, the magnitude of the function becomes smaller and smaller, eventually approaching a state of nothingness.

# Improper Integral

Improper integral은 일반적인 Riemann integral의 정의를 직접 적용할 수 없는 구간이나 함수에 대해 극한(Limit)을 이용하여 정의한 적분이다.

일반적인 정적분 $\int_{a}^{b} f(x)\,dx$은은 다음 두가지 조건이 필요하다.
1. 적분 구간 $[a, b]$가 유한한 닫힌 구간이어야 함
2. 피적분함수 $f(x)$가 해당 구간에서 유계(bounded, 무한대로 발산하지 않음)이어야 함.

이 둘 중 하나라도 만족하지 못할 때 이상적분을 사용한다.

## 이상적분의 두 가지 유형

1. Infinite Intervals

   적분 구간의 한쪽 또는 양쪽 끝이 무한대인 경우이다.

   정의 방식: $$\int_{a}^{\infty} f(x)\,dx = \lim_{t \to \infty} \int_{a}^{t} f(x)\,dx$$

   예시: $$\int_{1}^{\infty} \frac{1}{x^2}\,dx = \lim_{t \to \infty} \left[ -\frac{1}{x} \right]_{1}^{t} = \lim_{t \to \infty} \left( 1 - \frac{1}{t} \right) = 1$$

2. Unbounded / Discontinuous Integrands

   적분 구간은 유한하지만, 구간의 끝점이나 내부에서 함수가 $\pm\infty$로 발산하는 경우이다.

   - 정의 방식 (극한 사용, $x=a$에서 발산할 때):$$\int_{a}^{b} f(x)\,dx = \lim_{t \to a^+} \int_{t}^{b} f(x)\,dx$$
   - 예시 ($x=0$에서 $1/\sqrt{x} \to \infty$):$$\int_{0}^{1} \frac{1}{\sqrt{x}}\,dx = \lim_{t \to 0^+} \left[ 2\sqrt{x} \right]_{t}^{1} = \lim_{t \to 0^+} (2 - 2\sqrt{t}) = 2$$

# The Distinction Between Differential and Derivative

In calculus, decomposing a quantity $y$ into an infinitesimal change element $dy$ is the operation called taking the differential, whereas dividing this element by $dx$ gives the derivative.
- Extracting the Infinitesimal Element (Differential):$$y \;\longrightarrow\; dy$$  
   This isolates the pure infinitesimal increment $dy$ generated when the overall state $y$ undergoes a slight variation.
- Computing the Rate of Change (Derivative):$$y \;\longrightarrow\; \frac{dy}{dx}$$  
   This scales the decomposed change $dy$ relative to the driving increment $dx$. It normalizes the variation into a ratio (velocity, slope, or sensitivity), describing how many units the output changes per unit change in input.

# The Fundamental Duality: Differentiation and Integration

Placing these operations in direct correspondence reveals their core structural symmetry:

- Differentiation ($y \rightarrow dy$): 

   Peels back the accumulated whole y, disassembling it into momentary increments of change (dy).

- Integration ($dy \rightarrow y$):

   Accumulates every single infinitesimal slice ($dy$) from beginning to end using the integral operator $\int$ (derived from summa). By stitching these infinitely many tiny pieces back together, it restores the complete cumulative whole $y$:$$\int dy = y$$

Taking the differential deconstructs a whole into infinitesimal pieces; integration collects every piece from start to finish to restore the whole.

# Why Do We Break Things Down?

Because our perception is far narrower than the world itself, we inevitably break things down and piece them back together—much like differentiation and integration—to expand the boundaries of our understanding. Likewise, we dissect the brain down to single neurons, hoping that by aggregating this knowledge, we might ultimately reconstruct intelligence in artificial form.

# Differentiation

Differentiation is the act of zooming in on the change in one quantity relative to the change in another.

In this sense, differentiating $e^x$ is the act of observing how $e^x$ changes relative to $x$ at a local scale. Remarkably, the derivative of $e^x$ is simply $e^x$ itself, which means its instantaneous rate of change is directly determined by its current value.

## Definition of differentiation

Differentiation can be formalized through several distinct mathematical perspectives, ranging from classical difference quotients to modern linear approximation and rigorous analytical limits.

### Difference Quotient

The classical formulation defines the derivative as the limit of the average rate of change (the difference quotient) as the interval approaches zero. Geometrically, this represents the slope of the secant line converging to the slope of the tangent line.
- Increment Form ($h \to 0$ or $\Delta x \to 0$):

   For an open interval containing $x$, the derivative $f'(x)$ is defined as:$$f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h} = \lim_{\Delta x \to 0} \frac{f(x + \Delta x) - f(x)}{\Delta x}$$

   While mathematically identical, the two notations emphasize different mathematical nuances:
   - $\Delta x$ (Geometric & Differential Focus): Explicitly denotes the actual macroscopic displacement $\Delta x$, expressing the quotient as $\frac{\Delta y}{\Delta x}$. This highlights the geometric ratio of coordinate increments and provides a seamless conceptual bridge to Leibniz's differential notation:$$\lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \frac{dy}{dx}$$
   - $h$ (Algebraic & Perturbation Focus): Replaces the compound symbol $\Delta x$ with a single scalar parameter representing a small offset or perturbation. This simplifies complex algebraic manipulation (e.g., binomial expansions, Taylor series, and finite difference schemes) by keeping algebraic derivations free of repetitive parentheses and compound symbols.

- Fixed-Point Form ($x \to a$):
   
   At a specific evaluation point $a$:$$f'(a) = \lim_{x \to a} \frac{f(x) - f(a)}{x - a}$$

   This representation is especially useful for verifying one-sided derivatives (left- and right-hand limits) to establish differentiability at boundaries or piecewise transitions.

### Carathéodory / Landau

Rather than relying purely on quotient limits, modern analysis often frames differentiation as optimal local linear approximation. This perspective generalizes cleanly to multivariable calculus, Banach spaces, and manifold theory.

- Landau Notation ($o(h)$ Formulation):

   A function $f$ is differentiable at $x$ if there exists a constant $A \in \mathbb{R}$ such that:$$f(x + h) = f(x) + A \cdot h + o(h) \quad \text{as } h \to 0$$

   where $o(h)$ denotes Little-$o$ asymptotic notation satisfying $\lim_{h \to 0} \frac{o(h)}{h} = 0$.The unique constant $A$ is the derivative $f'(x)$. Here, differentiation directly extracts the best linear map approximating the local displacement $\Delta f$.

- Carathéodory's Formulation:

   A function $f$ is differentiable at $a$ if and only if there exists a function $\phi(x)$ that is continuous at $a$ such that:$$f(x) - f(a) = \phi(x)(x - a)$$

   If this holds, the derivative value is given by:$$f'(a) = \phi(a)$$

   Because this formulation eliminates division by zero ($x - a$), it provides an exceptionally elegant proof of the Chain Rule without needing piecewise cases for when the intermediate displacement vanishes.

### $\epsilon$-$\delta$

   The rigorous analytical formulation replaces the informal notion of "approaching zero" with quantified topological neighborhoods via Cauchy and Weierstrass's $\epsilon$-$\delta$ criteria.

   A function $f$ is differentiable at a point $a$ with derivative $L = f'(a)$ if and only if for every $\epsilon > 0$, there exists a $\delta > 0$ such that:$$0 < \vert{}x - a\vert{} < \delta \implies \left\vert{} \frac{f(x) - f(a)}{x - a} - L \right\vert{} < \epsilon$$

   Equivalently, expressed in terms of the increment $h = x - a$:$$\forall \epsilon > 0, \; \exists \delta > 0 \quad \text{such that} \quad 0 < \vert{}h\vert{} < \delta \implies \left\vert{} \frac{f(a + h) - f(a)}{h} - L \right\vert{} < \epsilon$$

   This guarantees that the error between the secant slope and the tangent slope L can be bounded arbitrarily tightly within a sufficiently small punctured symmetric neighborhood around a.

# Definite integral

## Dummy variable

A dummy variable is an auxiliary variable used temporarily during the calculation or expansion of a definite integral; it has no effect on the final value of the integral. In logic and mathematics, it is also referred to as a **bound variable**.

### Bound variable

A **bound variable** (or **dummy variable**) is a variable that is bound within the scope of a mathematical operator known as a **binder**. It acts as a temporary placeholder used to iterate through elements, specify integration paths, or formulate logical conditions, and it completely **vanishes** once the operation is evaluated. In other words, a bound variable is a variable that is brought to life only within the scope of a specific operator (binder), remaining completely governed by that operator's rules.

#### Examples

- **Integral operator ($\int$):** In $\int_0^1 x^2 \, dx$, $x$ is bound by the binder $\int$; it evaluates away to yield the scalar constant $\frac{1}{3}$.
- **Summation/Product operators ($\sum, \prod$):** In $\sum_{i=1}^n i$, the index $i$ is bound by $\sum$. The resulting expression $\frac{n(n+1)}{2}$ depends solely on the free variable $n$.
- **Logical quantifiers ($\forall, \exists$):** In $\forall x \, (x^2 \ge 0)$, $x$ is a bound variable used to evaluate the truth value of the proposition across the domain.
- **Function abstraction ($\lambda$-calculus):** In $\lambda x. (x + 1)$, $x$ is bound to mark the input slot for argument substitution.

#### Index perspective

An intuitive and structural way to view a bound variable is as an **index** (or pointer).

A bound variable serves a mathematically identical role in both discrete and continuous spaces:
- In discrete settings, an integer index $i$ points to elements in a sequence or vector to compute sums ($\sum_i a_i$).
- In continuous settings, a real-valued variable $x$ acts as a continuous index pointing to values on a function curve to evaluate integrals ($\int f(x) \, dx$).

### Core Property: Invariance Under Variable Renaming

The value of a definite integral depends only on the integrand and the limits of integration. Therefore, replacing the dummy variable with any other symbol does not alter the result: $$\int_{a}^{b} f(x) \, dx = \int_{a}^{b} f(t) \, dt = \int_{a}^{b} f(u) \, du$$

**Example:**

   $$\int_{0}^{2} x^2 \, dx = \left[ \frac{1}{3}x^3 \right]_{0}^{2} = \frac{8}{3}$$

   $$\int_{0}^{2} t^2 \, dt = \left[ \frac{1}{3}t^3 \right]_{0}^{2} = \frac{8}{3}$$

Since $x$ and $t$ disappear once evaluated, they are dummy variables.

### Functions Defined by Integrals (Avoiding Variable Collision)

The concept of a dummy variable becomes essential when a variable appears in the limits of integration.

In the Fundamental Theorem of Calculus (FTC), consider a function $F(x)$ defined as: $$F(x) = \int_{a}^{x} f(t) \, dt$$
* **Free Variable ($x$):** Acts as the independent input to the function $F$, determining the upper limit of integration.
* **Dummy Variable ($t$):** A temporary variable sweeping through the integration interval from $a$ to $x$ to accumulate the area.

> **Variable Shadowing (Collision):**  
> Writing $\int_{a}^{x} f(x) \, dx$ creates a notation collision: $x$ simultaneously represents a fixed boundary and a variable of integration. To avoid ambiguity and mathematical errors, the internal integration variable must be separated using a different symbol such as $t$, $u$, or $\tau$.

## Average

The value of a definite integral represents the total area under a function from the lower bound to the upper bound. On top of that, if we divide this integral value by the distance between the lower and upper bounds, we get the average value of the function across that interval—in other words, its average height. Therefore, taking a definite integral over a unit interval directly finds the function's average height across that range.

# Integral

The word **integral** originates from the Latin *integer*, meaning "whole" or "undiminished"—capturing the idea of assembling finely sliced pieces into a complete whole.

Mathematically, what an integral accumulates is the product of an instantaneous rate ($f'(x)$) and an infinitesimal change ($dx$). This product represents a micro-slice: visually, the area of an infinitesimal rectangle ($f'(x) \cdot dx$); physically, an infinitesimal increment of actual change ($dy$).

If tiling rectangles serves as the geometric vehicle, integration is formally the continuous accumulation of infinitesimal rectangles and fundamentally the calculation of a system's net physical change

In kinematics, this duality maps directly to velocity, time, and distance: on a velocity-time plot, the infinitesimal rectangle has height $v(t)$ (rate) and width $dt$ (time), whose product—the micro-area—is arithmetically the slice of distance covered:$$\int_{t_1}^{t_2} \underbrace{v(t)}_{\text{Height}} \cdot \underbrace{dt}_{\text{Base}} = \int_{s_1}^{s_2} \underbrace{ds}_{\text{Slice}} = \underbrace{s(t_2) - s(t_1)}_{\text{Total Change}}$$

Accumulating these rectangles across time simply integrates every momentary displacement to recover the net distance traveled.

## Two Perspectives: Method (Exhaustion) vs. Reality (Change)

To understand integration without confusion, we must distinguish between **the calculation tool we use (The Method of Exhaustion / Riemann Sum)** and **the physical reality it recovers (Accumulated Change)**:

$$\int_{a}^{b} f'(x) \, dx = \lim_{n \to \infty} \sum_{i=1}^{n} \underbrace{f'(x_i)}_{\text{Height}} \cdot \underbrace{\Delta x}_{\text{Base}} = \sum dy = f(b) - f(a)$$

---

### 1. The Method: Method of Exhaustion
The **Method of Exhaustion** (formalized by Riemann sums) is the mathematical *engine* of definite integration:

1. **Slice the Domain:** Subdivide the interval $[a, b]$ into $n$ ultra-narrow slices of width $\Delta x$.
2. **Flatten the Curve:** Over an infinitesimal step, the slope variation vanishes, allowing us to approximate each slice as an upright rectangle with height equal to the local rate $f'(x_i)$.
3. **Tile and Sum:** Sum the areas of all vertical rectangles:
   $$\text{Area}_n = \sum_{i=1}^{n} f'(x_i) \cdot \Delta x$$
4. **Take the Limit ($n \to \infty$):** As $\Delta x \to 0$ ($dx$), all approximation gaps disappear, converging rigorously to the definite integral $\int_{a}^{b} f'(x)\,dx$.

The Method of Exhaustion is not wrong; it is the **formal foundation** that proves and computes the value of an integral.

---

### 2. The Physical Reality: What is the Area Actually Doing?
While the *canvas* displays rectangles being tiled horizontally, look at what the algebra of a single rectangle actually computes:

$$\text{Rectangle Area} = \underbrace{f'(x)}_{\text{Rate } \left(\frac{dy}{dx}\right)} \times \underbrace{dx}_{\text{Step width}} = dy \quad (\text{Actual vertical displacement})$$

* **In Rate Space ($x \text{ vs. } f'(x)$):** The product $f'(x) \cdot dx$ represents a **2D rectangular surface area**.
* **In State Space ($x \text{ vs. } y$):** That exact same product represents a **1D vertical increment ($dy$)**—how much the cumulative quantity $y$ actually grew during that instant.

---

### 3. Summary of Roles

* **The Method (Method of Exhaustion):** Slices the rate curve into rectangles to make an otherwise curved, changing quantity numerically computable.
* **The Visual Proxy:** The total 2D area under the $f'(x)$ curve.
* **The Underlying Truth:** Stacking those rectangular areas is algebraically identical to stringing together infinitesimal changes of state ($dy$), reconstructing the total net change:
  $$\int_{a}^{b} f'(x) \, dx = \int_{y(a)}^{y(b)} dy = f(b) - f(a)$$

# Substitution, Change of Variables

The goal of substitution is to easily find an antiderivative by replacing a complex composite function with a simple variable, transforming the integral into a form to which basic integration formulas apply.

# Background

Substitution is a simplification methodology consisting of Direct Substitution and Inverse Substitution. The fundamental difference between the two lies in whether we leverage an already existing composite structure or forcefully inject a new composite relationship to break down the rigid shell of the original expression. In other words, Direct Substitution compresses a complex chunk into a simpler new variable, while Inverse Substitution reshapes the problem into an alternative form that fits a solvable format.

## Direction of substitution

By convention, we place an expression of the input variable on the right-hand side (RHS) and the output variable on the left-hand side (LHS). We refer to $u = x^2$ as **direct substitution** because we obtain the value of the new variable $u$ directly by plugging the original variable $x$ into the right-hand side. In contrast, in **inverse substitution** ($x = \sin u$), the direction is reversed: we obtain the original variable $x$ as the output when we set the new variable $u$ as the input (requiring the inverse function $u = g^{-1}(x)$ to update the limits of integration).

The core difference lies in whether we define a new character ($u$) in terms of the existing character ($x$), or define the existing character ($x$) in terms of a newly introduced one ($u$).

## Direct Substitution / u-Substitution

This method leverages the structure of the **Chain Rule in reverse** to unwrap and simplify a complex integrand using a new variable $u$. It applies when the integrand already contains a composite function paired with the derivative of its inner function, allowing us to compress the expression by stripping away the existing composite layer.

- **Defining equation:** $u = g(x)$
- **Integral formula:**
  $$\int_{a}^{b} f(g(x)) g'(x) \, dx = \int_{g(a)}^{g(b)} f(u) \, du$$
- **Mechanism:**
  - Set the inner function $g(x)$ as $u$: $u = g(x)$.
  - Differentiate both sides with respect to $x$ to obtain $du = g'(x) \, dx$.
  - Replace the $g'(x) \, dx$ term with $du$, absorbing the existing derivative factor.
  - Update the limits of integration using $u = g(x)$, changing the interval from $[a, b]$ to $[g(a), g(b)]$.
- **Example:**
  $$\int_{0}^{1} 2x e^{x^2} \, dx$$
  - **Substitution setup:** Set $u = x^2$ since the exponent $x^2$ is complex.
  - **Differential conversion:** Differentiating gives $du = 2x \, dx$, so the $2x$ factor in front and $dx$ are absorbed together into $du$.
  - **Updating limits of integration:** $x = 0 \Rightarrow u = 0^2 = 0$, $x = 1 \Rightarrow u = 1^2 = 1$.
  - **Evaluation:** $\int_{0}^{1} e^u \, du = [e^u]_{0}^{1} = e - 1$.

---

## Inverse Substitution

Unlike direct substitution, this method intentionally **introduces a new composite relationship** ($x = g(u)$) to break down a difficult algebraic structure (such as radicals or irreducible fractions) that cannot be integrated directly. By re-parametrizing the original variable $x$ in terms of $u$, we transform the integrand into an algebraically tractable form, at the cost of introducing the scaling factor $g'(u)$.

- **Defining equation:** $x = g(u)$
- **Integral formula:**
  $$\int_{a}^{b} f(x) \, dx = \int_{c}^{d} f(g(u)) g'(u) \, du \quad (\text{where } g(c)=a \text{ and } g(d)=b)$$
- **Mechanism:**
  - Introduce a new function $g(u)$ to break down the difficult algebraic structure of the expression.
  - Differentiate both sides with respect to $u$ to obtain $dx = g'(u) \, du$.
  - Replace every $x$ in the integral with $g(u)$ and $dx$ with $g'(u) \, du$.
  - Find the new limits of integration, $c$ and $d$, satisfying $g(c) = a$ and $g(d) = b$ (i.e., $c = g^{-1}(a)$ and $d = g^{-1}(b)$).
- **Example (Trigonometric Substitution):**
  $$\int_{0}^{1} \sqrt{1 - x^2} \, dx$$
  - **Limitation of direct substitution:** Attempting direct substitution with $u = 1 - x^2$ requires $du = -2x \, dx$, which is not feasible since there is no factor of $x$ in the original integrand.
  - **Substitution setup:** Set $x = \sin u$ to eliminate the radical using the trigonometric identity $1 - \sin^2 u = \cos^2 u$ (restricting $u \in [-\frac{\pi}{2}, \frac{\pi}{2}]$ so that the inverse function exists).
  - **Differential conversion**: Differentiating $x = \sin u$ gives $dx = \cos u \, du$, introducing the new scaling factor $\cos u$ into the integrand when replacing $dx$
  - **Updating limits of integration:** $\sin c = 0 \Rightarrow c = 0$, $\sin d = 1 \Rightarrow d = \frac{\pi}{2}$.
  - **Evaluation:**
    $$\int_{0}^{\pi/2} \sqrt{1 - \sin^2 u} \cdot \cos u \, du = \int_{0}^{\pi/2} \cos^2 u \, du = \frac{\pi}{4}$$

---

## Key Conceptual Takeaway

| Feature | Direct Substitution ($u = g(x)$) | Inverse Substitution ($x = g(u)$) |
| :--- | :--- | :--- |
| **Core Intuition** | **Unwrapping** an existing composite structure via the reverse Chain Rule | **Injecting** a new composite structure to break down a rigid algebraic form |
| **Role of Derivative** | Absorbs $g'(x)\,dx$ already present in the integrand into $du$ | Introduces a new scaling factor $g'(u)\,du$ into the integrand |
| **Extension to $\mathbb{R}^n$** | Limited to 1D algebraic compression | Direct foundation for **coordinate transformations** (e.g., Polar, Jacobian) |
   
## Substitution with Indefinite Integrals

**Theorem**

Let $u = g(x)$, where $g'(x)$ is continuous over an interval, let $f(x)$ be continuous over the corresponding range of $g$, and let $F(x)$ be an antiderivative of $f(x)$. Then, 

$$\begin{aligned}
\int f[g(x)]g'(x)\,dx &= \int f(u)\,du \\
   &= F(u) + C \\ 
   &= F(g(x)) + C
\end{aligned}$$

Ultimately, such a substitution holds only when there exists a valid bridging rule that connects the new element smoothly to the outer context.

**Proof**

Let $f, g, u,$ and $F$ be as specified in the theorem. Then

$$\begin{aligned}
\frac{d}{dx}F(g(x)) &= F'(g(x))g'(x) \\
&= f[g(x)]g'(x)
\end{aligned}$$

Integrating both sides with respect to $x$, we see that

$$\int f[g(x)]g'(x)dx = F(g(x)) + C$$

If we now substitute $u = g(x)$, and $du = g'(x)dx$, we get

$$\begin{aligned}
\int f[g(x)]g'(x)dx &= \int f(u)du \\ &= F(u) + C \\ &= F(g(x)) + C
\end{aligned}$$

**Example**

Returning to the problem we looked at originally, we let $u=x^2 - 3$ and then $du = 2xdx$. Rewrite the integral in terms of $u$:

$$\int \underbrace{(x^2 - 3)^3}_{u} \underbrace{(2x\,dx)}_{du} = \int u^3\,du.$$

Using the power rule for integrals, we have

$$\int u^3du = \frac{u^4}{4} + C$$

Substitute the original expression for $x$ back into the solution:

$$\frac{u^4}{4} + C = \frac{(x^2 - 3)^4}{4} + C$$

**Problem-Solving Strategy**

1. Look carefully at the integrand and select an expression $g(x)$ within the integrand to set equal to $u$. Let's select $g(x)$ such that $g'(x)$ is also part of the integrand.
2. Substitue $u = g(x)$ and $du = g'(x)dx$ into the integral
3. We should now be able to evaluate the integral with respect to $u$. If the integral can't be evaluated we need to go back and select a different expression to use as $u$.
4. Evaluate the integral in terms of $u$
5. Write the result in terms of $x$ and the expression $g(x)$

## Substitution for Definite Integrals

If we change variables in the integrand, the limits of integration change as well.

**Theorem**

Let $u = g(x)$ and $g'$ be continuous over an interval $[a, b]$, and let $f$ be continuous over the range of $u = g(x)$. Then, $$\int_{a}^{b} f(g(x)) g'(x)\,dx = \int_{g(a)}^{g(b)} f(u)\,du.$$

**Proof**

$$
\begin{aligned}
\int_{a}^{b} f[g(x)]g'(x)\,dx &= F(g(x))\big|_{x=a}^{x=b} \\
&= F(g(b)) - F(g(a)) \\
&= F(u)\big|_{u=g(a)}^{u=g(b)} \\
&= \int_{g(a)}^{g(b)} f(u)\,du,
\end{aligned}
$$

**An Intuitive Analogy**

Consider the following sentence:

"I went to Everland many times."

We can decompose this sentence into three nested layers:

- Outer frame ($F$): I went to [ ? ]
- Intermediate layer ($f$): [ ? ] many times
- Inner variable ($x$): Everland

Now, suppose we specify Everland ($x$) into a more specific object, the wooden coaster, by defining a substitution $x = g(u)$:
- New variable ($u$): roller coaster
- Transformed variable ($g(u)$): the wooden coaster

If we perform a naive, direct substitution of $x = g(u)$ into the original sentence, we get:

"I went to the wooden coaster many times."

While technically understandable, saying "go to the wooden coaster" sounds unnatural; "go to ride the wooden coaster" is far more appropriate.

The fact that modifying an inner element makes the entire sentence awkward reveals a key structural principle: the inner variable and the outer frame are not independent—they are interdependent. Because the wooden coaster does not naturally fit the destination frame I went to [ ? ] in the same way Everland does, changing the inner element requires a compensatory adjustment in the intermediate layer to restore structural coherence.

By adjusting the intermediate layer from [ ? ] many times to ride [ ? ] many times, the sentence aligns smoothly with the outer frame:

"I went to ride the wooden coaster many times."

In integration by substitution, this mirrors why replacing $x$ with $g(u)$ is not enough on its own: to keep the integral compatible with the outer operator ($\int \cdots du$), the intermediate differential must also be adjusted ($dx \rightarrow g'(u)\,du$).

## Change of Variables in Multiple Integrals

**Core concept: redefining the protagonists**

Performing **inverse substitution** in a double integral means redefining our original protagonists $(x, y)$ in terms of newly introduced variables $(u, v)$: $$x = g(u, v), \quad y = h(u, v)$$

Unlike a single integral where we track the change in a 1D interval ($dx$), a double integral requires tracking how a **2D differential area** ($dA = dx\,dy$) transforms between the two coordinate systems.

**Why we need the Jacobian (Area scaling factor)**

When the new variables $(u, v)$ take small steps ($\Delta u, \Delta v$), the original variables $(x, y)$ are pulled along curved paths. Locally around a point $(u_0, v_0)$, this deformed patch is approximated by a parallelogram spanned by two tangent vectors: $$\Delta u\,\mathbf{r}_u = \Delta u \left\langle \frac{\partial x}{\partial u}, \frac{\partial y}{\partial u} \right\rangle, \quad \Delta v\,\mathbf{r}_v = \Delta v \left\langle \frac{\partial x}{\partial v}, \frac{\partial y}{\partial v} \right\rangle$$

To match the area format properly, we compute the **absolute value of the Jacobian determinant**, which acts as the local **area scaling factor**:
$$\left| \det(J) \right| = \left| \frac{\partial(x, y)}{\partial(u, v)} \right| = \left| \frac{\partial x}{\partial u}\frac{\partial y}{\partial v} - \frac{\partial x}{\partial v}\frac{\partial y}{\partial u} \right|$$

**Putting It All Together**

Multiplying this scaling factor by the differential area in the $uv$-plane ($du\,dv$) gives the exact differential area in the $xy$-plane:
$$dA = dx\,dy = \left| \frac{\partial(x, y)}{\partial(u, v)} \right| du\,dv$$

Finally, we substitute $x = g(u, v)$ and $y = h(u, v)$ into the integrand and transform the domain $R$ into $G$:
$$\iint_R f(x, y)\,dx\,dy = \iint_G f\big(g(u, v), h(u, v)\big) \left| \frac{\partial(x, y)}{\partial(u, v)} \right| du\,dv$$

**Example**

Evaluate the iterated integral by changing variables to polar coordinates ($x = r\cos\theta$, $y = r\sin\theta$):
$$\int_{0}^{2} \int_{0}^{\sqrt{2x - x^2}} \sqrt{x^2 + y^2}\,dy\,dx$$

1. Extract & Transform the Region Boundaries

   From the original integration limits, the region $R$ is defined by two inequalities:
   $$0 \le x \le 2, \qquad 0 \le y \le \sqrt{2x - x^2}$$

2. Pure Algebraic Substitution (Inequality System)

   Substitute $x = r\cos\theta$ and $y = r\sin\theta$ (with $r \ge 0$) directly into the inequalities:
   - $0 \le r\cos\theta \le 2$
   - $0 \le r\sin\theta \le \sqrt{2r\cos\theta - r^2\cos^2\theta}$

   Determine $\theta$ limits (from non-negativity conditions): For $r > 0$, the lower bounds require $\cos\theta \ge 0$ and $\sin\theta \ge 0$ simultaneously, restricting $\theta$ to the first quadrant: $$0 \le \theta \le \frac{\pi}{2}$$

   Determine $r$ limits (from the upper curve): Since both sides of $r\sin\theta \le \sqrt{2r\cos\theta - r^2\cos^2\theta}$ are non-negative, square both sides:

   $$\begin{aligned}
   r^2\sin^2\theta &\le 2r\cos\theta - r^2\cos^2\theta \\
   r^2(\sin^2\theta + \cos^2\theta) &\le 2r\cos\theta \\
   r^2 &\le 2r\cos\theta \implies 0 \le r \le 2\cos\theta
   \end{aligned}$$

3. Transform the Integrand & Differential Area (Jacobian)

   Integrand:
   $$\sqrt{x^2 + y^2} = \sqrt{r^2(\cos^2\theta + \sin^2\theta)} = r \quad (r \ge 0)$$

   Jacobian Scaling Factor:
   $$|J(r, \theta)| = \left| \det \begin{pmatrix} \frac{\partial x}{\partial r} & \frac{\partial x}{\partial \theta} \\ \frac{\partial y}{\partial r} & \frac{\partial y}{\partial \theta} \end{pmatrix} \right| = \left| \det \begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix} \right| = |r(\cos^2\theta + \sin^2\theta)| = r$$

   Differential Area:
   $$dy\,dx = |J(r, \theta)|\,dr\,d\theta = r\,dr\,d\theta$$

4. Set Up and Evaluate the Iterated Integral

   Substitute the transformed limits, integrand, and area element into the double integral:
   $$\begin{aligned}
   \int_{0}^{2} \int_{0}^{\sqrt{2x - x^2}} \sqrt{x^2 + y^2}\,dy\,dx &= \int_{0}^{\pi/2} \int_{0}^{2\cos\theta} r \cdot (r\,dr\,d\theta) \\
   &= \int_{0}^{\pi/2} \int_{0}^{2\cos\theta} r^2\,dr\,d\theta
   \end{aligned}$$

5. Inner Integral (with respect to $r$, holding $\theta$ constant)
   $$\int_{0}^{2\cos\theta} r^2\,dr = \left[ \frac{1}{3}r^3 \right]_{0}^{2\cos\theta} = \frac{8}{3}\cos^3\theta$$

6. Outer Integral (with respect to $\theta$)
   $$\frac{8}{3} \int_{0}^{\pi/2} \cos^3\theta\,d\theta = \frac{8}{3} \int_{0}^{\pi/2} (1 - \sin^2\theta)\cos\theta\,d\theta$$
   Using direct 1D substitution $u = \sin\theta$, $du = \cos\theta\,d\theta$ (limits $0 \to 1$):
   $$= \frac{8}{3} \int_{0}^{1} (1 - u^2)\,du = \frac{8}{3} \left[ u - \frac{1}{3}u^3 \right]_{0}^{1} = \frac{8}{3}\left(\frac{2}{3}\right) = \mathbf{\frac{16}{9}}$$
   
# Iterated Integrals

A double integral $\iint_R f(x, y)\,dA$ represents the total accumulation of a two-variable function (such as volume under a surface $z = f(x, y)$) over a 2D region $R$. Because we cannot integrate with respect to two variables simultaneously, we convert the double integral into an **iterated integral**—a nested sequence of two single-variable integrals evaluated from the inside out:

$$\iint_R f(x, y)\,dA = \int_{a}^{b} \left( \int_{g_1(x)}^{g_2(x)} f(x, y)\,dy \right) dx$$

* **Inside-Out Evaluation:** First, we integrate the inner integral with respect to one variable while treating the other as a constant. Then, we integrate the resulting expression with respect to the remaining outer variable.
* **Computational Bridge:** Iterated integrals turn an abstract 2D area/volume problem into familiar 1D Fundamental Theorem of Calculus steps.

---

## Inner vs. Outer Variable Dependency (The Slicing Model)

Because of this inside-out structure, an iterated integral relies on an asymmetric relationship between the two variables. Here, $y = g_1(x)$ and $y = g_2(x)$ represent the bottom and top boundary curves of the region at a fixed $x$:

| Dimension | Outer Variable ($x$) | Inner Variable ($y$) |
| :--- | :--- | :--- |
| **Role** | **Controller / Slicer** (held constant during inner integration) | **Follower** (varies vertically along the slice at a fixed $x$) |
| **Integration Limits** | Must be **pure constants** ($a, b$) to yield a final scalar value | Can be **functions of the outer variable** ($g_1(x), g_2(x)$) |
| **Geometric Meaning** | Accumulates all slices from $a$ to $b$ to form the total volume | Computes the area of a single cross-sectional slice $A(x)$ |

* **Strict Dependency Rule:** Inner limits may depend *only* on the outer variable(s), never vice versa. Once the inner integral is evaluated, its variable is integrated out completely, leaving a single-variable function of the outer variable.

---

## Reversing the Order of Integration (Fubini’s Theorem)

If $f(x, y)$ is continuous over a bounded region $R$, the order of integration ($dy\,dx$ vs. $dx\,dy$) can be reversed without changing the final value:

$$\iint_R f(x, y)\,dA = \int_{a}^{b} \int_{g_1(x)}^{g_2(x)} f(x, y)\,dy\,dx = \int_{c}^{d} \int_{h_1(y)}^{h_2(y)} f(x, y)\,dx\,dy$$

Because of the **Dependency Rule**, how you swap the order depends on the geometry of the domain:

* **Rectangular Domains:** Since all limits are constants ($a \le x \le b$, $c \le y \le d$), the variables are independent—simply swap the integral signs and their limits.
* **General (Curved) Domains:** Do **not** blindly swap the inner and outer limits. Reversing the order means switching which variable acts as the **Controller** and which acts as the **Follower**, requiring you to re-describe the same region $R$ along the new slicing direction (vertical $\leftrightarrow$ horizontal).
