## Description

The module allows running the tests to calculate a rate the each task. You can find the available tasks in the [const file](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py) (the **TASK** const).

**Note:** If you would like to add a new task you should add a new item to the `TASK Enum class`. You also should add a new folder to the resources of the project. You should add a new folder with task name to [tasks_tests](https://github.com/JetBrains-Research/codetracker-data/tree/master/src/resources/tasks_tests) folder. The folder has to contain **in** and **out** files for the task tests. The value of the new `TASK` item should be the same with the name of the task tests folder. 

## Usage

You should use **run_tests** method from [tasks_tests_handler.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/splitting/tasks_tests_handler.py).

Argument | Description
---      | ---
**path** |  path of the files

An example of the main folder structure before usage:
- collected_data
  - ati_{activity tracker file id}
    - {student file name}_{hash prefix}.csv
    - ...
  - di_{code tracker file id}
    - {student file name}_{hash prefix}.csv
    - ...

An example of the main folder structure after usage:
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

**Note**: the available languages are:
- Java
- Python
- Kotlin
- C++

If the file has an unknown extension the language will be defined as _not defined language_
