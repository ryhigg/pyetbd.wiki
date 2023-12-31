This page gives a brief explanation of why each dependency is included. Hopefully, this will allow future modifications to take advantage of these dependencies as well.

## Numpy

Numpy allows for working with arrays efficiently. It also makes sampling from distributions such as an exponential easy.


## Numba

Numba allows for the just-in-time compilation of the core components of the algorithm. This significantly speeds up the execution of the code. Based on my initial tests, compilation via Numba results in roughly 40x faster execution.


## Pandas

Pandas allows for efficient data export. The data from an experiment can be stored in a dictionary and output to .csv easily.

## Openpyxl

Openpyxl assists with data export. It is used for formatting the raw data into a .xlsx file that provides the experiment parameters in one tab and the data in another.