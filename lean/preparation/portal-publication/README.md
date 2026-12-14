# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s conjecture that the prime-value densities of the collective coprimality threshold sum to one

## Original statement

    Suppose the natural density $\delta_p$ exists for every prime $p$. Is $\sum_{p\,\mathrm{prime}}\delta_p=1$?

## Source or original work

    Paul Erdős, Remarks on some problems in number theory, Mathematica Balkanica 4 (1974), 197–202. Section II, printed page 200, final assertion of the paragraph beginning “I proved (unpublished)”.

## Definitions and assumptions

    For every positive integer $n$, let $h(n)$ be the least integer $m\ge 2$ such that $\gcd(2^n-1,3^n-1,\ldots,m^n-1)=1$. The greatest common divisor is taken over the whole list. For a prime $p$, a natural density $\delta_p$ of the exponents with threshold $p$ means that $\#\{1\le n\le X:h(n)=p\}/X\to\delta_p$ as the positive integer $X$ tends to infinity.

## Source attribution

Authors: Paul Erdős

Location: Section II, printed page 200, final assertion of the paragraph beginning “I proved (unpublished)”.

Paul Erdős stated both the individual density conjecture and this normalization for the collective coprimality threshold.
埃尔德什同时提出了整体互素阈值在各素数处的密度猜想及其总和等于一的猜想。

Previous manuscript commit: `ce565f2e4510f6a0924ba52b1d49543de9c41fdf`

## 中文题名

埃尔德什关于整体互素阈值的素数值密度之和为一的猜想

## 中文题面

假定每个素数 $p$ 所对应的自然密度 $\delta_p$ 都存在。是否有 $\sum_{p\,\mathrm{prime}}\delta_p=1$？

## 中文假设

对每个正整数 $n$，令 $h(n)$ 为满足 $\gcd(2^n-1,3^n-1,\ldots,m^n-1)=1$ 的最小整数 $m\ge 2$。这里取整个数列的最大公约数。对素数 $p$，阈值等于 $p$ 的指数具有自然密度 $\delta_p$，是指当正整数 $X$ 趋于无穷时，$\#\{1\le n\le X:h(n)=p\}/X\to\delta_p$。

## 中文来源说明

保罗·埃尔德什（Paul Erdős），《关于数论中若干问题的讨论》，Mathematica Balkanica 第 4 卷（1974），第 197–202 页。第二节，印刷页第 200 页，以“I proved (unpublished)”开头一段的末句。
