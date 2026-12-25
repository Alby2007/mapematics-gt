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
were verified against the rendered pages (the `pdftotext` layer mangles
mathematical glyphs throughout; where the two disagree, the rendered page
governs).

**The two strata, stated up front.** The paper contains two distinct strata,
extracted differently:

1. **The upper-bound core** — Theorem 1 (the `7/11` bound, best possible),
   Proposition 2 (attainment at `C_{2k} × C₂`), Theorem 3 (the strict
   `1/(q−1)` bound), Corollary 4 (the odd-order `1/2` corollary). The paper
   proves **Theorem 3 first** and Theorem 1's proof **consumes Theorem 3**
   (p. 12, l. 165: "Since we are using the result of Theorem 3 for the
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

All page citations are arXiv-v1 pages; the printed line numbers in the
margin of the arXiv PDF (multiples of 5) are cited as e.g. "p. 12, l. 165".

| Item | Page | Statement |
|---|---|---|
| Theorem 1 | p. 2 | `G` non-cyclic of order `n` ⇒ `ψ(G) ≤ (7/11)ψ(C_n)` — best possible |
| Proposition 2 | p. 2 | attainment: `n = 4k`, `k` odd ⇒ `ψ(C_{2k} × C₂) = (7/11)ψ(C_n)` |
| Theorem 3 | p. 3 | `G` non-cyclic of order `n`, `q` smallest prime divisor ⇒ `ψ(G) < (1/(q−1))ψ(C_n)` — strict |
| Corollary 4 | p. 3 | odd order ⇒ `ψ(G) < (1/2)ψ(C_n)` |
| Proposition 5 | p. 3 | trivial bound `ψ(G) ≤ (n−1)n/q + 1 < n²/q` |
| Theorem 6 | p. 4 | `ψ(G) ≥ (1/(2(q−1)))ψ(C_n)` ⇒ solvable + trichotomy |
| Corollaries 7–9 | p. 4 | threshold weakenings of Theorem 6 |
| Theorem 10 | p. 5 | `ψ(G) ≥ (3/5)nφ(n)` ⇒ solvable + `G″ ≤ Z(G)` |
| Theorem 11 | p. 5 | `ψ(G) ≥ (1/q)nφ(n)` ⇒ normal cyclic Sylow-`p` or cyclic maximal |
| Lemma 2.1 | p. 6 | `φ(n) ≥ ((q−1)/p)·n` |
| Lemma 2.2 | p. 7 | the semidirect arithmetic, five parts |
| Proposition 2.3 | p. 8 | Herstein: abelian maximal subgroup ⇒ solvable — **external** |
| Proposition 2.4 | p. 8 | cyclic maximal subgroup ⇒ solvable + `G″ ≤ Z(G)` |
| Proposition 2.5 | p. 8 | the small-index dichotomy |
| Proposition 2.6 | p. 9 | the 2-group arithmetic, citing Theorem 5.3.4 of [10] — **external** |
| Proposition 2.7 | p. 9 | the Ramanujan product — **external, analytic** |
| Lemma 2.8 | p. 10 | the `5/6` tail consequence of Proposition 2.7 |
| Lemma 2.9 | p. 11 | the prime-power `ψ` formula and `ψ(C_n) ≥ (2/(p+1))n²` |
| Proposition 2.10 | p. 12 | AAI Corollary B with equality-iff-central |

Proof locations: Theorem 3 at pp. 12–13; Theorem 1 at pp. 13–16; Proposition
2 at p. 16 (two lines); Theorem 6 at pp. 16–18; Theorem 10 at pp. 18–20;
Theorem 11 at p. 20 (five lines).

## 2. The preliminaries, with the consumption lens

The extraction determines for each preliminary exactly which upper-bound-core
proof consumes it — that decides what gets line-by-line treatment. **The
consumption findings, stated up front and verified line by line against the
core proofs in §3:**

* Theorem 3 consumes: Lemma 2.1, Lemma 2.2(5), Lemma 2.9, Proposition 2.10 —
  nothing else.
* Theorem 1 consumes: Lemma 2.9, Proposition 2.10, Lemma 2.2(5), Theorem 3 —
  nothing else.
* Proposition 2 consumes: Lemma 2.9(1) only (two lines).
* **Propositions 2.3, 2.4, 2.5, 2.6, 2.7 and Lemma 2.8 are consumed only by
  the solvability stratum** (Theorems 6, 10, 11) — verified: these names
  appear nowhere in the proofs of Theorems 3, 1 or Proposition 2. Both
  external inputs of the preliminary section (Herstein's theorem, the
  2-group classification of Robinson's Theorem 5.3.4) are thereby
  **out of the upper-bound core entirely** — the external-input question
  the reviewer's inventory could not decide in advance is settled: the
  core is externality-free except for what the project already machine-checks.

### 2.1. Lemma 2.1 — the Euler-totient bound (p. 6) — CORE, new to the project

> **Lemma 2.1.** Let `n` be a positive integer larger than 1, with the
> largest prime divisor `p` and the smallest prime divisor `q`. Then
> `φ(n) ≥ ((q−1)/p)·n`.

Proof structure verbatim: write `n = p₁^{r₁}⋯p_k^{r_k}` with
`p = p₁ > p₂ > ⋯ > p_k = q`, induction on `k`. Base `k = 1`:
`φ(p^r) = ((p−1)/p)·p^r`. Step: with `m = p₂^{r₂}⋯p_k^{r_k}`, the chain

```
φ(n) = φ(p₁^{r₁})·φ(m) ≥ ((p₁−1)/p₁)·p₁^{r₁} · ((p_k−1)/p₂)·m
     ≥ ((p₁−1)/p₁)·((p_k−1)/(p₁−1))·n = ((p_k−1)/p₁)·n = ((q−1)/p)·n
```

*Extraction-integrity note*: the printed chain compresses two moves. The
first inequality is the induction hypothesis on `m` plus the exact prime-power
totient value. The second uses `p₂ ≤ p₁ − 1` (distinct primes with
`p₂ < p₁`, integrality) in the form `(p_k−1)/p₂ ≥ (p_k−1)/(p₁−1)`, after
substituting `p₁^{r₁}·m·(p₁−1)/p₁ = n·(p₁−1)/p₁` and cancelling `p₁−1`.
Elementary; certificate-grade. A proof brief should expect a guided
monotonicity chain of a few lines, nothing more.

Consumption: Theorem 3 (the opening averaging), Theorem 6, Theorem 10,
Theorem 11. **Not** Theorem 1 — whose averaging runs off Lemma 2.9(2)
directly. New to the project: no totient lower bound of this shape exists
in the codebase — verified by inspection of `General/CyclicArithmetic.lean`,
whose `Nat.totient` uses are the exact prime-power values
(`Nat.totient_prime_pow_succ`), never a lower-bound comparison of this form.

### 2.2. Lemma 2.2 — the semidirect arithmetic (p. 7) — CORE, already machine-checked

> **Lemma 2.2.** Let `G = P ⋊ F`, where `P` is a cyclic `p`-group, `F` acts
> on `P` (i.e. `F` is a complement), `|F| > 1`, `(p, |F|) = 1`. Then:
> (1) each element of `F` acts on `P` either trivially or
> fixed-point-freely; (2) for `x ∈ F` of order `m` and `u ∈ P`, the integer
> `m` is the least positive integer with `(ux)^m ∈ P`; (3) if `u ∈ P` and
> `x ∈ C_F(P)`, then `o(ux) = o(u)o(x)`; (4) if `u ∈ P` and
> `x ∈ F ∖ C_F(P)`, then `o(ux) = o(x)`; (5) writing `Z = C_F(P)`:
>
> ```
> ψ(G) = ψ(P)ψ(Z) + |P|ψ(F ∖ Z) < ψ(P)ψ(Z) + |P|ψ(F).
> ```

Part (1) cites **[6], Theorem 5.4.2** (Gorenstein) — the coprime-action fact
that an element acting trivially on `Ω₁(P)` acts trivially on `P`. Part (2):
`(ux)^n = v_n·x^n` for some `v_n ∈ P` (induction in `P` normal), and
`P ∩ F = 1` forces `(ux)^n ∈ P ⟺ m | n`. Part (3): trivial. Part (4): the
commutator squeeze — `(ux)^m ∈ P` by (2), and
`1 = [(ux)^m, ux] = [(ux)^m, x]`; since `x` acts fixed-point-freely by (1),
`(ux)^m = 1`, whence `o(ux) = m = o(x)`. Part (5): by (3) the centralizing
cosets sum as `ψ(PZ) = ψ(P)ψ(Z)` and by (4) the rest sum as
`ψ(G ∖ (PZ)) = |P|ψ(F ∖ Z)` — each non-centralizing complement element `x`
carries exactly `|P|` elements `ux`, all of order `o(x)`. The strictness:
`ψ(F ∖ Z) < ψ(F)` always holds because `1 ∈ Z` contributes a positive term
to the right side — the strict inequality is unconditional; what makes it
*informative* in the core is the non-central case, where `Z` is proper and
the ratio `ψ(Z)/ψ(F)` is bounded away from 1 (§3.3).

**Machine-checked status, verified against the codebase**: the entire
content of Lemma 2.2 is already in the project, machine-checked, in sharper
form:

* `psi_eq_of_prime_power_complement` (`General/CoprimeActions.lean`, l. 680)
  is exactly part (5)'s identity in complement form:
  `psi G = psi P * psi (centralizerIn P F) + card P * Σ_{f ∉ Z} orderOf f`
  — the sum over non-centralizing complement elements *is* the paper's
  `|P|ψ(F ∖ Z)` once the per-element order collapse of (4) is folded in.
* The trivial-or-fixed-point-free dichotomy of (1) is machine-checked as
  `conj_action_fixedPointFree_of_not_mem_centralizerIn` in the same module —
  **the Gorenstein citation never materializes as an external input**: its
  content was discharged inside the project's coprime-actions development in
  the gt-brief-02/03 chain.
* The strict inequality of (5) is *not* a separately packaged
  machine-checked lemma — it is a short consequence of the identity plus
  positivity (the sum over a proper difference omits positive terms);
  priced as a small packaging item in §5, not as mathematics.
* The equality-iff-central refinement is machine-checked separately as
  `psi_le_mul_complement_and_eq_iff_centralizer`
  (`General/CyclicMaximality.lean`, l. 105) — exactly Proposition 2.10's
  content; see §2.10.

No parity hypothesis anywhere in any of these — verified: the statements
quantify over all finite groups with the coprime-complement structure; the
prime `p` may be 2.

### 2.3–2.6. The structural spine (pp. 8–9) — SOLVABILITY-STRATUM EXCLUSIVES

> **Proposition 2.3 (Herstein).** If `G` is a finite group with an abelian
> maximal subgroup, then `G` is solvable.

External literature input: [7], a 1958 three-page paper. Almost certainly
not in mathlib — no maximal-subgroup solvability criteria of this shape
exist there as of the pinned revision.

> **Proposition 2.4.** Let `G` be a finite group with a cyclic maximal
> subgroup `C`. Then `G` is solvable and `G″ ≤ Z(G)`.

Proof: commutator calculus on top of Proposition 2.3 — `G` solvable by 2.3;
if `G′ ≤ C` then `G″ = 1`; otherwise `G = G′C` and `G″ ≤ C` (else
`G = G″C` and `G′ ≤ G″`, contradicting solvability with `G′ ≠ 1`); hence
`G″` cyclic, `G/C_G(G″)` abelian, both `G′` and `C` inside `C_G(G″)`,
yielding `G″ ≤ Z(G)`. Elementary modulo 2.3. **The derived-subgroup index
is two — `G″`, the second derived subgroup** — verified against the rendered
page; `pdftotext` flattens the primes.

> **Proposition 2.5.** If `x ∈ G` has `[G : ⟨x⟩] < 2p` with `p` the largest
> prime divisor of `|G|`, then either (i) `G` has a normal cyclic Sylow
> `p`-subgroup, or (ii) `G` is solvable and `⟨x⟩` is a maximal subgroup of
> index either `p` or `p + 1`.

Proof structure: if `p` divides `[G : ⟨x⟩]`, the bound forces the index to
be exactly `p` and 2.4 closes case (ii); otherwise `⟨x⟩` contains a cyclic
Sylow `p`-subgroup `P`; if `P` non-normal, `⟨x⟩ ≤ N_G(P)` and the count
`[G : N_G(P)] ≡ 1 (mod p)`, `[G : N_G(P)] ≤ [G : ⟨x⟩] < 2p` forces
`[G : N_G(P)] = p + 1`; then `[N_G(P) : ⟨x⟩] < 2p/(p+1) < 2`, hence `= 1`,
so `⟨x⟩ = N_G(P)` is maximal of index `p + 1` and 2.4 closes case (ii) again.
Consumed by Theorems 6, 10, 11 only — **never by the core** (verified line
by line in §3: the core's normality arguments run at the tighter index
bound `< p`, not `< 2p`, and use no maximality conclusion).

> **Proposition 2.6.** (1) A 2-group `G` with a cyclic subgroup of index 4
> satisfies `G″ ≤ Z(G)`. (2) A group `G` of order `2^α·3^β` with a cyclic
> subgroup of index less than 6 satisfies `G″ ≤ Z(G)`.

The proof cites **Theorem 5.3.4 of [10]** (Robinson) — the classification of
finite 2-groups with a cyclic maximal subgroup (abelian, or `|M′| = 2`, or
dihedral/semidihedral/generalized quaternion) — a second external input,
then a commutator computation in the matrix-shaped cases. Consumed by
Theorem 10 only, at the terminal `K` of its prime tower.

**Verdict: Propositions 2.3–2.6 are solvability-stratum exclusives — the
upper-bound core never touches them** (verified against every line of the
§3 core proofs). They are extracted here at statement-plus-sketch level
only; the external-input verdicts are in §5.5.

### 2.7–2.8. The Ramanujan material (pp. 9–10) — THEOREM-10-ONLY, out of scope

> **Proposition 2.7 (Ramanujan).** `∏_{i=1}^∞ (qᵢ²+1)/(qᵢ²−1) = 5/2`, the
> product over all primes `q₁ = 2 < q₂ < ⋯` in increasing order — cited
> through [8], p. 46.

> **Lemma 2.8.** For primes `3 < p₂ < ⋯ < p_s`:
> `∏_{i=2}^s (pᵢ²−1)/(pᵢ²+1) > 5/6`.

Lemma 2.8 is a finite-tail rearrangement of Proposition 2.7. Verified
against the core proofs: neither appears anywhere outside Theorem 10's
proof. Analytic number theory — an infinite Euler product — machine-checked
nowhere in the project and almost certainly nowhere in mathlib in this
exact form. **Out of formalization scope**, confirmed — this is the
paper's analytic stratum, and the consumption analysis of §5.3 shows the
core never comes near it.

### 2.9. Lemma 2.9 — the cyclic arithmetic (p. 11) — CORE, already machine-checked, parity-free

> **Lemma 2.9.** (1) If `P` is cyclic of order `p^r`, then
> `ψ(P) = (p^{2r+1}+1)/(p+1) = (p|P|²+1)/(p+1)`.
> (2) Let `p₁ < ⋯ < p_t = p` be the prime divisors of `n` and `Pᵢ` the
> Sylow `pᵢ`-subgroup of `C_n`. Then
> `ψ(C_n) = ∏ᵢ ψ(Pᵢ) ≥ (2/(p+1))·n²`.

The proof of (2): multiplicativity over the Sylow direct product (the paper
cites Lemma 2.2(3) for it); then per-factor, writing `P = Pᵢ`:
`(pᵢ|P|²+1)/(pᵢ+1) > (pᵢ/(pᵢ+1))·|P|²`; then the telescoping product
`∏ᵢ pᵢ/(pᵢ+1) ≥ p₁/(p+1)` — by induction on `t` using `p_{i+1} ≥ p_i + 1`
in the multiplicative form `p₁·∏ᵢ(pᵢ/(pᵢ+1)) ≥ p₁·p₂/(p+1) ≥ 2/(p+1)⋯`
(the paper prints only the hint "Since `p_{i+1} ≥ p_i + 1` for all `i` and
`p₁ ≥ 2`" and the final line) — closing at
`p₁/(p+1) ≥ 2/(p+1)`. Verified against the rendered page: the final
inequality is exactly `ψ(C_n) ≥ (2/(p+1))n²`.

**Machine-checked status, verified — and the answer to the spec's critical
question**: the project's T1 machinery **covers the `q = 2` case already**,
in sharper form, and is entirely parity-free:

* `psiC_lower` (`General/CyclicArithmetic.lean`, l. 392):
  `(minFac)·n²/(maxPrimeFac+1) ≤ psiC n` for `1 < n` — **no parity
  hypothesis anywhere in the statement or proof** (verified line by line:
  the proof is `psiC_eq_prod_primeFactors`, the per-prime
  `psiC_prime_pow_lower_ratio` at l. 136, the product form of `n²`, and the
  telescoping `minFac_div_maxPrimeFac_succ_le_prod_prime_ratio` at l. 105 —
  the exact telescope the paper compresses, machine-checked in the sharper
  minFac form). At `minFac = 2` this is precisely the paper's
  `(2/(p+1))n²`; the project's form is strictly stronger whenever
  `minFac > 2`.
* `psiC_prime_pow` (l. 19): `(p+1)·psiC(p^a) = p^(2a+1) + 1` — exactly
  part (1), machine-checked for **all** primes including `p = 2` — the
  induction is parity-free.
* ψ-multiplicativity over coprime direct products is machine-checked as
  `psi_prod_of_coprime` (`General/EqualityTools.lean`, l. 82) —
  parity-free.

The gt-brief-01-review lesson applies here in the positive direction: this
is checked against the sources, not memory — parity-freeness is in the
cited lines, not an inference.

### 2.10. Proposition 2.10 — AAI Corollary B (p. 12) — CORE, already machine-checked

> **Proposition 2.10.** If `P` is a cyclic normal Sylow `p`-subgroup of a
> finite group `G`, then `ψ(G) ≤ ψ(P)ψ(G/P)`, with equality if and only if
> `P` is central in `G`.

Machine-checked as `psi_le_mul_complement_and_eq_iff_centralizer`
(`General/CyclicMaximality.lean`, l. 105):
`psi G ≤ psi P * psi F ∧ (psi G = psi P * psi F ↔ centralizerIn P F = ⊤)` —
the complement form; `centralizerIn P F = ⊤` is exactly "`P` central" in the
project's encoding (every complement element centralizes `P`, and `P` is
abelian). No parity hypothesis — verified: the statement quantifies over all
finite groups with the cyclic normal prime-power factor. The
quotient-vs-complement conversion is the project's standard Schur–Zassenhaus
machinery (`Subgroup.exists_right_complement'_of_coprime`), machine-checked
in the gt-brief-03/05 chain, parity-free.

**End of the preliminary extraction.** The core consumables are exactly:
Lemma 2.1 (new, elementary), Lemma 2.2(5) + strictness packaging
(machine-checked in identity form), Lemma 2.9 (machine-checked sharper,
parity-free), Proposition 2.10 (machine-checked, parity-free). Nothing
external touches the core.

---

## 3. The upper-bound core, line by line

*[to be added in the WS3 pass]*
