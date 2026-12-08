# Plain-language summary

*The full paper is [paper.md](paper.md). This page explains the work for a general reader.*

## What are twin primes?

A prime number can only be divided evenly by 1 and itself: 2, 3, 5, 7, 11, 13 and so on. Twin primes are two primes
that differ by 2, like 11 and 13, or 29 and 31. Nobody has proved that twin primes go on for ever.

## The idea

Pick a whole number k and look at the pairs k·n² − 1 and k·n² + 1 for n = 1, 2, 3, … They always differ by 2, so
whenever both are prime you have a twin pair. Some choices of k give far more twins than others, because a good k
already "dodges" small prime divisors such as 3, 7 and 11. A formula from number theory (the Bateman–Horn
conjecture) gives each k a score, C2, that predicts how many twins it will produce. A score of 1 means "as good as
two random odd numbers".

## What we did

For each length of k from 1 to 75 digits we searched for the k with the highest score, using a graphics card.

- For k of up to 11 digits every possible k was scored.
- For longer k we report the best found in two minutes of searching per size. A better k may exist there.

The best score rises from about 1.7 (k = 3) to about 27 for 75-digit k.

## How we checked it

- A second program, with different limits and its own test for repeated factors, found the same winners for 1 to
  7 digits.
- Every winning k was fully factorised, to prove that it has no repeated prime factor. Repeated factors give a
  misleadingly high score; we explain why and test it.
- The scores were computed in two further ways: as closed-form values and as guaranteed ranges. Both rely on
  famous unproven statements (the Riemann hypothesis or its generalisation), so they are labelled "conditional".
- For every winner we counted the actual twins for n below 100,000. The counts match the predictions.

## What a high score is good for

A high-scoring k gives many more twins in the same stretch of n: 4.6 to 57 times more than random k in our test.
But if the aim is to find one very large twin prime as fast as possible, the choice of k matters little: once the
candidates with small divisors have been thrown out, each remaining candidate is about as likely to be a twin
whatever the k. That measurement was made with the companion program, which finds and proves large twins
(<https://github.com/Neon-Sparks/kt-twin-prime-search>).

## How we kept ourselves honest

Before every test we wrote down what we expected and what would count as a pass, and afterwards what happened,
including the misses: the main search and one smaller timing took longer than predicted, and two accuracy
estimates were too optimistic (inside their pass marks). Only measured results are reported as results.

## What is not claimed

- That the k of 12 to 75 digits are the best possible: they are the best found in the time given.
- That the winners of 1 to 11 digits are proven to be the best: every k was scored, but the final ranking refines
  a shortlist.
- That the predictions are proven: the Bateman–Horn conjecture is a conjecture.
