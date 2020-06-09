## Description

The module allows split files into tasks. You can find the available tasks in the [const file](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py) (the **TASK** const).

**Note:** You can read the instruction how you can add a new task on the [find tests results for the tasks](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-find-tests-results-for-the-tasks) page.

## Usage

You should use **split_tasks_into_separate_files** method from [splitting.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/splitting/splitting.py).

Argument               | Description
---                    | ---
**path**               |  path of the files
**result_name_suffix** |  result folder name suffix. Default value is **separated_tasks**


An example of the main folder structure before usage:
- collected_data
  - cpp
    - ati_{activity tracker file id}
      - {student file name}_{hash prefix}.csv
      - ...
    - di_{code tracker file id}
      - {student file name}_{hash prefix}.csv
      - ...
  - python
    - ati_{activity tracker file id}
      - {student file name}_{hash prefix}.csv
      - ...
    - di_{code tracker file id}
      - {student file name}_{hash prefix}.csv
      - ...


An example of the main folder structure after usage:

- collected_data
  - cpp
    - pies
      - ati_{activity tracker file id}_{student file name}_{hash prefix}.csv
      - ...
      - di_{code tracker file id}_{student file name}_{hash prefix}.csv
      - ...
  - python
    - pies
      - ati_{activity tracker file id}_{student file name}_{hash prefix}.csv
      - ...
      - di_{code tracker file id}_{student file name}_{hash prefix}.csv
      - ...


**Note**: the available languages are:
- Java
- Python
- Kotlin
- C++
