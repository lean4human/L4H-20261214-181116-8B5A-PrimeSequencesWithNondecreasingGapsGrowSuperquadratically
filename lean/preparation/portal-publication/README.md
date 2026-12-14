# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Superquadratic growth of prime sequences with nondecreasing gaps (Erdős Problem 455)

## Original statement

    Does the following limit hold for every prime sequence satisfying the assumptions?
    
    $$
    \lim_{n\to\infty}\frac{q_n}{n^2}=+\infty.
    $$
    
    Bernd Richter proved the lower bound $\liminf_{n\to\infty}\frac{q_n}{n^2}\ge 1/S$ with $S=2.84010\ldots$. The Erdős Problems index lists the infinite-limit question as open.

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and New Problems and Results in Combinatorial Number Theory, Monographies de L’Enseignement Mathématique, no. 28 (1980). Printed pp. 90–91 (PDF pp. 86–87). Erdős Problems index no. 455.

## Definitions and assumptions

    Let $q_1<q_2<\cdots$ be an infinite sequence of primes. For every integer $n\ge 2$, assume
    
    $$
    q_{n+1}-q_n\ge q_n-q_{n-1}.
    $$
