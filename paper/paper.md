# The best multipliers k for twin primes of the form kn² − 1 and kn² + 1: a ranking by twin-prime constant for k of 1 to 75 digits

**The author** · 8 December 2026

*This paper reports the first half of a project whose first-release paper (7 December 2026) covered two subjects
together. The project was split on 8 December 2026: this paper and its repository hold the research on the best
multiplier k; the software that finds and proves large twin primes, and its paper, are in the companion repository
<https://github.com/Neon-Sparks/kt-twin-prime-search>. The text below was written again from the project's records
to stand alone. No result has changed since the first release.*

---

## Abstract

For a positive integer k, the two quadratics P(n) = kn² − 1 and Q(n) = kn² + 1 differ by 2, so every n for which
both are prime gives a twin prime pair. The Bateman–Horn conjecture predicts how often this happens, and the
prediction depends on k through a constant C2(k). We ask which squarefree k of a given number of decimal digits
has the largest C2(k).

We derive the local counts and the constants C2(k), C(P) and C(Q), show why only squarefree k need be ranked, and
search every size of k from 1 to 75 digits on a graphics card. For 1 to 11 digits every squarefree k was scored;
above that we report the best k found in two minutes of search per size. The best C2 rises from 1.67462 (k = 3)
to 27.06819 at 75 digits, with the largest value, 27.07605, at 73 digits; a value of 1 means "as good as two random
odd numbers of the same size". All 75 winners are proven squarefree by full factorisation. Closed-form values of
C2, conditional on the generalised Riemann hypothesis (GRH), are given for 1 to 36 digits, and proven intervals,
conditional on the Riemann hypothesis (RH) for two Dirichlet L-functions, for all 75 sizes. Counted twin values
agree with the predictions (mean z = −0.04 over the 75 winners).

Every test was written down with its pass mark and a prediction before it ran; we report which predictions were met
and which were missed. A measurement made with the companion software shows what a high C2 buys when hunting large
twins: 4.6 to 57 times more twins in the same range of candidates, but about the same computing time per twin once
the candidates have been sieved deeply.

---

## Contents

