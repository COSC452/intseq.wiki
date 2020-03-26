# Sequences With Formulas
- Alex
    - A000108
      - Catalan numbers: C(n) = binomial(2n,n)/(n+1) = (2n)!/(n!(n+1)!). Also called Segner numbers.
    - A006337
      - An "eta-sequence": floor((n+1)\*sqrt(2)) - floor(n\*sqrt(2)).
    - A003188
      - Decimal equivalent of Gray code for n.
    - A000292
      - Tetrahedral (or triangular pyramidal) numbers: a(n) = C(n+2,3) = n*(n+1)*(n+2)/6.
- Conrad
    - A037270
      - a(n) = n^2 \* n^2 + 1)/2 (could be a good test function)
- Scott
    - A010186
      - Continued fraction for sqrt(125)
      - a(n) = (1/25)*(-68*(n mod 5) - 3*((n+1) mod 5) + 17*((n+2) mod 5) + 37*((n+3) mod 5) + 102*((n+4) mod 5)) -            11*(C(2*n,n) mod 2)
    - A002450
      - a(n) = (4^n - 1)/3

# Sequences Without Formulas
- Alex
    - A034376
      - Cubes with all digits even
    - A005234
      - Primorial plus 1 primes: primes p such that 1 + product of primes up to p is prime.
    - A000376
      - Topswops (2): start by shuffling n cards labeled 1...n. If top card is m, reverse order of top m cards. Repeat until 1 gets to top, then stop. Suppose the whole deck is now sorted (if not, discard this case). a(n) is the maximal number of steps before 1 got to the top.

- Conrad
    - (Couldn't find ID number)
      - Number of consecutive composite numbers (1, 1, 3, 1, 3, 1, 3, 5, ...)
    - A025395
      - Numbers that are the sum of three positive cubes in exactly one way (3, 10, 17, ...)
    - A007843
      -Least positive integer k for which 2^n divides k!
