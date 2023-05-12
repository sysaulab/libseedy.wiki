# icmstat internal details

* number means 32 bit
* cycle means 2^32 numbers
* cycles means data analyses counted in cycle ratio
* possible means lowest the two:
> 1. Quantity of numbers analyzed
> 2. 2^32 
* usage = ( unique numbers identified ) / possible

This test observes a stream and identify every unique number.  Each cycle represent the opportunity to observe every number once.
The test logs the result every second and report at various stages of completion.

## Stage 0
Goal	quantity analyzed >= 1 cycle 
Data 	usage

## Stages 1-9
Goal	usage > threshold
> where threshold is a ratio represented by “0.” followed by (stage number) of “9”
> Ex.:  stage 4 = 0.9999
Data	cycles

## Stage 10 
Goal	usage >= 1.0
Data	cycles
