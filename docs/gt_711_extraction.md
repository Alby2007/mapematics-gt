# The exact-upper-bound paper (the `7/11` theorem) — extraction and consumption map

**gt-brief-06, 2026-12-25. The group-theory track's second living extraction
document, and the first extraction of the post-mission completeness
programme.** This document extracts, at the completeness standard of
`gt_dependencies.md`, the paper

> Marcel Herzog, Patrizia Longobardi, Mercede Maj, *An exact upper bound for
> sums of element orders in non-cyclic finite groups*, Journal of Pure and
> Applied Algebra 222 (7) (2018), 1628–1642.

**Bibliographic data block.** arXiv:1610.03669v1 (12 Oct 2016), 22 pages —
the arXiv pagination is used throughout, per the track's citation convention.
This paper is reference **[12] inside [4]** (HLM arXiv:1901.09662, the
second-maximal paper), the source of "Theorem 1 of [4]" consumed exactly
once in [4]'s Proposition 6 at the `q = 2` exclusion step. Its own internal
reference keys differ again from both [4]'s and [5]'s: its **[1]** is the AAI
paper (Amiri–Jafarian Amiri–Isaacs, *Sums of element orders in finite
groups*, Comm. Algebra 37 (2009), 2978–2980 — the same paper [4]/[5] cite,
yet a third key); its **[6]** is Gorenstein, *Finite groups* (Harper and Row,
1968); its **[7]** is I.N. Herstein, *A remark on finite groups*, Proc. Amer.
Math. Soc. 9 (1958), 255–257; its **[8]** is F. Le Lionnais, *Les nombres
remarquables* (Hermann, 1983) — the reference *through which* the Ramanujan
product is cited, not Ramanujan himself; its **[10]** is D.J.S. Robinson,
*A course in the theory of groups*, 2nd edn. (Springer, 1996); its **[11]**
is R. Shen, G. Chen, C. Wu, *On groups with the second largest value of the
sum of element orders*, Comm. Algebra 43 (6) (2015), 2618–2631 — the
Shen–Chen–Wu paper already known to the track as an orphaned input of [4].
Full reference list verbatim in §6.

**The honesty frame.** Nothing in this document is a new result, a
rediscovery, or evidence toward anything. It is a faithful extraction of a
published paper, made so the track can price what formalizing it costs.
Nothing here is proved: no Lean file is created or modified by this brief.
Every machine-checked-status claim in the reuse inventory was verified
against the codebase at the gt-brief-05 freeze before writing, not recalled
from memory — the binding precedent of the gt-brief-01 review. Page
citations are to the arXiv-v1 pagination; critical statements and proofs
were verified against the rendered pages.

**The two strata, stated up front.** The paper contains two distinct strata,
extracted differently:

1. **The upper-bound core** — Theorem 1 (the `7/11` bound, best possible),
   Proposition 2 (attainment at `C_{2k} × C₂`), Theorem 3 (the strict
   `1/(q−1)` bound), Corollary 4 (the odd-order `1/2` corollary). The paper
   proves **Theorem 3 first** and Theorem 1's proof **consumes Theorem 3**
   (p. 12, line 165: "Since we are using the result of Theorem 3 for the
   proof of Theorem 1, we shall prove Theorem 3 first") — the proof order is
   load-bearing and any future proof brief inherits it. Extracted line by
   line in §3.
2. **The solvability stratum** — Theorem 6, Corollaries 7–9, Theorem 10
   (consuming the Ramanujan infinite Euler product), Theorem 11. Extracted
   at statement-and-dependency level only in §4 and marked
   **out of formalization scope**.

**Document map.** §1 the contents inventory with page positions; §2 the
preliminaries with the consumption lens; §3 the upper-bound core line by
line, with the strictness accounting and the parity audit; §4 the
solvability stratum at statement level; §5 the consumption map, reuse
inventory, costing, gap list, and scope recommendation; §6 the reference
list verbatim.

---

## 1. Contents inventory

*[extraction content to be added in workstream passes]*
