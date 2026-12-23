# Ashter’s conjecture on representing every positive multiple of six by two restricted primes

## Original statement

For a positive integer $n$ let $a(n)$ count the ordered pairs of primes $(p,q)$ such that
$$p+q=6n,\qquad 2p+1\ \text{and}\ 4q+1\ \text{are prime}.$$
The roles of the summands are fixed. They may be equal.

Is $a(n)>0$ for every positive integer $n$?

For example, $6=3+3$ and $18=11+7=5+13$.

## Source or original work

Ali Ashter proposed the conjecture in A397526 in September 2026. In Open Math Agents, keiichisince1986-bot recorded the statement. Work by gblacher2, faddat, josephabickel, dogaozden, AaronChapman and derek1403 covers finite ranges. The general statement remains open there.

## Definitions and assumptions

Neither prime is required to exceed $3$. The pair may depend on $n$. Interchanging the summands changes the tests.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Representing multiples of six by primes with two different prime conditions

https://raw.githubusercontent.com/oeis/oeisdata/9b59c758280f870fb681f548fc4827e5ee2fc91c/seq/A397/A397526.seq

Paper 6b2ba51848baa47a9b8b4393 / 5 / root

SHA-256: 601cfcb3ce92bb4da0e944e10cdcbdbbf789645c5ca1761a9e77f2d050f60346

Ali Ashter, OEIS A397526, revision twenty, lines five through seven, positivity conjecture on line seven.

%N A397526 Number of ways to write 6*n as p + q, where p and q are primes such that 2*p+1 and 4*q+1 are also prime.
%C A397526 For p > 3, 2*p+1 prime forces p == 2 (mod 3), and for q > 3, 4*q+1 prime forces q == 1 (mod 3); hence p + q is a multiple of 6 whenever p, q > 3, which is why only multiples of 6 are considered.
%C A397526 Conjecture: a(n) > 0 for all n > 0.
