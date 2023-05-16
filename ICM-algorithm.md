# ICM algorithm

The ICM creates and maintains an unstable systems using software and multicore cpu. Here is an overview of the elements involved and the algorithm described in general term.

* number = 64 bits
* primes = 64 pairs of unique prime numbers, larger primes yields better quality
* thread = icm hashing function with these elements:
* in = pointer to a number
* out = pointer to a number
* entropy = private number

1. Repeat forever
> 1. Repeat 64 times (x)
> > 1. Rotate input
> > 2. Read input bit
> > 3. Multiply primes[x][bit] with entropy
> > 4. Add entropy to output
> 2. XOR entropy with output
