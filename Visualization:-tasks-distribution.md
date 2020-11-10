## Description

This module allows to visualize the tasks' distribution. 

**Note**: Run _after_ [reorganize files structure](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-reorganize-files-structure).

## Usage

Use **plot_tasks_statistics** method from [tasks_statistics_plots.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/plots/tasks_statistics_plots.py) to plot tasks statistics.

Argument      | Description
---           | ---
**path**      |  path of directory with files
**plot_name** |  allows to choose the filename. The default value is _task_distribution_plot_.
**format**    |  allows to save the output into different formats. The default value is `html` because the plots are interactive. Available values: `html` and `png`. Please use these values from [consts.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py) (the **EXTENSION** Enum class).
**auto_open** |  allows to open the plots automatically. The default value is `False`.

An example of a tasks distribution plot:

![An example of a tasks distribution plot](https://github.com/JetBrains-Research/codetracker-data/wiki/resources/images/tasks_distribution.gif)

**Todo: add a new one with different languages**
