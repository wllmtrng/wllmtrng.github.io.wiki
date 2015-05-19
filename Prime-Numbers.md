## Testing for Prime
If a number `n` is not a prime, it can be factored as:
```
n = a*b
```
If both `a` and `b` are greater than the square root of `n`, then `a*b` is greater than `n`. Therefore either `a` or `b` must be less than or equal to the square root of `n`. `n` must also have at least one prime factor <= `sqrt(n)`.

### Inferences
* Every number `n` can at most have one prime factor greater than `sqrt(n)`.
* If there is not a prime factor less than or equal to the square root of `n`, then `n` is prime.
 
## Sieve of Eratosthenes
The sieve of Eratosthenes is one of the most efficient ways to find all of the smaller primes.

### Algorithm Description
A prime number is a natural number which has exactly two distinct natural number divisors: 1 and itself.

To find all the prime numbers less than or equal to a given integer _n_ by Eratosthenes' method:

1. Create a list of consecutive integers from 2 through n: (2,3,4, ..., n).
2. Initially, let _p_ equal 2, the first prime number.
3. Starting from _p_, enumerate its multiples by counting to n in increments of _p_, and mark them in the list (these will be _2p_, _3p_, _4p_, ..., _np_; the _p_ itself should not be marked).
4. Find the first number greater than _p_ that is not marked. If there was no such number, stop. Otherwise, let _p_ now equal this new number (which is the next prime), and repeat from step 3.

Further optimization of this algorithm is explained in detail by Jonathon Sorenson, in [An Introduction to Prime Number Sieves](ftp://ftp.cs.wisc.edu/pub/techreports/1990/TR909.pdf).

### Python Example
```python
def sieveOfEratosthenes(n):
    """ Returns a list of prime numbers up to n using sieve of Eratosthenes"""
    # Create a list of integers from 0 to N, and mark them all as primes
    a = [True] * (n+1)
    a[0] = a[1] = False
    # Starting from 2, mark all multiples as false to indicate they are not prime
    for i in range(2,n+1):
        j = i+i
        while j <= n:
            if a[j] == True:
                a[j] = False
            j += i

    primes = []
    for (i, isprime) in enumerate(a):
        if isprime:
            primes.append(i)

    return primes
```

## All primes greater than 3 are in the form of `6k+/-1`
```
6k+2 is divisible by 2
6k+3 is divisible by 3
6k+4 is divisible by 2
Only 6k+1 and 6k+5 are not divisible by either 2 or 3.
Therefore all primes greater than 3 are in the form of 6k+/-1.
```
## References
* [http://en.wikipedia.org/wiki/Sieve_of_Eratosthenes](http://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)
* [http://stackoverflow.com/questions/5811151/why-do-we-check-upto-the-square-root-of-a-prime-number-to-determine-if-it-is-pri](http://stackoverflow.com/questions/5811151/why-do-we-check-upto-the-square-root-of-a-prime-number-to-determine-if-it-is-pri)
* [http://math.stackexchange.com/questions/417909/primality-test-square-root-of-n](http://math.stackexchange.com/questions/417909/primality-test-square-root-of-n)