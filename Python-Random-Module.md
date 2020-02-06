Python has a built-in module that you can use to make random numbers.

The random module has a set of methods:

Method	Description
* 1. seed()	Initialize the random number generator
* 1. getstate()	Returns the current internal state of the random number generator
* 1. setstate()	Restores the internal state of the random number generator
* 1. getrandbits()	Returns a number representing the random bits
* 1. randrange()	Returns a random number between the given range
* 1. randint()	Returns a random number between the given range
* 1. choice()	Returns a random element from the given sequence
* 1. choices()	Returns a list with a random selection from the given sequence
* 1. shuffle()	Takes a sequence and returns the sequence in a random order
* 1. sample()	Returns a given sample of a sequence
* 1. random()	Returns a random float number between 0 and 1
* 1. uniform()	Returns a random float number between two given parameters
* 1. triangular()	Returns a random float number between two given parameters, you can also set a mode parameter to specify the midpoint between the two other parameters
* 1. betavariate()	Returns a random float number between 0 and 1 based on the Beta distribution (used in statistics)
* 1. expovariate()	Returns a random float number between 0 and 1, or between 0 and -1 if the parameter is negative, based on the Exponential distribution (used in statistics)
* 1. gammavariate()	Returns a random float number between 0 and 1 based on the Gamma distribution (used in statistics)
* 1. gauss()	Returns a random float number between 0 and 1 based on the Gaussian distribution (used in probability theories)
* 1. lognormvariate()	Returns a random float number between 0 and 1 based on a log-normal distribution (used in probability theories)
* 1. normalvariate()	Returns a random float number between 0 and 1 based on the normal distribution (used in probability theories)
* 1. vonmisesvariate()	Returns a random float number between 0 and 1 based on the von Mises distribution (used in directional statistics)
* 1. paretovariate()	Returns a random float number between 0 and 1 based on the Pareto distribution (used in probability theories)
* 1. weibullvariate()	Returns a random float number between 0 and 1 based on the Weibull distribution (used in statistics)