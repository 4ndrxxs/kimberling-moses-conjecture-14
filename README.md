# Kimberling–Moses Conjecture 14 on offset two

How does adding 2 to $a_n=b_{2n}+b_{4n}$ change the complementary sequence $a$?

## Theorem

Compared with offset zero, $a_n$ increases by 2 at multiples of 3 and by 1 at the other indices.

## Proof

The main Lean files are listed in reading order.

- [KimberlingShifts](sequences/KimberlingShifts.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://cs.uwaterloo.ca/journals/JIS/VOL24/Kimberling/kimb23.pdf#page=12)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
