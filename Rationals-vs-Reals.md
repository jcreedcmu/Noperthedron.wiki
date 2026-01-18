Here is my current thinking about ℝ vs. ℚ in `RationalApprox.lean`.

- [SY25] Corollary 41 absolutely does care about taking the operator norm of the difference between real rotations and rational approximations thereof.

- Therefore we need continuous linear maps (my mathematical understanding of why mathlib depends on CLMs for operator norm is that in infinite dimensional spaces, continuity is the same thing as having a bounded norm)

- ...therefore, at least in the mathlib of today, we need to work in cauchy complete spaces.

- So perhaps we do really want to refer to functions ℝ → ℝ and ℝ³ → ℝ² and so on about which we *can prove* after the fact that if you restrict them to rational inputs, they have rational outputs. e.g., the finite truncation of the trigonometic taylor series, considered as a function ℝ → ℝ.

- I'm comfortable seeing this move as the analog of treating x / y as a total function even for y = 0, which has much more pleasant and sensible properties *if* you can show y ≠ 0 after the fact.

- We do still need to be able to name some functions ℚ → ℚ for the sake of the algorithm invoking them, but this can be decoupled from the bulk of the nonalgorithmic reasoning.