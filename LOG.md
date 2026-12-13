# Log

## 2026-12-06

- Project skeleton created (README, LOG, TESTS, LICENSE, requirements, `software/_paths.py`).
  (Entries of this day are copied unchanged from the original project's log; "Task n" is a step of its working plan.)
- Prior-work check done (see `research/prior_work.md`): no search for the best k in kn² ± 1 twin pairs, and no
  published table of such k, was found; only the general Bateman–Horn framework and N ± 1 proof methods.
- Task 2: `software/kt_math.py` (family maths) and `tests/test_cpu.py` section 1 written; T1 passed (`SECTION 1 PASS`).
- Task 3: `software/kt_gpu.py` (GPU engine: forced p^2 classes, square guard for p <= 251, kernels score, ksum,
  brute) and section 2 of `tests/test_cpu.py`; T2 passed. Sieve 4.8-5.4 x 10^11 pairings/s on a 30-digit forced
  layout; every k scored at 5.1 x 10^8 k/s (12 digits about 30 min on the card).
- Task 4: `software/kt_digits.py` (size driver: configurations, combination order, checkpoints, STOP/PAUSE/RUNNING,
  progress.json, ledger, count) and `software/kt_cpu.py` (processor-only scorer for --cpu); section 3 of
  `tests/test_cpu.py` and `tests/test_resume.py`; T3 passed. Every k: 10 digits 46 s, 11 digits 199 s (4.95e8 k/s),
  12 digits would be about 30 min, so EVERY_K_MAX = 11. Above that each size tries three configurations (the number
  j of primes = 3 mod 4 forced into k: the best j by a processor estimate and its neighbours; j is 0 or 1 at 12-16
  digits and grows to 17 at 75). The work of a size is fixed in pairings, so a stopped and resumed run gives the same record.
  The best 1-digit k is 3 (C2 1.674), not 6: 6 is a residue mod 5.
- Task 4 review fixes: a size now uses its whole budget (filters relaxed in stages, then more configurations; 13
  digits at 2 min: 120 s of planned work, before about 2 s), every configuration reaches the whole size (L*M >= 10^D),
  each record says in words what was searched ("coverage"; from 12 digits only even k), the lock is atomic and also
  held by `count`, one checkpoint per tag. Measured cost model: 2.5e8 survivors scored a second, 0.03 s a progression
  plus 0.01 s a card batch. Sizes take 10-20% longer than planned plus a few seconds of refinement.
- Task 5: wrote `software/check_small.py` (independent 1-7 digit search, kt_math only); T4 pre-registered, preliminary run in a scratch folder.
- Task 5 result (scratch test_t5): winners 1-7 digits 3, 78, 462, 9030, 85470, 995610, 2905518 identical to the card, ALL 7 AGREE; check_small took 2 min 54 s, card run about 66 s.
- Task 6: `software/certify.py` (exact C(P), C(Q), C2 from class numbers, PARI quadclassunit, conditional on GRH),
  `software/bach_bound.py` (te Riele-Williams range for log L(1, chi_D), T = 5e8, on the card; conditional on RH) and
  `software/kt_verify.py` (commands finalists, interval, factor; `--results DIR`). The range is applied to the primitive
  character chi_D0 (D0 = k or 4k, -k or -4k) with the factor at 2 added exactly; odd p | k above 10^9 widen the upper
  end. T5 (i)-(iii) PASS: exact C2 within 7.8e-5 of the product to 10^8 for 50 k of 1-30 digits; ranges contain the
  exact values (half-width 0.01% at 1 digit to 0.13% at 27 digits). On the test_t5 bests (1-7 digits) every best value
  is inside its range, the exact values keep every winner and order, and every best k is proven squarefree. A range
  costs about 4 s a k on the card plus 6.5 s for R to 10^8; an exact value about 7 s (mostly R).
- Run 1 (6 Dec 2026, `kt_digits.py run 1 75 2 --seed 0 --tag run1`, 3.41 h): best squarefree k for every size from 1
  to 75 digits. Every k scored up to 11 digits; 2 minutes of forced-prime search a size above. C2 of the winner:
  1.675 (1 digit), 14.6 (10), 20.0 (24), 24.4 (50), 27.07 (75); the largest is 27.076 at 73 digits. Every winner from
  2 digits is even and divisible by 3 and carries most small primes = 3 mod 4. Four sizes (45, 50, 70, 73) ran 4-8
  times over their budget; cause still to be found before any run 2.
- Run 1 checks: T4 `ALL 7 AGREE`; T6 PASS (all 75 winners proven squarefree with D digits, C2 to 10^6/10^7/10^8
  within 0.083%, ranges contain every best value, half-widths up to 0.353%; exact values for the 180 finalists of
  1-36 digits keep every winner and top-5 order); twin counts match the prediction (mean z -0.04, sd 0.89).
- T7 (square multipliers, `software/t7_square.py`): k = a^2 m never gives more twins below a fixed size than m. In the
  one pair where every p | a is forced (a = 2, m = 3) the counts are identical (17284); otherwise k's count is about
  1/a of m's, while C2(k)/C2(m) is 2 or 1. A large C2 from a square factor is not a real gain.


## 2026-12-08: the project is split in two

The original project (repository "Prime-Rich-Quadratic-Twin-Generators") held two pieces of work: the search for
the best k (this log's entries of 6 Dec) and a program that finds and proves large twin primes K·2^m ± 1. On the
author's decision they now live apart. This repository holds the best-k research with its search software; the
proving program and its research are in <https://github.com/Neon-Sparks/kt-prime-search> (the original
repository, renamed; on 13 Dec 2026 it took the name kt-prime-search, and the address here was updated).

- Copied unchanged: the search and verification software (`software/`), the control page (`panel/`), the tests
  with their fixtures (`tests/`), the results of run 1 (`results/`), its logs (`logs/`), three figures, the
  licence and the requirements. This repository starts with a new history; the earlier history of these files
  is in the companion repository.
- Changed on the way: (1) `software/kt_verify.py`: a remark in its opening comment that the Riemann hypothesis
  for these L-functions was "reported proven" was removed, because no source for it could be found on 8 Dec
  2026; the label "conditional on RH" stands on its own. Comment only, no code. (2) Three logs named the old
  working folder in their last line; the folder name was cut to `results/...`, and the folder part of one
  warning line in `logs/run1_interval.log` was cut to `site-packages\...`. (3) `research/prior_work.md`
  keeps the parts that concern this research; a line that said all record twins have the form k·2^n ± 1 was
  corrected (not all do).
- Written again from the records: the paper (`paper/paper.md`), its summary and the README. The paper now says
  "closed-form values, conditional on GRH" where the first-release paper said "exact values", states the size
  of the cut-off errors, says plainly that a complete first-pass scoring is not a proof of the best k, and
  separates what is conjecture from what is not (its Section 2.5). No number in the table changed.
- The tests were run again in the new folder, and the paper and the repository were audited by a separate
  reviewer before publication; both are recorded in the next entry.

## 2026-12-08: audit before publication, and what it changed

A separate reviewer (an AI model in its own session, read-only, with the records in front of it) audited the
paper, the summary, the README and the contents of the repository. It checked the numbers against the result
files and `TESTS.md`, the mathematics of the paper's Section 2 step by step, the description of the search
against `software/kt_digits.py`, and the repository for leftovers of the proving software and for personal
details. It did not run anything, did not look at the figures, and did not re-check the 75-row tables (those
were copied by script). It reported 4 errors, 8 weaker points and 9 minor ones. All 4 errors and all 8 weaker
points were confirmed against the records and fixed:

- The description of the search methods was wrong, and the first-release paper had the same error. A "sweep"
  is a configuration whose every combination of forced classes was searched, not a search with nothing forced;
  and the number j of forced primes runs from 0-5 at 12 digits to 17-19 at 75 digits (the paper had said 0 or 1
  at 12-16 digits and 17 at 75, a sentence from before the search was changed). Section 3.1 was written again
  from `results/kt_digits.json` and the code. It now also says that the refinement keeps 1,000 k at 12-75
  digits (20,000 only where every k is scored), and that the method column describes the whole size.
- A fourth missed prediction was added (T3: every k of 10 digits took 46 s against a predicted 20 s).
- Section 2.5 had said that k is larger than any power of the range of n. It is not: 10^75 is the 15th power
  of 10^5. The text now says so and cites the uniform hypothesis as what it is.
- "Every factor of R is at most 1" holds at odd primes only (at 2 the factor is 2 for odd k); the bound on
  the cut-off uses odd primes only and stands. Corrected in the paper and in the comment of `kt_verify.py`.
- The legends written by `software/kt_record.py` no longer call the every-k sizes a "complete search"; the
  same words were changed in the README table and in `results/kt_record.md`. No number changed.
- The `count` command was added to the lists of commands; a note on the part of `tests/test_verify.py` that
  is skipped without a scratch run was added; the prior-work notes gained an entry for te Riele and Williams;
  "independent program" became "a second, separate program" (it shares `kt_math.py`'s tables); the first
  lines of two test files, which carried test numbers that clash with `TESTS.md`, were renamed.
- Of the minor points, six were fixed (wording, one table heading, one leftover name on the control page).
  Left as they are: the entry of 6 Dec above is an unchanged copy; the web addresses carry the name of the
  GitHub account, which they need.

**Checks after the fixes, run in this repository's own folder (8 Dec 2026, about 10:40 to 10:55 UTC):**

- `tests/test_cpu.py` (sections 1 to 3), `tests/test_record.py`, `tests/test_panel.py`: pass.
- `tests/test_verify.py` (about 8 minutes, with PARI and the graphics card): T5 (i), (ii) and (iii) pass; the
  part that needs a scratch run of the search was skipped, as the README says.
- `tests/test_resume.py` (graphics card): a stopped and resumed run gave the same result as an uninterrupted one.
- `software/kt_record.py` was run again on the committed result files. `results/kt_record.md` came out
  unchanged. `results/kt_record.json` gained one empty field per size (`excluded_not_squarefree`, the list of k
  thrown out by the full factorisation; it is empty at all 75 sizes): the committed file had been written before
  the last review added that field. The file written now is the one committed; no number changed.
- Figure `report/figures/kt_best_c2.png` was drawn again, because its legend called the sizes of 1 to 11 digits
  a complete search; the points are the same.
