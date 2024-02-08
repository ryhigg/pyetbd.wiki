# Quick Start Guide for Users NOT Familiar with Python

>**Note**: This guide assumes that you have never used Python before and will walk you through the process of installing Python, installing pyetbd, and running an experiment. Feel free to skip any steps that you have already completed.

## Setting up Python
To get started with Python, you will need to install it and have an environment where you can write and run Python code. For this guide, I will recommend that you install Visual Studio Code (VS Code) and use it to write and run Python code. If you already have a preferred text editor or IDE, you can use that instead.

### Installing VS Code
To install VS code, go to the [VS Code website](https://code.visualstudio.com/) and click the download the version appropriate for your os (Mac, Windows, Linux). Once the download is complete, run the installer and follow the instructions. You can leave all of the default settings as they are.

Once VS code is installed, you will be prompted with some steps to set it up. Feel free to skip these steps for now.

### Installing Python
To install Python 3.11.5 (the recommended version), go to the [Python website page for version 3.11.5](https://www.python.org/downloads/release/python-3115/) and scroll down to the bottom of the page where you will see a section titled 'Files'. In this section, click the link for the installer appropriate for your os (Mac, Windows, Linux). Once the download is complete, run the installer and follow the instructions. You can leave all of the default settings as they are.

#### Checking your Python Installation
To check that Python was installed correctly, go back to VS code and at the top of your window or screen you should see a bar with the options:
- File
- Edit
- Selection
- View
- Go
- Run
- Terminal
- Help

>**Note:** You may have to hover the mouse over the top of the window or screen to see this bar. If you can't find it, you can also use a search engine to find instructions on how to open the terminal in VS code.

Click the 'Terminal' option and then click 'New Terminal'. A terminal window should open at the bottom of your screen. In the terminal window, type the following command and press enter:

If you are on Windows:
```
python --version
```

If you are on MacOS/Linux:
```
python3 --version
```

If Python was installed correctly, you should see the following output:

```
Python 3.11.5
```

If you see a different version number, you may have installed a different version of Python or you may have already had Python installed on your computer. If you have a different version of Python installed, you can try using that version, but it may not work. If you run into any issues, please try using Python 3.11.5 before reporting the issue. As of now, pyetbd is not compatible with Python 3.12.

If you see an error message, you may not have installed Python correctly. Please try reinstalling Python. It may also be possible that Python was installed correctly, but VS code is not recognizing it. If this is the case, you can try restarting VS code or your computer.

## Installing pyetbd
To install pyetbd, you will need to use the terminal. To open the terminal in VS code, click the 'Terminal' option at the top of your window or screen and then click 'New Terminal'. A terminal window should open at the bottom of your screen. In the terminal window, type the following command and press enter:

If you are on Windows:
```
pip install pyetbd
```

If you are on MacOS/Linux:
```
pip3 install pyetbd
```

This will install pyetbd and all of its dependencies. It may take a few minutes to complete.

### Checking your pyetbd Installation

To check that pyetbd was installed correctly, in the terminal window, type the following command and press enter:

Windows:
```
pip show pyetbd
```

MacOS/Linux:
```
pip3 show pyetbd
```

If pyetbd was installed correctly, you should see output similar to the following:

```
Name: pyetbd
Version: 0.2.1
Summary: McDowell's (2004) ETBD implemented in Python
Home-page: 
Author: Ryan Higginbotham
Author-email: ryanhigginbotham@ufl.edu
License: 
Location: /Path/to/your/pyetbd
Requires: numba, numpy, openpyxl, pandas
Required-by: 
```

If you see an error message, the installation may have failed. You can try reinstalling, and you can also try restarting VS code or your computer.

## Running an Experiment
It is recommended for users unfamiliar with Python to run experiments via the pyetbd GUI. This makes it easy to create experiments, however, it is less flexible.

To run the experiment via the GUI using VS code, you should first go to the 'File' option at the top of the screen or window and click 'Open Folder'. Then navigate to the folder where you want to save your experiment files and open the folder. Then go to the 'File' option again and click 'New File'. A prompt will appear asking you to enter a file name. Enter 'gui.py' and press enter. Then a window will open showing you your file explorer. Ensure that the file explorer is showing the folder where you want to save your experiment files. Then you can save your file and it should open in the editor window of VS code. In the editor window, paste the following code:

```python
from pyetbd.experiment_gui import ExperimentGUI

gui = ExperimentGUI()
gui.run()
```

Then go to the 'File' option again and click 'Save'. Now that your file is saved you can run it. To run the file, go to the 'Terminal' option at the top of the screen or window and click 'New Terminal'. A terminal window should open at the bottom of your screen. In the terminal window, type the following command and press enter:

If you are on Windows:
```
python gui.py
```

If you are on MacOS/Linux:
```
python3 gui.py
```

It may take a few moments for the GUI to appear. Once it appears, you can use it to create and run experiments. Please refer to the [[pyetbd GUI]] page for instructions on how to use the GUI.

## Data Output
The pyetbd will output a '.csv' file and a '.xlsx' file for each experiment. The '.csv' file contains the raw data from each generation, while the '.xlsx' file contains the experiment settings under the 'Settings' tab and the data grouped into 500 generation bins under the 'Data' tab.



