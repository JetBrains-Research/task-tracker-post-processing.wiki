## Description

This module allows to split _codetracker files_ into tasks. You can find the available tasks in the [const file](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py) (the `TASK` Enum  class). You can visualize the [participant's distribution](https://github.com/JetBrains-Research/codetracker-data/wiki/Visualization:-participants-distribution) _before_ this step and to visualize the [tasks' distribution](https://github.com/JetBrains-Research/codetracker-data/wiki/Visualization:-tasks-distribution) _after_ this step.

**Note:** You can read the instruction on how you can add a new task on the [find tests results for the tasks](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-find-tests-results-for-the-tasks) page.

## Usage

Use **split_tasks_into_separate_files** method from [splitting.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/splitting/splitting.py).

Argument               | Description
---                    | ---
**path**               |  path to the directory with files
**output_directory_suffix** |  the output directory name suffix. The default value is **separated_tasks**


An example of the root input directory structure before usage:
- collected_data
  - cpp
    - ati_{activity tracker file id}
      - {student file name}_{hash prefix}.csv
      - ...
    - di_{codetracker file id}
      - {student file name}_{hash prefix}.csv
      - ...
  - python
    - ati_{activity tracker file id}
      - {student file name}_{hash prefix}.csv
      - ...
    - di_{codetracker file id}
      - {student file name}_{hash prefix}.csv
      - ...


An example of the main folder structure after usage:

- collected_data_{result_name_suffix}
  - cpp
    - pies
      - ati_{activity tracker file id}\_{student file name}\_{hash prefix}.csv
      - ...
      - di_{codetracker file id}\_{student file name}\_{hash prefix}.csv
      - ...
  - python
    - pies
      - ati_{activity tracker file id}\_{student file name}\_{hash prefix}.csv
      - ...
      - di_{codetracker file id}\_{student file name}\_{hash prefix}.csv
      - ...