1. [The question](#1-the-question)
2. [Mathematics](#2-mathematics)
3. [The search](#3-the-search)
4. [What a high C2 buys](#4-what-a-high-c2-buys)
5. [Limitations and open points](#5-limitations-and-open-points)
6. [Reproducibility](#6-reproducibility)
7. [References](#7-references)
- [Appendix A: the full table](#appendix-a-the-full-table)

Labels used throughout. **Proven**: a mathematical proof or a completed factorisation with every prime factor
proven prime. **Closed-form value (conditional on GRH)**: computed from a class number and a regulator, which the
program used obtains under the generalised Riemann hypothesis. **Interval (conditional on RH)**: a proven range
that assumes the Riemann hypothesis for the two L-functions involved. **Measured**: a count or a timing from a
recorded run. **Predicted / estimate**: the output of a model, never presented as a measurement.

---

## 1. The question

A pair of primes that differ by 2 is a *twin prime pair*. For a positive integer k, the two quadratics

```math
P(n) = kn^2 - 1, \qquad Q(n) = kn^2 + 1
```

differ by 2 for every n, so each n for which both are prime gives a twin pair. Whether infinitely many such n exist
is open for every k: it is a case of the Bateman–Horn conjecture [1, 2]. The conjecture does predict how many there
should be, and the prediction depends strongly on k through a constant C2(k).

**The question of this paper.** For each number of decimal digits d of k from 1 to 75, which squarefree k has the
largest twin constant C2(k)?

For context: the twin prime conjecture itself (infinitely many primes p with p + 2 prime) is unproven. The best
result known to us is that infinitely many pairs of primes lie at most 246 apart (the Polymath8b project, as
recorded in its retrospective [9]). This paper is computational and assumes nothing about either statement; the
places where it relies on a conjecture or a hypothesis are labelled.

A search of prior work (`research/prior_work.md`) found the general Bateman–Horn framework, work on single
polynomials such as n² + 1 [3, 4], one paper on the pair n² + 1, n² + 3 [5], and the twin-prime records [6, 7], which
come from searches organised around other forms (such as K·2^n ± 1). It found no ranking of multipliers k for the pair kn² − 1, kn² + 1 and no table by digits of
k. That is the result of a limited web search, in which most sources were seen only as titles and summaries; it is
not proof that no such work exists.

Hardware: one desktop PC with an Intel i5-11400F processor (6 cores, 12 threads) and an NVIDIA RTX 4070 graphics
card, which did the search.

---

## 2. Mathematics

The derivations here are also in the opening comments of `software/kt_math.py`, `software/certify.py` and
`software/kt_verify.py`. They are our own application of the general theory; no source for the constants of this
pair was found.

### 2.1 Local counts

Fix k ≥ 2 squarefree. For a prime p, let w(p) be the number of residues n mod p for which p divides P(n)·Q(n), and
ρ_P(p), ρ_Q(p) the numbers of roots of P and Q mod p. For an odd prime p write (a/p) for the Legendre symbol
(0 when p | a).

- **p odd, p ∤ k.** kn² ≡ 1 has 1 + (k/p) solutions and kn² ≡ −1 has 1 + (−k/p). The two sets never meet, so
  ```math
  w(p) = 2 + \left(\tfrac{k}{p}\right) + \left(\tfrac{-k}{p}\right).
  ```
  If p ≡ 3 (mod 4), then (−1/p) = −1, so (k/p) and (−k/p) have opposite signs and **w(p) = 2 for every k**. If
  p ≡ 1 (mod 4), the two symbols agree, so w(p) = 0 when k is a non-residue mod p and w(p) = 4 when it is a residue.
- **p odd, p | k.** Then P ≡ −1 and Q ≡ +1 (mod p), so w(p) = ρ_P = ρ_Q = 0. (Not 1 + (k/p) = 1: the symbol is 0 but
  there is no root.)
- **p = 2.** For even k both values are odd, w(2) = 0; for odd k both are even when n is odd, w(2) = 1.

No k has w(p) = p, so no fixed prime divides every pair, and for squarefree k ≥ 2 the polynomial kn² − 1 is
irreducible. Test T1 checks the closed form for w(p) against a direct count for every k mod p and every prime
p < 200.

### 2.2 The constants C2, C(P) and C(Q)

The Bateman–Horn constants, normalised so that two random odd numbers of the same size score 1:

```math
C_2(k) = \frac14 \prod_{p} \frac{1 - w(p)/p}{(1 - 1/p)^2}, \qquad
C(P) = \frac12 \prod_{p} \frac{1 - \rho_P(p)/p}{1 - 1/p}, \quad C(Q)\ \text{likewise},
```

with the products over all primes p in increasing order (p = 2 included; the 1/4 and 1/2 undo the factor at 2 of
two random odd numbers). They are linked by

```math
C_2 = C(P)\, C(Q)\, R, \qquad R = \prod_p \frac{1 - w(p)/p}{(1 - \rho_P(p)/p)(1 - \rho_Q(p)/p)},
```

where at p = 2 an odd k contributes 1/2 to each of C(P), C(Q) and 2 to R, and an even k 1 to each. The conjectured
count is

```math
\#\{n < N : P(n), Q(n) \text{ both prime}\} \approx 4\, C_2(k) \sum_{n < N} \frac{1}{\ln P(n)\, \ln Q(n)}
```

(the 4 undoes the 1/4). Consequences used by the search:

- every prime p ≡ 3 (mod 4) that divides k changes its factor from (1 − 2/p)/(1 − 1/p)² to 1/(1 − 1/p)², that is,
  it multiplies C2 by p/(p − 2) (×3 at p = 3, ×7/5 at 7, ×11/9 at 11, …);
- an even k doubles C2 against an odd k;
- at p ≡ 1 (mod 4) the best classes of k are 0 and the (p − 1)/2 non-residues.

So the best k have the shape 2 · (small primes ≡ 3 mod 4) · cofactor, chosen so that k is a non-residue (or 0)
modulo many primes ≡ 1 (mod 4). How many primes ≡ 3 (mod 4) to put into k (each costs digits) is the main design choice of the
search.

### 2.3 Why squarefree k only (square multipliers, T7)

If k = a²m, then kn² = m(an)²: the values of k are exactly the values of m at the n divisible by a. Counting twin
values below the same size X, k gives about C2(k)·√(X/k) and m about C2(m)·√(X/m). At each prime p | a the constant
of k gains at most a factor p/(p − w_m(p)) ≤ p, so **k never gives more twins below X than its squarefree core m**,
even though its C2 can look up to a times larger. A table ranking all k by C2 would therefore be inflated by square
factors; the search ranks squarefree k only.

Test T7 (`software/t7_square.py`, `results/t7_square.json`) counted twin values below the same X for five pairs
(m, k = a²m), with m the best k of 1 to 5 digits:

| a | m | k = a²m | count for m | count for k | count k / count m | w_m(p) at p \| a | C2(k)/C2(m) |
|---|---|---|---|---|---|---|---|
| 2 | 3 | 12 | 17,284 | 17,284 | 1.000 | w(2) = 1 = p − 1 | 2.0000 |
| 3 | 78 | 702 | 30,691 | 10,397 | 0.339 | w(3) = 0 (3 \| m) | 1.0000 |
| 5 | 462 | 11,550 | 62,486 | 12,382 | 0.198 | w(5) = 0 | 1.0000 |
| 6 | 9,030 | 325,080 | 53,701 | 9,008 | 0.168 | w(2) = w(3) = 0 | 1.0000 |
| 7 | 85,470 | 4,188,030 | 50,636 | 7,268 | 0.144 | w(7) = 0 (7 \| m) | 1.0000 |

In the one pair where every p | a already has w_m(p) = p − 1 (a = 2, m = 3 odd: twin values of m already need n
even) the counts are identical; in the others the count falls to about 1/a. The prediction (count for k at most
that for m, and C2(k)/C2(m) ≤ a) held in all five pairs.

### 2.4 Closed-form values (conditional on GRH) and proven intervals (conditional on RH)

The products in Section 2.2 converge slowly. For p ∤ 2k the factor of C(P) is (p − 1 − χ(p))/(p − 1) =
1 − χ(p)/(p − 1) with χ(p) = (k/p), so C(P) is a constant times 1/L(1, χ) for the real quadratic character of
discriminant 4k, and C(Q) likewise for −4k; R converges absolutely. This gives two ways to pin the constants down
(`software/certify.py`, `software/bach_bound.py`, `software/kt_verify.py`).

**Closed-form values, conditional on GRH.** L(1, χ) for the fundamental discriminant D0 of Q(√k) and of Q(√−k)
follows from the class number and the regulator, computed with PARI's `quadclassunit`, which assumes GRH. The Euler
factors at the primes where 4k differs from D0 are corrected and the factor p/(p − 1) is applied at each odd p | k.
Two parts of such a value are still products cut off at a limit:

- the correcting product over odd p ∤ k of (1 − χ(p)/(p − 1))/(1 − χ(p)/p), taken to 10^7; it converges like
  Σ 1/p², and the code's documentation puts the part left out below 10⁻⁸;
- R, taken to 10^8. Every factor of R at an odd prime p is at most 1 and at least 1 − 4/(p − 2)², so the true R
  lies between
  R(10^8)·exp(−4/(10^8 − 4)) and R(10^8): the cut-off costs at most 4·10⁻⁸ relative.

So these values are closed-form in their slowly converging part and correct to about seven significant digits; the
last printed digit of the values in the tables is not guaranteed. The first-release paper called them "exact
values"; "closed-form values, conditional on GRH" is the accurate name, and the result files keep the older word
`exact` as a field name. Test T5 (i) checked the formula on 50 squarefree k of 1 to 30 digits against the plain
product to 10^8: the largest relative difference was 7.75·10⁻⁵ (predicted about 10⁻⁵: the right order, a few times
larger), all below the 2·10⁻⁴ pass mark. That difference is the error of the plain product, which is why the
closed form is used. Closed-form values are reported for the best k of 1 to 36 digits.

**Proven intervals, conditional on RH.** The bound of te Riele and Williams (formula (3-2) of [8], with T = 5·10^8)
on log L(1, χ) holds for a non-principal character under RH for L(s, χ). Applied to the two primitive characters
it gives a range for C(P), for C(Q) and hence for C2. T5 (ii) checks that the code reproduces the published table
of [8] and contains known values; T5 (iii) that for 10 k the range contains the closed-form value; T5 (iv) that
every best value lies in its range. Half-widths grow from 0.0105% at one digit to 0.353% at 75 digits.

### 2.5 What is conjecture and what is not

Three things should be kept apart.

1. **C2(k) as a number.** The products of Section 2.2, taken over the primes in increasing order, converge without
   any hypothesis: they are termwise corrections of the Euler products of L(1, χ) for the two non-principal
   characters, which converge by a classical theorem, times the absolutely convergent R. So "the k with
   the largest C2" is a well-defined question. What is conditional is our *knowledge of the value*: the plain
   product to 10^8 is a numerical approximation, the closed-form value assumes GRH, the interval assumes RH.
2. **C2(k) as a predictor of twins.** That is the Bateman–Horn conjecture. It is stated for fixed polynomials and
   n → ∞. Here it is used for k of up to 75 digits and n < 10^5, where the coefficient k is as large as the 15th
   power of the range of n. The fixed-polynomial form of the conjecture says nothing about such a case. Versions
   that are uniform in the coefficients exist as hypotheses, with coefficients up to a fixed power of the range
   (the one quoted in [10]); how accurate such a version is at a power as high as 15 is not known to us, and we
   claim nothing from it. The counts of Section 3.3 are the evidence that the prediction works at these sizes;
   they are evidence, not proof.
3. **The ranking.** The table ranks k by the product to 10^8. For 1 to 36 digits the closed-form values (GRH) give
   the same winner and the same top five at every size (Section 3.3).

---

## 3. The search

### 3.1 Methods

A candidate k is scored by Σ log((1 − w(p)/p)/(1 − 1/p)²) over the primes below a first-pass limit (3,000 in run 1)
on the graphics card, and the best by that score are refined in steps: to the primes below 10^6, the best 400 of
those to 10^7, and the best 40 squarefree ones to 10^8 (`software/kt_gpu.py`, `software/kt_digits.py`). Two
kinds of search were used.

- **Every k (1 to 11 digits).** Every k of d digits is scored in the first pass, and the best 20,000 go on to the
  refinement. k with a square factor p², p ≤ 251, are skipped on the card, and the winners are checked by full
  factorisation. The measured rate of 5.1·10^8 k per second (T2) made all of 12 digits about 30 minutes, so the
  limit of this method was set to 11 digits (T3: 10 digits took 46 s, 11 digits 199 s).
- **Progressions with forced classes (12 to 75 digits).** k = k₀ + L·t, where 2 and the first j primes ≡ 3 (mod 4)
  divide k exactly once, some primes ≡ 1 (mod 4) are forced to non-residue classes, and t is found on the card by
  pairing residues with the Chinese remainder theorem and sieving over further primes ≡ 1 (mod 4), at 4.8 to
  5.4·10^11 pairings per second (T2). Each combination of forced classes is one progression. A size tries several
  *configurations*, that is, several values of j around an estimate of the best one: j from 0 to 5 at 12 digits,
  rising to 17, 18 and 19 at 75 digits (the winners have j = 1 at 12 digits and j = 19 at 75). The best 1,000 k by
  first-pass score are kept for the refinement.

A configuration is called a **sweep** when every combination of its forced classes was searched, and **forced**
when only part of the combinations fitted into the time. The method column of the tables describes the whole
size: "sweep" when every configuration of the size was a sweep (15 and 17 digits), otherwise "forced". At 12, 13,
14 and 16 digits the size is labelled "forced" although the winner came from one of its sweep configurations.
The `coverage` field of each size in `results/kt_digits.json` says in words exactly what was searched.

**How complete the "every k" sizes are.** Every squarefree k of the size is scored, but the ranking is done in
steps: the first pass uses the primes below 3,000 only, and only the best 20,000 by that score go on. A k that
ranks below 20,000 in the first pass and would have won after refinement is not excluded by a proof; the margin
between the 20,000th first-pass score and the winner was not recorded. So "every k" means a complete first-pass
scoring, not a proof that the winner has the largest C2 of its size. Two checks support the winners: a second
program with different limits and its own squarefree test finds the same winners for 1 to 7 digits (T4), and the
closed-form values keep the order of the top five at every size (Section 3.3).

Every size above 11 digits had a budget of 2 minutes, and only even k were searched from 12 digits. The work of a
size is fixed in pairings, not in wall time, so a stopped and resumed run gives the same record (T3). Run 1
(`kt_digits.py run 1 75 2 --seed 0 --tag run1`) took 3.41 hours.

### 3.2 Results

![Best C2 by size of k](../report/figures/kt_best_c2.png)

*Figure 1. The best twin constant C2 found at each number of digits of k (run 1). Filled points: every k of that
size was scored (1 to 11 digits). Open points: the best found by search in the time given (12 to 75 digits). The
true best of a size is at least the constant of the k found; that constant itself is known rigorously only as an
interval, conditional on RH (Appendix A). Dotted line: C2 = 1, two random odd numbers.*

C2 of the winner rises from 1.675 (1 digit) to 14.6 (10 digits), 20.0 (24 digits), 24.4 (50 digits) and 27.07 (75
digits); the largest value, 27.076, is at 73 digits. Every winner from 2 digits on is even and divisible by 3 (as
predicted in T6), and the winners carry most small primes ≡ 3 (mod 4): at 75 digits 3, 7, 11, 19, 23, 31, 43, 47,
59, 67, 71, 79, 83, 103, 107, 127, 131, 139, 151 and 163, plus 2, 5 and a few others.

A condensed table follows; the full 75-row table is in [Appendix A](#appendix-a-the-full-table) and in
`results/kt_record.md` (with factorisations, seconds, candidates and seed).

*Table 1. Best k at selected sizes (all 75 in Appendix A). C2 is the product to 10^8. The method column describes
the whole size (Section 3.1). In the last column "exact" is
the closed-form value of Section 2.4, conditional on GRH; the interval is conditional on RH; z compares counted
twin values with the prediction.*

| digits | best k | factorisation of k | C2 | method | verification |
|---|---|---|---|---|---|
| 1 | 3 | 3 | 1.67462 | every k | exact 1.6746423 (GRH); interval 1.67446 to 1.67481 (RH); z = +0.29 |
| 2 | 78 | 2 * 3 * 13 | 3.72465 | every k | exact 3.7246169 (GRH); interval 3.72391 to 3.72528 (RH); z = −0.66 |
| 3 | 462 | 2 * 3 * 7 * 11 | 8.44192 | every k | exact 8.4420711 (GRH); interval 8.44018 to 8.44390 (RH); z = +1.17 |
| 5 | 85470 | 2 * 3 * 5 * 7 * 11 * 37 | 9.27342 | every k | exact 9.2732061 (GRH); interval 9.27023 to 9.27626 (RH); z = +0.43 |
| 8 | 83645562 | 2 * 3 * 7 * 11 * 13 * 19 * 733 | 12.51848 | every k | exact 12.5188211 (GRH); interval 12.51305 to 12.52467 (RH); z = −0.01 |
| 10 | 2799260310 | 2 * 3 * 5 * 7 * 11 * 19 * 23 * 47 * 59 | 14.59515 | every k | exact 14.5951862 (GRH); interval 14.58752 to 14.60313 (RH); z = −0.47 |
| 11 | 81959474982 | 2 * 3 * 7 * 11 * 19 * 23 * 67 * 73 * 83 | 14.90975 | every k | exact 14.9095155 (GRH); interval 14.90075 to 14.91872 (RH); z = −0.30 |
| 12 | 881609116542 | 2 * 3 * 7 * 11 * 19 * 23 * 43 * 173 * 587 | 15.69049 | forced | exact 15.6899262 (GRH); interval 15.67990 to 15.70031 (RH); z = −0.16 |
| 15 | 993771295333278 | 2 * 3 * 7 * 11 * 19 * 23 * 31 * 47 * 67 * 50423 | 17.43587 | sweep | exact 17.4357971 (GRH); interval 17.42211 to 17.44973 (RH); z = +0.02 |
| 17 | 87159921172521582 | 2 * 3 * 7 * 11 * 19 * 23 * 31 * 37 * 43 * 71 * 113 * 1091 | 18.16301 | sweep | exact 18.1632772 (GRH); interval 18.14742 to 18.17946 (RH); z = +0.68 |
| 20 | 28223278691360029662 | 2 * 3 * 7 * 11 * 19 * 23 * 31 * 47 * 61 * 79 * 109 * 182659 | 19.58556 | forced | exact 19.5866039 (GRH); interval 19.56707 to 19.60619 (RH); z = −0.57 |
| 25 | 8476755714307942896514218 | 2 * 3 * 7 * 11 * 19 * 23 * 31 * 43 * 59 * 533855958217601 | 20.37706 | forced | exact 20.3775720 (GRH); interval 20.35209 to 20.40314 (RH); z = −0.27 |
| 30 | 218930778393415376053592820378 | 2 * 3 * 7 * 11 * 19 * 23 * 31 * 43 * 47 * 59 * 71 * … | 21.62012 | forced | exact 21.6201122 (GRH); interval 21.58837 to 21.65138 (RH); z = +0.25 |
| 36 | 600463590799453873661412017492489310 | 2 * 3 * 5 * 7 * 11 * 19 * 23 * 31 * 43 * 47 * 59 * 67 * … | 22.56180 | forced | exact 22.5622583 (GRH); interval 22.52237 to 22.60160 (RH); z = −0.79 |
| 40 | 3872152829096406982518155602843667429922 | 2 * 3 * 7 * 11 * 19 * 23 * 31 * 43 * 47 * 59 * 67 * 71 * … | 22.91473 | forced | interval 22.87101 to 22.95957 (RH); z = −1.85 |
| 50 | 87614873044177960290560041381316470690738632093138 | 2 * 3 * 7 * 11 * 19 * 23 * 31 * 37 * 43 * 47 * 59 * 67 * … | 24.43488 | forced | interval 24.37564 to 24.49353 (RH); z = +0.02 |
| 60 | 266308449021920097980437719470503234597842006018725122050510 | 2 * 3 * 5 * 7 * 11 * 19 * 23 * 29 * 31 * 43 * 47 * 59 * … | 25.69106 | forced | interval 25.61919 to 25.76575 (RH); z = −0.32 |
| 70 | 1341394253645064673826592932753831919725443063861753730838117436578798 | 2 * 3 * 7 * 11 * 19 * 23 * 31 * 43 * 47 * 59 * 67 * 71 * … | 26.64236 | forced | interval 26.55401 to 26.72996 (RH); z = +0.09 |
| 73 | 6732898220129341530526516201813907757613972583792317880675740386521713662 | 2 * 3 * 7 * 11 * 13 * 19 * 23 * 31 * 37 * 43 * 47 * 59 * … | 27.07605 | forced | interval 26.98202 to 27.17013 (RH); z = +2.28 |
| 75 | 123855671276278066554544823899057063002241892472342621829675578605252415870 | 2 * 3 * 5 * 7 * 11 * 19 * 23 * 31 * 43 * 47 * 59 * 67 * … | 27.06819 | forced | interval 26.97320 to 27.16443 (RH); z = +0.18 |

![Single constants](../report/figures/kt_singles.png)

*Figure 2. The two single constants C(P) (P = kn² − 1) and C(Q) (Q = kn² + 1) of the best k at each size, and their
geometric mean. The search maximises their product with R; individually they scatter around the mean.*

### 3.3 Checks (T1 to T7)

Each test was written into `TESTS.md` with its pass mark and a prediction before it ran.

| test | what it checks | result |
|---|---|---|
| T1 | closed form for w(p) against direct counts (all k mod p, p < 200); C2 = C(P)·C(Q)·R to 10⁻¹²; Shanks' constant for k = 1 | PASS (13 checks) |
| T2 | graphics-card engine against plain Python on four layouts, square guard counts, C2 to 6.0·10⁻¹⁵ relative | PASS |
| T3 | size driver; stop and resume give identical records; limit of "every k" set from timing | PASS, limit 11 digits |
| T4 | a second, separate search on the processor (`check_small.py`: own squarefree test and limits; it shares the local-factor tables of `kt_math.py`) of every squarefree k of 1 to 7 digits | PASS: `ALL 7 AGREE` |
| T5 | closed-form values (GRH) against the product; RH intervals contain the closed-form values and every best value | PASS (i) to (iv): 0 outside for all 75 sizes |
| T6 | run 1: every winner has exactly d digits and is squarefree; C2 to 10^6, 10^7, 10^8 agree within 0.2% | PASS: all 75 fully factored, "proven"; agreement within 0.083% |
| T7 | square multipliers never give more twins (Section 2.3) | PASS in all 5 pairs |

Further checks of run 1:

- **Squarefree proofs.** All 75 best k are fully factored with every prime factor proven (`kt_verify.py factor`:
  75 "proven", 0 "NOT squarefree").
- **Closed-form values keep the order.** For the 180 finalists of 1 to 36 digits (5 per size), the closed-form
  values keep every winner and the whole top-five order (largest difference between product and closed form
  0.0073%).
- **Direct counts.** For each winner the twin values with n < 10^5 were counted and compared with the Bateman–Horn
  prediction (Figure 3): mean z = −0.04, standard deviation 0.89, 2 of 75 beyond |z| = 2 (about 3.4 expected by
  chance).

![Counted twin values against the prediction](../report/figures/kt_count.png)

*Figure 3. Top: twin values counted (n < 10^5, both kn² − 1 and kn² + 1 prime) against the prediction from C2 for
the best k of each size. Bottom: z = (counted − predicted)/√predicted; dotted lines at ±3.*

**Predictions missed.** Four, all reported in `TESTS.md`:

- T6: run 1 took 3.41 h against the predicted 2.5 to 3 h. Sizes 45, 50, 70 and 73 took 491, 940, 962 and 508 s
  instead of about 2 to 3 minutes. The overrun sits in one sieve step with the largest filter tables (1,278 to
  1,393 MB), so a memory limit on the card is the likely cause; it has not been confirmed by a timing test.
- T3: scoring every k of 10 digits took 46 s against the predicted 20 s. The scoring itself took about 18 s; the
  refinement of the best 20,000 (about 28 s) had been left out of the prediction. 11 digits took 199 s against
  about 3 minutes.
- T5 (i): the product to 10^8 differed from the closed form by up to 7.75·10⁻⁵, a few times the predicted 10⁻⁵.
- T1: Shanks' constant came out within 1.2·10⁻⁵ at limit 10^7, ten times the predicted 10⁻⁶ (inside the pass mark
  of 10⁻³).

Two assumptions of the test code itself were also wrong and were corrected before T3 passed; one of them is worth
stating, because it is a result: the best one-digit k is 3, not 6. C2 to 10^6 is 1.674 for k = 3, 1.288 for 2,
1.004 for 7, 0.914 for 6 and 0.723 for 5; 6 is a residue modulo 5, so w(5) = 4.

---

## 4. What a high C2 buys

The reason for asking the question was practical: a k with a high C2 should give more twin primes. It does, but in
a specific sense, and the difference matters for anyone who wants to find large twins.

**The argument.** Before a candidate is tested for primality, a sieve removes every candidate that has a small
prime factor. A standard heuristic, based on Mertens' theorem, says that a number N that survives a sieve to depth
B is prime with probability about e^γ·ln B / ln N (γ is Euler's constant), whatever its form, once B is past the
primes where the form is special.
For a pair, two roughly independent sides give an expected number of tests per twin of about

```math
E(B) \approx \left(\frac{\ln N}{e^{\gamma} \ln B}\right)^2 ,
```

which does not contain k. A high C2(k) means that fewer candidates are removed by the small primes, so more
survive in a given range; it does not make a survivor more likely to be a twin.

**The measurement** (test T14 of the companion repository, made with its program; data and certificates are
there). Twins kn² ± 1 with n = c·2^e were searched at 300 digits for c in [1, 1,000,001), every sieve survivor
tested, for the 20-digit table k 28223278691360029662 and five random squarefree 20-digit k, at three sieve
depths:

| k | constant (odd primes) | twins found | predicted | z | tests per twin at B = 10^4 | at automatic depth | time per twin at automatic depth |
|---|---|---|---|---|---|---|---|
| table k | 19.59 | 171 | 153.3 | +1.43 | 1,690 | 412 | 0.05 s |
| random k1 | 0.22 | 3 | 1.7 | +0.97 | 1,092 | 543 | 0.07 s |
| random k2 | 0.22 | 4 | 1.7 | +1.71 | 833 | 418 | 0.05 s |
| random k3 | 5.27 | 37 | 41.3 | −0.66 | 2,108 | 553 | 0.07 s |
| random k4 | 4.43 | 34 | 34.6 | −0.11 | 1,932 | 508 | 0.07 s |
| random k5 | 1.30 | 15 | 10.1 | +1.52 | 1,287 | 396 | 0.05 s |

(With n even, P and Q are always odd, so the factor at 2 is the same for every k and the table uses the product
over the odd primes.) Every count is within |z| < 3 of its prediction, and each k found the same twins at all
three depths. **For the same range of c the table k gave 4.6 to 57 times the twins of the random k. At the
automatic sieve depth every k costs about the same per twin (0.05 to 0.07 s).**

So the table of this paper answers "which k gives the most twins in a given range of n", and for that the gain is
large. For the different question "how do I find a large twin prime fastest", the choice of k matters little once
the sieve is deep; the companion software therefore searches the form K·2^m ± 1 over many K and does not use the
table. This measurement rests on one size (300 digits), one table k and five random k.

---

## 5. Limitations and open points

- **Above 11 digits the search is not exhaustive.** The table gives the best k found in two minutes of search per
  size, among even k only from 12 digits. A better k may exist at every size from 12 to 75 digits.
- **Even for 1 to 11 digits the winner is not proven to be the maximum** (Section 3.1): the ranking uses a first
  pass to the primes below 3,000 and refines a shortlist of 20,000, and the margin at the cut was not recorded.
- **The C2 values in the table are products to 10^8.** Closed-form values exist only for 1 to 36 digits and are
  conditional on GRH; the intervals are conditional on RH. The class numbers come from PARI's `quadclassunit`; a
  certification of the class groups without GRH (PARI's `bnfcertify`) was not attempted and is feasible only for
  small discriminants.
- **The constants are conjectural as predictions.** Bateman–Horn is a conjecture, and it is used here with
  coefficients far larger than the range of n (Section 2.5). The direct counts agree with it for every winner;
  agreement is evidence, not proof.
- **No ceiling is given.** How close the best k found are to the largest C2 possible at each size is not known. A
  ceiling under GRH could be worked out from bounds on L(1, χ); this has not been done.
- **One unexplained overrun** of the run time in four sizes (Section 3.3).
- **Section 4 rests on one size, one table k and five random k.**
- **Prior work was searched on the web only**, and most sources were not read in full (Section 7 says which).
- **One machine.** Timings are from one PC; they affect how much was searched per size, not the correctness of
  any value in the table.

---

## 6. Reproducibility

**Software.** Python (`software/`), with the requirements of `requirements.txt`: cupy-cuda12x 14.2.0, numpy 2.2.6,
gmpy2 2.3.2, cypari 2.5.7, matplotlib 3.9.0. The search, the intervals and two of the tests need an NVIDIA
graphics card (the CUDA kernels are compiled at run time). `software/check_small.py`, `software/kt_cpu.py`,
`software/certify.py`, `software/t7_square.py` and `tests/test_cpu.py` run on the processor alone, and
`kt_digits.py run ... --cpu` searches small sizes without a card.

**Commands** (seed 0, tag run1):

```
python software/kt_digits.py run 1 75 2 --seed 0 --tag run1   # run 1 (3.41 h on the RTX 4070)
python software/kt_digits.py count                            # direct counts of twin values (the z values, Figure 3)
python software/check_small.py 7 --tag run1                   # T4, the second, separate search
python software/kt_verify.py interval                         # T5 (iv): RH intervals
python software/kt_verify.py finalists 36                     # closed-form values (GRH) of the finalists
python software/kt_verify.py factor                           # squarefree proofs
python software/t7_square.py                                  # T7
python software/kt_record.py ; python software/kt_figures.py  # table (also the README table) and Figures 1-3
python tests/test_cpu.py ; python tests/test_verify.py ; python tests/test_resume.py
python tests/test_record.py ; python tests/test_panel.py
```

`python panel/server.py` opens a small local control page for the same commands.

**Records.** `results/kt_record.md` and `.json` (the table), `results/kt_digits.json` (everything run 1 searched,
per size: method, coverage in words, configurations, timings, the five best k), `results/kt_verified.json`
(closed-form values and intervals), `results/kt_finalists_run1.json`, `results/kt_factors.json`,
`results/t7_square.json`, `results/runs_ledger.txt`; the logs of run 1 and its checks in `logs/`; `TESTS.md` (each
test with its prediction and result) and `LOG.md` (dated findings).

A run with the same seed and settings repeats the same search, because the work of a size is fixed in pairings;
the timings will differ.

---

## 7. References

How far each source was read is recorded in `research/prior_work.md`. In short: [8] was used directly (its formula
is implemented and its published table is reproduced by the code's self-check); [9] was read in about half; for
[10] the abstract was read and the full text searched; of the others, only titles, abstracts or search summaries
were seen, and they are cited for context, not for a specific
statement. Replacing the secondary sources in [2] and [6] by the primary papers is still to be done.

1. Bateman–Horn conjecture: heuristics, history and applications. arXiv:1807.08899.
2. Bateman–Horn conjecture. Wikipedia; Encyclopedia of Mathematics. First Hardy–Littlewood conjecture, Wikipedia
   (twin-prime constant 0.660161815).
3. Primes of the form n² + 1. OEIS A002496. Wolf, data on primes m² + 1 up to 10^20, arXiv:0803.1456.
4. Shanks, on numbers of the form n⁴ + 1, Math. Comp. 15 (1961).
5. Twin primes in quadratic arithmetic progressions. arXiv:1710.07827.
6. Twin Prime Search. Wikipedia.
7. Twin primes, The Prime Pages top 20, https://t5k.org/top20/page.php?id=1.
8. H. te Riele and H. C. Williams, New computations concerning the Cohen–Lenstra heuristics, Experimental
   Mathematics 12 (2003) 99–113, Section 3, formula (3-2).
9. D. H. J. Polymath, The "bounded gaps between primes" Polymath project: a retrospective. arXiv:1409.8361.
10. Luca, Maynard, Noubissie, Ouaknine, Worrell, Skolem meets Bateman–Horn. arXiv:2308.01152 (on the need for a
    version of the conjecture that is uniform in the coefficients; abstract read and full text searched).

Software used: PARI (`quadclassunit`, `factor`, `isprime`) through cypari; gmpy2; NumPy; CuPy; matplotlib.

---

## Appendix A: the full table

Best squarefree k found for each number of digits, run 1 (`results/kt_record.md`). C2, C(P), C(Q) are products to 10^8.
Every k is proven squarefree by full factorisation. "every k" = every k of that size was scored in the first pass
(not a proof of the best k, Section 3.1); "sweep" and "forced" = best found in the time given. Verification: exact = the closed-form value of Section 2.4, from class numbers, **conditional on GRH** (1–36 digits);
interval = proven range, **conditional on RH**; count z = (counted − predicted)/√predicted for n < 10^5.

| digits | best k | C2 | C(P) | C(Q) | method | exact C2 (GRH) | interval for C2 (RH) | count z |
|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 1.67462 | 1.0376 | 0.8405 | every k | 1.6746423 | 1.67446 to 1.67481 | +0.29 |
| 2 | 78 | 3.72465 | 1.5439 | 2.4497 | every k | 3.7246169 | 3.72391 to 3.72528 | −0.66 |
| 3 | 462 | 8.44192 | 2.4313 | 3.4893 | every k | 8.4420711 | 8.44018 to 8.44390 | +1.17 |
| 4 | 9030 | 8.59855 | 3.0475 | 2.8331 | every k | 8.5986536 | 8.59622 to 8.60104 | +0.69 |
| 5 | 85470 | 9.27342 | 3.2279 | 2.8962 | every k | 9.2732061 | 9.27023 to 9.27626 | +0.43 |
| 6 | 995610 | 10.17127 | 3.1533 | 3.2338 | every k | 10.1709145 | 10.16714 to 10.17476 | −1.51 |
| 7 | 2905518 | 11.16948 | 3.7019 | 3.0259 | every k | 11.1695003 | 11.16525 to 11.17411 | −1.54 |
| 8 | 83645562 | 12.51848 | 3.6959 | 3.3921 | every k | 12.5188211 | 12.51305 to 12.52467 | −0.01 |
| 9 | 186114390 | 13.21578 | 3.9596 | 3.3414 | every k | 13.2154789 | 13.20920 to 13.22189 | +0.12 |
| 10 | 2799260310 | 14.59515 | 3.9805 | 3.6728 | every k | 14.5951862 | 14.58752 to 14.60313 | −0.47 |
| 11 | 81959474982 | 14.90975 | 3.8631 | 3.8628 | every k | 14.9095155 | 14.90075 to 14.91872 | −0.30 |
| 12 | 881609116542 | 15.69049 | 4.1500 | 3.7841 | forced | 15.6899262 | 15.67990 to 15.70031 | −0.16 |
| 13 | 3336301378410 | 16.18552 | 4.0962 | 3.9560 | forced | 16.1851943 | 16.17433 to 16.19626 | +0.44 |
| 14 | 26617778651310 | 17.85528 | 4.1852 | 4.2706 | forced | 17.8549140 | 17.84213 to 17.86781 | +0.60 |
| 15 | 993771295333278 | 17.43587 | 4.8066 | 3.6313 | sweep | 17.4357971 | 17.42211 to 17.44973 | +0.02 |
| 16 | 7282944941762490 | 17.84342 | 4.0860 | 4.3687 | forced | 17.8434494 | 17.82866 to 17.85836 | +0.80 |
| 17 | 87159921172521582 | 18.16301 | 4.6442 | 3.9132 | sweep | 18.1632772 | 18.14742 to 18.17946 | +0.68 |
| 18 | 579220550597045742 | 18.78593 | 4.2978 | 4.3736 | forced | 18.7862251 | 18.76881 to 18.80339 | −1.00 |
| 19 | 7766638459398550578 | 19.20664 | 4.1216 | 4.6627 | forced | 19.2079699 | 19.18913 to 19.22649 | +0.20 |
| 20 | 28223278691360029662 | 19.58556 | 4.1651 | 4.7038 | forced | 19.5866039 | 19.56707 to 19.60619 | −0.57 |
| 21 | 803032763714070433698 | 19.67814 | 4.2580 | 4.6238 | forced | 19.6777766 | 19.65684 to 19.69879 | −0.77 |
| 22 | 5654248653002793015018 | 19.54686 | 4.4457 | 4.3986 | forced | 19.5459678 | 19.52466 to 19.56786 | +0.20 |
| 23 | 28294432951426547783262 | 19.93499 | 4.4002 | 4.5329 | forced | 19.9341448 | 19.91173 to 19.95709 | +0.79 |
| 24 | 898330479563234042805018 | 19.97977 | 4.2902 | 4.6581 | forced | 19.9792836 | 19.95563 to 20.00387 | −0.92 |
| 25 | 8476755714307942896514218 | 20.37706 | 4.5660 | 4.4641 | forced | 20.3775720 | 20.35209 to 20.40314 | −0.27 |
| 26 | 57423465207295272694665210 | 20.48781 | 4.4318 | 4.6246 | forced | 20.4875623 | 20.46096 to 20.51386 | +0.81 |
| 27 | 989064484148003554501305942 | 21.12557 | 4.5057 | 4.6907 | forced | 21.1257671 | 21.09738 to 21.15435 | +0.30 |
| 28 | 4897158881515817485782226398 | 21.39011 | 4.9955 | 4.2837 | forced | 21.3899183 | 21.36032 to 21.41938 | −0.16 |
| 29 | 77398011491019634395995858382 | 21.64380 | 4.6813 | 4.6250 | forced | 21.6431158 | 21.61236 to 21.67453 | −0.82 |
| 30 | 218930778393415376053592820378 | 21.62012 | 4.9774 | 4.3451 | forced | 21.6201122 | 21.58837 to 21.65138 | +0.25 |
| 31 | 1208207488367388041786312893218 | 21.40027 | 4.4528 | 4.8077 | forced | 21.4010483 | 21.36895 to 21.43279 | +0.60 |
| 32 | 80636819370524736608603542384002 | 21.79391 | 4.7144 | 4.6247 | forced | 21.7942972 | 21.75961 to 21.82831 | +0.39 |
| 33 | 949608713721347224375594507820538 | 22.20309 | 4.6264 | 4.8004 | forced | 22.2036662 | 22.16763 to 22.23983 | +0.03 |
| 34 | 6984726542070170628575400761955138 | 21.96201 | 4.7422 | 4.6328 | forced | 21.9615330 | 21.92497 to 21.99814 | −0.41 |
| 35 | 79366925473825932491697635966807790 | 22.32674 | 4.5713 | 4.8854 | forced | 22.3265776 | 22.28832 to 22.36490 | −0.54 |
| 36 | 600463590799453873661412017492489310 | 22.56180 | 4.8283 | 4.6753 | forced | 22.5622583 | 22.52237 to 22.60160 | −0.79 |
| 37 | 9568457453471421496797220209720959418 | 22.43676 | 4.5057 | 4.9808 | forced | – | 22.39648 to 22.47777 | −0.85 |
| 38 | 35228393048251913501596615404484878942 | 22.79585 | 4.2998 | 5.3028 | forced | – | 22.75340 to 22.83718 | +0.81 |
| 39 | 658022380311434963642147413562050549362 | 22.60772 | 4.6131 | 4.9027 | forced | – | 22.56610 to 22.65186 | −0.68 |
| 40 | 3872152829096406982518155602843667429922 | 22.91473 | 4.9137 | 4.6653 | forced | – | 22.87101 to 22.95957 | −1.85 |
| 41 | 59830903165796631130096200088885829810682 | 23.60371 | 4.7795 | 4.9398 | forced | – | 23.55627 to 23.65009 | −1.37 |
| 42 | 332197120707633669157155891186273716107422 | 23.40809 | 4.8505 | 4.8273 | forced | – | 23.36136 to 23.45602 | −1.18 |
| 43 | 1278471413487877648992342805609345038961458 | 23.52905 | 4.8132 | 4.8895 | forced | – | 23.48062 to 23.57704 | −1.45 |
| 44 | 26280871091087779404328845247240346198842242 | 23.81375 | 5.1722 | 4.6060 | forced | – | 23.76361 to 23.86411 | −0.47 |
| 45 | 589860850764388684335160104003112596606148770 | 23.93618 | 4.7663 | 5.0231 | forced | – | 23.88334 to 23.98735 | −0.04 |
| 46 | 8303498562856518156663715825593704499463927830 | 23.93448 | 5.0186 | 4.7708 | forced | – | 23.88114 to 23.98769 | +0.48 |
| 47 | 98265872267291430810410718879229199222121017070 | 24.26310 | 4.8945 | 4.9586 | forced | – | 24.20804 to 24.31847 | +1.64 |
| 48 | 547492405026359434280012815186761669686845515318 | 24.28325 | 5.1783 | 4.6906 | forced | – | 24.22726 to 24.33946 | +0.26 |
| 49 | 4805318054149103924501091731362741266464924141502 | 24.14165 | 5.2148 | 4.6308 | forced | – | 24.08537 to 24.19903 | +0.07 |
| 50 | 87614873044177960290560041381316470690738632093138 | 24.43488 | 4.9560 | 4.9315 | forced | – | 24.37564 to 24.49353 | +0.02 |
| 51 | 514948421191421328770009757560459048192467871136438 | 24.88630 | 4.8494 | 5.1329 | forced | – | 24.82495 to 24.94680 | +1.59 |
| 52 | 2640979477500981955548246999642988707202653618725418 | 24.61353 | 5.0455 | 4.8793 | forced | – | 24.55184 to 24.67397 | −1.54 |
| 53 | 18023897826882368920843933308281408311784780066326182 | 24.88127 | 5.0884 | 4.8915 | forced | – | 24.81939 to 24.94479 | +0.07 |
| 54 | 627017884630479572420311927124492357498506092219146982 | 24.96045 | 4.9092 | 5.0863 | forced | – | 24.89631 to 25.02567 | −1.73 |
| 55 | 5059703892651416996982789893111750435113388987580058338 | 25.25299 | 4.9599 | 5.0925 | forced | – | 25.18648 to 25.31948 | −0.45 |
| 56 | 29222204695582493158797016151458086384115902708650169438 | 25.07658 | 4.9277 | 5.0903 | forced | – | 25.00983 to 25.14367 | −0.83 |
| 57 | 613193825220373385206103636521585374276158944318244680098 | 25.36369 | 5.1747 | 4.9023 | forced | – | 25.29530 to 25.43378 | +0.35 |
| 58 | 5921218676442063071077945860160765486254152313711726818970 | 25.45541 | 4.9894 | 5.1033 | forced | – | 25.38460 to 25.52590 | +0.57 |
| 59 | 61989648108206059322140471588725219628813496445930710060322 | 25.47227 | 4.9260 | 5.1725 | forced | – | 25.40048 to 25.54429 | +0.70 |
| 60 | 266308449021920097980437719470503234597842006018725122050510 | 25.69106 | 5.1475 | 4.9920 | forced | – | 25.61919 to 25.76575 | −0.32 |
| 61 | 7382117454610128068184600522230556029373931735568564710898310 | 25.58413 | 5.2091 | 4.9127 | forced | – | 25.50968 to 25.65905 | +0.85 |
| 62 | 15408773186206739145268824451312297586234093212166433238412898 | 26.08076 | 5.2698 | 4.9502 | forced | – | 26.00337 to 26.15640 | +1.25 |
| 63 | 597906277995784066793965499455614971471117339805641726858890638 | 25.68913 | 5.0635 | 5.0746 | forced | – | 25.61177 to 25.76630 | +2.53 |
| 64 | 7063881886837333103352032479719295811808856420835599483379487282 | 26.19056 | 5.1428 | 5.0940 | forced | – | 26.11076 to 26.27091 | +1.29 |
| 65 | 26458832470777386090911757251040696181166753399734803500071304922 | 26.32892 | 5.2782 | 4.9892 | forced | – | 26.24732 to 26.40971 | +0.30 |
| 66 | 691113329609441500755807120492457999194911590073952742033209568830 | 26.38162 | 5.4881 | 4.8080 | forced | – | 26.29862 to 26.46480 | +0.20 |
| 67 | 9214069436066830127770918487182483365204396127558343104398101580822 | 26.30795 | 5.1669 | 5.0929 | forced | – | 26.22474 to 26.39321 | −1.07 |
| 68 | 60149620939974772938648661593565547513229941743198385434539911474358 | 26.56312 | 4.8821 | 5.4420 | forced | – | 26.47594 to 26.64804 | −0.32 |
| 69 | 135450548258811566849451102779462241586882771648956295540671947591742 | 26.77599 | 5.0442 | 5.3095 | forced | – | 26.68988 to 26.86424 | +0.41 |
| 70 | 1341394253645064673826592932753831919725443063861753730838117436578798 | 26.64236 | 5.1991 | 5.1252 | forced | – | 26.55401 to 26.72996 | +0.09 |
| 71 | 32076861144457372265220703390876153868479979376328261786240082490784278 | 26.90432 | 5.1434 | 5.2322 | forced | – | 26.81318 to 26.99430 | −0.79 |
| 72 | 582329815148712960770269569276820503236439164779488859308661706335135362 | 26.85394 | 5.2193 | 5.1463 | forced | – | 26.76246 to 26.94638 | −1.12 |
| 73 | 6732898220129341530526516201813907757613972583792317880675740386521713662 | 27.07605 | 5.3862 | 5.0284 | forced | – | 26.98202 to 27.17013 | +2.28 |
| 74 | 83741154111476255511076331829267370742505579619244498214712158881427607170 | 26.99236 | 5.4674 | 4.9381 | forced | – | 26.89607 to 27.08632 | −0.77 |
| 75 | 123855671276278066554544823899057063002241892472342621829675578605252415870 | 27.06819 | 5.1274 | 5.2805 | forced | – | 26.97320 to 27.16443 | +0.18 |
