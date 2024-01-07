# Quick Start Guide for Users Familiar with Python

>**Note:** pyetbd is designed to be used with Python 3.11.5. It may work with other versions of Python, but it has not been tested with them. If you run into any issues, please try using Python 3.11.5 before reporting the issue. As of now, it is not compatible with Python 3.12.

## Installation
Activate the environment where you want to install pyetbd, then run one of the following commands in your terminal:

Windows:

```
pip install pyetbd
```

MacOS/Linux:

```
pip3 install pyetbd
```

## Usage

### Experiment Creation
The pyetbd accepts inputs from '.json' files. You can either write the file manually by referencing the [[pyetbd Settings Guide]] and [['.json' Format Example]], or use the [[pyetbd GUI]], which will write a '.json' file for you.

### Experiment Execution
To run an experiment, you can use a Python script like the following:

```python
from pyetbd.experiment_handler import ExperimentHandler

INPUT_FILE = 'path/to/input/file.json'
OUTPUT_PATH = 'path/to/output/folder'

def main():
    experiment_handler = ExperimentHandler(INPUT_FILE, OUTPUT_PATH)
    experiment_handler.giddyup()

if __name__ == '__main__':
    main()

```

Or you can use the [[pyetbd GUI]].

## Data Output
The pyetbd will output a '.csv' file and a '.xlsx' file for each experiment. The '.csv' file contains the raw data from each generation, while the '.xlsx' file contains the experiment settings under the 'params' tab and the data grouped into 500 generation bins under the 'data' tab.