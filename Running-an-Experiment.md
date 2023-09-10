The main.py file in the root folder of the repository gives an example of running an experiment with concurrent interval schedules.
This page also provides an explanation of the code.


# Settings
With the current code, there is not any type of object implemented for handling experiments, but this will likely be implemented in the future. There is also not a way to take input from a standardized format such as a .JSON file; this will also liley be implemened in the future.

To set up the experiment settings with the current code they must be given to the program in the script for running the experiment. Below is a list of the required settings and where to put them.

## Organism Settings
population size: given to the `AnOrganism` object
mutation rate: given to the `AnOrganism` object
lower bound of the phenotypic range: given to the `AnOrganism` object
upper bound of the phenotypic range: given to the `AnOrganism` object
form of the fitness density function*: given to the `AnOrganism` object
landscape for how fitness values are calculated**: given to the `AnOrganism` object
method of recombination***: given to the `AnOrganism` object


* only 'linear' is implemented currently
** only 'circular' is implemented currently
*** only 'bitwise' is implemented currently

## Schedule Settings

### Interval Schedule*
response class lower bound: given to `IntervalSchedule` object
response class upper bound: given to `IntervalSchedule` object
interval mean: given to `IntervalSchedule` object
interval function**: given to `IntervalSchedule` object
mean of the fitness density function: given to `IntervalSchedule` object

*only interval schedules are implemented currently
** this takes a function from the equations.py file in the utils folder. I used this to that the intervals could be fixed, drawn from an exponential distribution, or generated with the Fleshler Hoffman method (the Fleshler Hoffman method is not implemented)


## Concurrent Schedules

The ConcurrentSchedRunner class can be used to run concurrent schedules. It takes the organism settings as a tuple, schedule settings for the left schedule as a tuple, and schedule settings for the right schedule as a tuple. Although, it may be more flexible to modify this so that the arguments for building the organism schedules can be passed as a dictionary. The `.run()` method will run 1 generation. The ConcurrentSchedRunner object will also store the emissions, the reinforcers, and the responses for both alternatives in a dictionary.


