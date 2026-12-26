# The first nonsquarefree primitive practical value at a prime exponent

## Original statement

The least prime $p$ for which $2^p-2$ is primitive practical and divisible by the square of some prime is $103$.

## Source or original work

Frank M Jackson made this observation in the second revision. He also supplied the program linked in the entry.

## Definitions and assumptions

A positive integer $m$ is practical if each integer from $1$ to $m$ is a sum of distinct positive divisors of $m$. It is primitive practical if it is practical and, for each prime $q$ with $q^2\mid m$, the quotient $m/q$ is not practical. This last condition holds automatically when $m$ is squarefree.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Frank M Jackson on primitive practical numbers two below powers of two with prime exponents

https://raw.githubusercontent.com/oeis/oeisdata/faa633fea89877e0ae9f325dad0f9609bc33431e/seq/A401/A401476.seq

Paper 6b2f04b4d1b735231f1fad55 / 3 / root

SHA-256: 67b1c6da8823a06172240287f71bacaa19d36f09e3bff6b39c0420961d645c57

Frank M Jackson, OEIS A401476, revision ten, line eight, least exponent yielding a nonsquarefree primitive practical value.

%C A401476 The first nonsquarefree primitive practical number of the form 2^p - 2, with p prime, occurs at p = 103.
