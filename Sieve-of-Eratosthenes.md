The sieve of Eratosthenes is one of the most efficient ways to find all of the smaller primes.

## Algorithm Description
A prime number is a natural number which has exactly two distinct natural number divisors: 1 and itself.

To find all the prime numbers less than or equal to a given integer _n_ by Eratosthenes' method:

1. Create a list of consecutive integers from 2 through n: (2,3,4, ..., n).
2. Initially, let _p_ equal 2, the first prime number.
3. Starting from _p_, enumerate its multiples by counting to n in increments of _p_, and mark them in the list (these will be _2p_, _3p_, _4p_, ..., n _p_; the _p_ itself should not be marked).
4. Find the first number greater than _p_ that is not marked. If there was no such number, stop. Otherwise, let _p_ now equal this new number (which is the next prime), and repeat from step 3.

Further optimization of this algorithm is explained in detail by Jonathon Sorenson, in [An Introduction to Prime Number Sieves](ftp://ftp.cs.wisc.edu/pub/techreports/1990/TR909.pdf).

## References
* [http://en.wikipedia.org/wiki/Sieve_of_Eratosthenes](http://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)