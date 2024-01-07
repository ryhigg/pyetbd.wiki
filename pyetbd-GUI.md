# pyetbd GUI Guide

## Launching the GUI
To launch the GUI, you can paste the following code into a file, save it as 'gui.py':
```python
from pyetbd.experiment_gui import ExperimentGUI

def main():
    gui = ExperimentGUI()
    gui.run()

if __name__ == '__main__':
    main()

```

Then run the python script and the GUI should appear. It may take a few moments, especially the first time you run it.

## Using the GUI
Once you run the command successfully, a window should appear on your computer. There will be two tabs at the top, an 'Experiment Builder' tab and an 'Experiment Runner' tab.

### Experiment Builder
On the top half of the left side of the window, you can see all of the experiment settings populated with default values. You can change these values based on the experiment you want to run. On the top half of the right side of the screen you can see all of the schedule settings populated with default values. Each time you click the 'Add Schedule' button under these settings, it will add the schedules to the current experiment shown at the bottom of the screen. Once you have added your desired schedules, you can then click the 'Add Experiment' button located under the experiment settings. This will add that experiment's file stub to the list of current experiments. You may add more than one experiment if you wish. Once you have created your experiments, you can then click the 'Save Experiments' button, which will generate a '.json' file named whatever you put in the 'File Name' field above the list of experiments; the default value is 'experiments'

>**Note:** To learn more about the settings, please refer to the [[pyetbd Settings Guide]].

### Experiment Runner
Once you have saved your experiments, you can click on the 'Experiment Runner' tab. Enter the name of your '.json' experiments file that you built and click the 'Run' button to run your experiment. The progress of the experiment will be shown in the terminal you used to run your Python script that created the GUI. The data output will also go in the same folder as your script.


