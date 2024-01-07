# pyetbd Settings Guide

## Experiment Settings

### File Stub
json key: "file_stub"

This is the name that will be given to the '.csv' and '.xlsx' data output files.

### Reps
json key: "reps"

This is the number of times the experiment will be repeated.

### Mut Rate
json key: "mut_rate"

This is each behavior's chance of undergoing mutation when the mutation rule is applied.

> **Note:** This should be a float between 0.0 and 1.0

### Gens
json key: "gens"

This is the number of generations that each schedule arrangement will run for.


### Pop Size
json key: "pop_size"

This is the number of behaviors in the artificial organism's population.

### Low Pheno
json key: "low_pheno"

This is the lower bound of the possible phenotypes in the artificial organism's population.

> **Example:** If the possible phenotypes range from 0 to 1023, then the "low_pheno" will be 0

### High Pheno
json key: "high_pheno"

This is the upper bound of the possible phenotypes in the artificial organism's population; however, to remain consistent with Python's 'range()' function, this value is not actually included in the range.

> **Example:** If the possible phenotypes range from 0 to 1023, then the "high_pheno" will be 1024

### Fdf Type
json key: "fdf_type"

This is the form of the fitness density function (FDF) used in the selection rule.

> **Note:** Currently, only "linear" is implemented

### Fitness Landscape
json key: "fitness_landscape"

This is related to how fitness values are calculated. 

> **Note:** Currently only "circular" is implemented. In a "circular" fitness landscape, if the phenotypes range from 0 to 1023, then 1 and 1023 are both 1 unit from 0.

### Recombination Method
json key: "recombination_method"

This is related to how the parents are recombined to form new child behaviors in the recombination rule.

>**Note:** Currently only "bitwise" is implemented. In this type of recombination, the child will get its nth bit from one of the parents, and there is a 50% chance it receives the nth bit from the mother and a 50% chance it receives it from the father.

### Reinitialize Population
json key: "reinitialize_population"

This is either true or false and says whether the artificial organism's population will be cleared and reinitialized with a random population at the beginning of each new schedule arrangement.

## Schedule Settings
> **Note:** Schedules are provided as a list of dictionaries. The 0th dictionary in the list will be the settings for the 1st alternative and the 1st dictionary in the list will be the settings for the 2nd alternative. See the [['.json' Format Example]]. You could have only one alternative, or as many as you want, by changing the number of dictionaries in the list; however, the GUI only supports 2 alternatives, though it can still support single schedules, as you will see below.

### Alt1 Mean(Interval/Ratio)
json key: "mean"

This is the mean interval or ratio for the schedule depending on whether it is an interval or ratio schedule.

### Alt2 Mean(Interval/Ratio)
json key: "mean"

This is the mean interval or ratio for the schedule depending on whether it is an interval or ratio schedule.


