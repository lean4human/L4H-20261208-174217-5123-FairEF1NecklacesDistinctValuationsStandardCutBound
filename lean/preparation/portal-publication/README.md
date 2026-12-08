# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Fair EF1 necklace splitting with distinct valuations and the (t−1)(k+t) cut bound (Alon–Grabarz–Grytczuk–Więcławska Question 6.2)

## Original statement

    Let $t\geq 3$ and $k\geq 1$ be integers. Consider a finite open necklace $x_1,\ldots,x_n$ using exactly $k$ colours, where the number of beads of each colour is divisible by $t$. Recipient $i$ has a nonnegative additive valuation given by the bead values $v_i(x)\geq 0$. The $t$ valuations are pairwise distinct as functions on the bead positions.
    
    Is there always an allocation of all the beads to the $t$ recipients, with bundle $B_i$ assigned to recipient $i$, satisfying the following conditions?
    
    - Every recipient gets the same number of beads of each colour.
    - The allocation uses at most $(t-1)(k+t)$ cuts. Each consecutive pair $x_r,x_{r+1}$ with different recipients counts as one cut, for $1\leq r<n$.
    - The allocation is envy-free up to one bead (EF1). For every ordered pair $i,j$,
      $$v_i(B_i)\geq v_i(B_j)-M_i(B_j),$$
      where $v_i(B)=\sum_{x\in B}v_i(x)$ and $M_i(B)=\max_{x\in B}v_i(x)$, with $M_i(\varnothing)=0$. Recipient $i$ uses their own valuation on both bundles and on the bead removed from $B_j$.

## Source or original work

    Noga Alon, Zuzanna Grabarz, Jarosław Grytczuk, and Marta Więcławska, Fair splitting of necklaces with valued beads, arXiv:2612.09956v1, 6 December 2026. arXiv:2612.09956v1, §6.3, Question 6.2, p. 24, first cut allowance (t − 1)(k + t). Definition 1.1 on p. 2 specifies colour fairness and cut counting.

## Definitions and assumptions

    The necklace is finite and linearly ordered. The integers satisfy $k\geq 1$ and $t\geq 3$. Exactly $k$ colours occur. Each colour multiplicity is divisible by $t$. The recipients have pairwise distinct additive valuations with $v_i(x)\geq 0$ for every recipient $i$ and bead $x$.
