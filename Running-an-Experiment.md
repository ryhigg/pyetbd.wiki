# Running an Experiment
There are two options for running an experiment. One is to write a '.json' file with the settings for your experiment and write a Python script to run the experiment, and the other is to use the built-in GUI (graphical user interface) to write a '.json' file with the settings for your experiment and running it via the GUI.

The first option provides more flexibility and is recommended for users with programming/Python experience. The second option requires minimal knowledge of Python and programming; it also has the added benefit of ensuring that there are no errors in the formatting of the experiment '.json' file.

# Instructions for running an experiment via the GUI method
Once you have [installed pyETBD](https://github.com/ryhigg/pyETBD/wiki/Installing-pyETBD), you will open the folder on your computer where you want the data files to be saved. You will then use a text editor (e.g., notepad, TextEdit, Visual Studio Code, etc.) to save a file into this folder; you can name it whatever you like as long as it ends in '.py'. For example, you might name it 'my_experiment.py'. Then you can copy the following text into the file:

```
from pyetbd.experiment_gui import ExperimentGUI

gui = ExperimentGUI()
gui.run()
```

Then save the file. Now you have a Python script that will open the GUI, but you still need to run it. Using Visual Studio Code is recommended for this step as it will make this process much easier. In order to do this without Visual Studio Code, you can open a terminal on your computer. Navigate to the directory containing your Python script and type the following command:

Mac/linux users:
```
python3 my_experiment.py
```

Windows users:
```
python my_experiment.py
```

Note: you will need to make sure you use whatever name you gave the file for this command. If you named your file 'experiment.py' the command would be:
```
python3 experiment.py
```

__Visual Studio Code instructions__

You can download Visual Studio Code here: https://code.visualstudio.com

- Launch Visual Studio Code
- In the top left, click 'File', then click 'Open Folder...'
- Navigate to the folder containing your Python script and open it
- Now at the top of the screen, click the 'Terminal' option, then click 'New Terminal'
- In the terminal, run the command above corresponding to your os and file name

## Using the GUI
Once you run the command successfully, a window should appear on your computer. There will be two tabs at the top, an 'Experiment Builder' tab and an 'Experiment Runner' tab.

### Experiment Builder
On the top half of the left side of the window, you can see all of the experiment settings populated with default values. You can change these values based on the experiment you want to run. On the top half of the right side of the screen you can see all of the schedule settings populated with default values. Each time you click the 'Add Schedule' button under these settings, it will add the schedules to the current experiment shown at the bottom of the screen. Once you have added your desired schedules, you can then click the 'Add Experiment' button located under the experiment settings. This will add that experiment's file stub to the list of current experiments. You may add more than one experiment if you wish. Once you have created your experiments, you can then click the "Save Experiments" button, which will generate a '.json' file named whatever you put in the 'File Name' field above the list of experiments; the default value is 'experiments'

### Experiment Runner
Once you have saved your experiments, you can click on the 'Experiment Runner' tab. Enter the name of your '.json' experiments file that you built and click the 'Run' button to run your experiment. The progress of the experiment will be shown in the terminal you used to run your Python script that created the GUI.

# Instructions for running an experiment via the script method
...

# Data Output
Once each experiment is done, it will save a .csv and .xlsx file named whatever you put in the File Stub field for that experiment. The .csv file contains the data for each generation, and the .xlsx file contains the experiment's settings in the 'params' tab and the data in the 'data' tab. The data here is grouped into 500 generation bins.



