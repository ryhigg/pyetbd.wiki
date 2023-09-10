The main.py file in the repository's root folder gives an example of running an experiment with concurrent interval schedules.
This page also explains the code.


# Settings
With the current code, no object is implemented for handling experiments, but this will likely be implemented in the future. There is also no way to take input from a standardized format such as a .JSON file; this will also likely be implemented in the future.

To set up the experiment settings with the current code, they must be given to the program in the script for running the experiment. Below is a list of the required settings and where to put them.

## Organism Settings
- Population size: given to the `AnOrganism` object
- mutation rate: given to the `AnOrganism` object
- lower bound of the phenotypic range: given to the `AnOrganism` object
- upper bound of the phenotypic range: given to the `AnOrganism` object
- a form of the fitness density function<sup>1</sup>: given to the `AnOrganism` object
- landscape for how fitness values are calculated<sup>2</sup>: given to the `AnOrganism` object
- method of recombination<sup>3</sup>: given to the `AnOrganism` object


<sup>1</sup> Only 'linear' is implemented currently.

<sup>2</sup> Only 'circular' is implemented currently.

<sup>3</sup> Only 'bitwise' is implemented currently.


## Schedule Settings

### Interval Schedule<sup>4</sup>
- response class lower bound: given to `IntervalSchedule` object
- response class upper bound: given to `IntervalSchedule` object
- interval mean: given to `IntervalSchedule` object
- interval function<sup>5</sup>: given to `IntervalSchedule` object
- mean of the fitness density function: given to `IntervalSchedule` object

<sup>4</sup> Only interval schedules are implemented currently.

<sup>5</sup> This takes a function from the equations.py file in the utils folder. I used this so that the intervals could be fixed, drawn from an exponential distribution, or generated with the Fleshler Hoffman method (the Fleshler Hoffman method is not implemented).

## Concurrent Schedules

The `ConcurrentSchedRunner` class can be used to run concurrent schedules. It takes the organism settings as a tuple, schedule settings for the left schedule as a tuple, and schedule settings for the right schedule as a tuple. However, it may be more flexible to modify this so that the arguments for building the organism schedules can be passed as a dictionary. The `.run()` method will run 1 generation. The `ConcurrentSchedRunner` object will also store the emissions, the reinforcers, and the responses for both alternatives in a dictionary.


