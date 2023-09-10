# Dependency Explanation
This pages gives a brief explanation of why each dependecy is included. Hopefully, this will allow future modifications to take advantage of theses dependicies as well.

## Numpy

Numpy allows for working with arrays efficiently. It also makes sampling from distributions such as an exponential easy.


## Numba

Numba allows for just-in-time compilation of the core components of the algrorithm. This significanltly speeds up the execution of the code. Based on my initial tests, compliation via Numba results in roughly 40x faster execution.


## Pandas

Pandas allows for efficient data export. The data from an experiment can be stored in a dictionary and output to .csv easily.