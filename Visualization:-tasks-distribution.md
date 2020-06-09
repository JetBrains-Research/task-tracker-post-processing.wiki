## Description

The module allows visualizing the task's distribution. 

**Note**: Run _after_ [split the data](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-split-the-data) because the structure of the old file is used to count unique users.

## Usage

You should use **plot_tasks_statistics** method from [tasks_statistics_plots.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/plots/tasks_statistics_plots.py) to plot tasks statistics.

Argument      | Description
---           | ---
**path**      |  path of the files.
**plot_name** |  allows choosing the filename. The default value is _task_distribution_plot_.
**format**    |  allows saving the output into different formats. The default value is `html` because the plots are interactive. Available values: `html` and `png`. Please use these values from [consts.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py)(the **EXTENSION** const).
**auto_open** |  allows to open plots automatically. The default value is `False`.

An example of a tasks distribution plot:

![An example of a tasks distribution plot](https://github.com/JetBrains-Research/codetracker-data/wiki/images/tasks_distribution.gif)

**Todo: add a new one with different languages**
