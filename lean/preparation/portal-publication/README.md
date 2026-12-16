# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Eventual dominance over the total count of finite groups of smaller orders

## Original statement

    Is there a nonnegative integer $M$ such that for every nonnegative integer $m$ with $m\geq M$,
    $$\sum_{1\leq n<2^m}g(n)\leq g(2^m)?$$
    The sum includes every strictly smaller positive order. The Erdős Problems note also floats the explicit cutoff $M=7$, which asks for the same weak inequality at every $m\geq 7$. The count table gives $\sum_{1\leq n<128}g(n)=1268$ and $g(128)=2328$, confirming the endpoint $m=7$.

## Source or original work

    Blackburn, Neumann and Venkataraman, Enumeration of Finite Groups, Question 22.18 (2007), as transcribed in the background to Erdős Problem 1160.

## Definitions and assumptions

    For each positive integer $n$, let $g(n)$ be the number of isomorphism classes of finite groups of order $n$. Count each class once.
