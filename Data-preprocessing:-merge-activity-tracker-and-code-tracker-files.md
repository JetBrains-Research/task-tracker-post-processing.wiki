## Description

We use [code-tracker-plugin](https://github.com/elena-lyulina/codetracker) and [activity tracker plugin](https://plugins.jetbrains.com/plugin/8126-activity-tracker) to gather of the source data. 

## Code-tracker plugin

The **code-tracker plugin** allows collecting the sequence of code snapshots for the users including the student's age and program experience. *Code tracker* files can have any names and contain the following info:
- date of an action
- timestamp of an action
- name of the edited file
- hash code of the edited file
- a current code fragment
- a current chosen task
- student age. Available values: 1 - 100
- student program experience. Available values:
  - LESS_THAN_HALF_YEAR
  - FROM_ONE_TO_TWO_YEARS
  - FROM_TWO_TO_FOUR_YEARS
  - FROM_FOUR_TO_SIX_YEARS
  - MORE_THAN_SIX

An example of the *code tracker* file:
TODO: ADD IMAGE


## Activity tracker plugin

The **activity tracker plugin** allows tracking and recording IDE user activity. 

Todo: add activities

An example of the *activity tracker* file:
TODO: ADD IMAGE


## Usage

You should use **preprocess_data** method from [preprocessing.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/preprocessing/preprocessing.py).

Argument | Description
---      | ---
**path** |  path of the files

The requirements for the main folder structure:
- Each folder should have the prefix **di** or **ati**. If the folder has **di** prefix it means the folder contains only _code-tracker_ files. If the folder has **ati** prefix it means the folder contains _activity-tracker_ and _code-tracker_ files.
- All files have to be in the .csv format.
- Activity tracker files have the prefix **ide-events**.

Todo: add info about files hash prefixes

**Note:** if a folder contains more than 1 **activity-tracker file** the activities will not be used for the data from the folder.

An example of the main folder structure before usage:
- collected_data
  - ati_{activity tracker file id}
    - ide-events_{hash prefix}.csv
    - {student file name}_{hash prefix}.csv
    - ...
  - di_{code tracker file id}
    - {student file name}_{hash prefix}.csv
    - …


An example of the main folder structure after usage:
- collected_data
  - ati_{activity tracker file id}
    - {student file name}_{hash prefix}.csv
    - ...
  - di_{code tracker file id}
    - {student file name}_{hash prefix}.csv
    - ...
