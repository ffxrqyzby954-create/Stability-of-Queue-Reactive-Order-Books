# Stability of Queue-Reactive Order Books at Critical Order Flow

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](Stability_of_Queue_Reactive_Order_Books.pdf) · [LaTeX source](Stability_of_Queue_Reactive_Order_Books.tex)

Even at a single price level, having a fast and exact formula for order arrivals at each queue depth need not make long-run stability decidable. The construction also gives a lower bound on the error of estimating book liquidity from finite observations.

The question comes from [D20 in the earlier MathFinLib survey](https://github.com/formal-applied-math/mathfinlib/blob/main/docs/open-problems.md). This paper studies the decision problem for programmable arrival rates at a fixed price, with proportional cancellations or unit aggregate service.

- **Theorem 1.1** gives a family of recurrent queues with polynomial-time rational rates for which positive recurrence is Σ⁰₂-complete.
- **Theorem 1.2** shows that even two stable queues with identical rates through any prescribed finite depth may have stationary empty probabilities at least 1/18 apart. No algorithm uniformly approximates that probability to within 1/1000 from the rate description.
- **Corollary 4.1** bounds worst-case error for continuous observation over a finite horizon starting with an empty book.

The model permits general programs for state-dependent arrivals near critical flow. The results do not assert undecidability for a specific parametric model or address endogenous repricing.

## Build

Run `latexmk -pdf Stability_of_Queue_Reactive_Order_Books.tex` with a standard LaTeX distribution. The bibliography is embedded.
