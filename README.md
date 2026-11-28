# Kimberling–Moses Conjecture 14 on complementary sequences

Adding $2$ to the defining equation of a pair of complementary sequences has a simple effect on the first sequence. Its terms increase by $2,1,1$ in a repeating cycle, starting at index zero. This repository proves that law for every index in Lean. Kimberling and Moses proposed it after computations through $n=10{,}000$. [*Complementary Equations with Advanced Subscripts*, J. Integer Sequences 24 (2021), Conjecture 14, p. 12](https://cs.uwaterloo.ca/journals/JIS/VOL24/Kimberling/kimb23.pdf#page=12)

## The theorem

Let $(a,b)$ and $(a',b')$ each be a pair of strictly increasing sequences that partition the positive integers. Start at $n=0$, take $b_0=b'_0=1$, and impose

$$
a_n=b_{2n}+b_{4n},\qquad a'_n=b'_{2n}+b'_{4n}+2.
$$

Both pairs exist and are unique. Their first sequences satisfy

$$
a'_n-a_n=\begin{cases}2 & 3\mid n,\\1 & 3\nmid n.\end{cases}
$$

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| $a_n$ | 2 | 10 | 17 | 23 | 31 | 38 |
| $a'_n$ | 4 | 11 | 18 | 25 | 32 | 39 |
| $a'_n-a_n$ | 2 | 1 | 1 | 2 | 1 | 1 |

## How the proof works

In each block $\{7n+1,\ldots,7n+7\}$, one position belongs to the first sequence and the other six belong to its complement. For offset zero the selected positions cycle through $2,3,3$. For offset two the selected position is always $4$, so $a'_n=7n+4$. The proof verifies the equations at the first nine indices and extends them by induction. Increasing $n$ by $9$ adds $63$ to the selected entry, while advancing the complement by $18$ indices adds $21$. Uniqueness identifies these constructed pairs with any solutions of the equations. Subtracting their selected entries gives the cycle. [Construction and theorem `KimberlingMoses.conjecture14`](sequences/KimberlingShifts.lean) · [Definition of a solution and proof of uniqueness](sequences/KimberlingBlocks.lean)

## Earlier work and shared sources

The offset-zero formula already appears in Ilya Bogdanov’s 2019 answer on offsets zero and one. The OEIS GitHub entries record the offset-zero pair. Conjecture 14 compares offsets **zero and two**. [Bogdanov’s argument](https://mathoverflow.net/questions/342867/difference-of-two-integer-sequences-all-zeros-and-ones) · [OEIS A304809](https://github.com/oeis/oeisdata/blob/091a90f51479669655f4e46343867ea2abd5d4ff/seq/A304/A304809.seq) · [OEIS A304810](https://github.com/oeis/oeisdata/blob/091a90f51479669655f4e46343867ea2abd5d4ff/seq/A304/A304810.seq)

The combined source file also proves the neighboring offset identities in Conjectures 15 and 16. This repository selects Conjecture 14 as its entry point. The same file is present in the author's archive and in the companion repository for Conjecture 6. [Archived source](https://github.com/4ndrxxs/formal-combinatorics/blob/1024b8d59eca29300691c87cb92c1c1fa51940c6/sequences/KimberlingShifts.lean) · [Copy in the Conjecture 6 repository](https://github.com/4ndrxxs/kimberling-moses-conjecture-6/blob/b63b80ffbbe22d1725acae9ee6de6fd2d522478f/sequences/KimberlingShifts.lean)

## English manuscript

The paper gives the exact periodic difference pattern in Conjecture 14 and treats the equations in Conjecture 6 in the same notation. [English manuscript (PDF)](https://github.com/4ndrxxs/kimberling-moses-conjecture-6/blob/main/paper/main.pdf) · [LaTeX source](https://github.com/4ndrxxs/kimberling-moses-conjecture-6/blob/main/paper/complementary-sequences.tex)

## Check the proof

From the repository root, with [elan](https://github.com/leanprover/elan) installed, run

~~~sh
lake exe cache get
lake build
lake env leanchecker -v KimberlingShifts
lake env lean Result.lean
~~~

The project pins Lean 4.36.0 and its mathlib revision. The kernel command replays the module that defines `KimberlingMoses.conjecture14`. The final command prints that theorem’s axiom dependencies. [Toolchain](lean-toolchain) · [Dependency versions](lake-manifest.json) · [Result.lean](Result.lean)
