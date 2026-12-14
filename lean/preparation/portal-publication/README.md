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

## Source attribution

Authors: Paul Erdős, Ronald L. Graham

Location: Printed pp. 90–91 (PDF pp. 86–87). The prime sequence and gap inequality appear at the foot of p. 90. The question at the top of p. 91 reads “Is it true that the limit is actually infinite?”

Bernd Richter established the positive lower bound in 1976. Paul Erdős and Ronald L. Graham recorded the infinite-limit question in their 1980 monograph. The Formal Conjectures Authors supplied the upstream Lean statement.

Previous manuscript commit: `a55158fa732f4ba3085fe03f7f3330f8fe6b7c35`

## 中文题名

间距不减的素数序列是否必然超二次增长（埃尔德什第 455 题）

## 中文题面

满足下列假设的每个素数序列是否都满足以下极限？

$$
\lim_{n\to\infty}\frac{q_n}{n^2}=+\infty.
$$

Bernd Richter 已证明下界 $\liminf_{n\to\infty}\frac{q_n}{n^2}\ge 1/S$，其中 $S=2.84010\ldots$。Erdős 问题索引将极限是否为无穷大的问题列为开放。

## 中文假设

设 $q_1<q_2<\cdots$ 为无穷素数序列。假设对每个整数 $n\ge 2$ 都有

$$
q_{n+1}-q_n\ge q_n-q_{n-1}.
$$

## 中文来源说明

Paul Erdős、Ronald L. Graham，《组合数论中的新旧问题与结果》，Monographies de L’Enseignement Mathématique 第 28 卷（1980），印本第 90–91 页（PDF 第 86–87 页）。Erdős 问题索引第 455 题。

## Mathematical value

A positive answer would strengthen Richter’s bound. Every prime sequence with nondecreasing gaps would eventually exceed any prescribed positive multiple of the square of its index.

## 中文价值说明

若命题成立，每个间距不减的素数序列最终都会超过其下标平方的任意固定正倍数，从而加强 Richter 的二次下界。
