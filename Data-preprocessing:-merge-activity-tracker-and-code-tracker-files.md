## Description

We use [codetracker plugin](https://github.com/elena-lyulina/codetracker) and [activity tracker plugin](https://plugins.jetbrains.com/plugin/8126-activity-tracker) to gather the source data. When collecting data, students solve programming problems and we collect code snapshots and the actions they perform. The data also contains the information about the age, programming experience of the student (*student profile*) and the current task that the student is solving. At this stage, processing of the student profile - filling in the missing values ​​(if the student did not fill out the profile immediately), as well as merging data from the **codetracker plugin** and **activity tracker plugin**.

## Codetracker plugin

The **codetracker plugin** allows collecting the sequence of code snapshots, as well asking the user about their age and programming experience. *Codetracker* files can have any names and contain the following information:
- date of an action;
- timestamp of an action;
- name of the edited file;
- hash code of the edited file;
- the current code fragment;
- a current chosen task;
- student’s age. Available values: 1-100;
- student's programming experience. Available values:
  - LESS_THAN_HALF_YEAR;
  - FROM_HALF_TO_ONE_YEAR;
  - FROM_ONE_TO_TWO_YEARS;
  - FROM_TWO_TO_FOUR_YEARS;
  - FROM_FOUR_TO_SIX_YEARS;
  - MORE_THAN_SIX.

An example of the *codetracker* file:

TODO: ADD IMAGE



## Activity tracker plugin

The **activity tracker plugin** allows tracking and recording IDE user activity. 

Todo: add activities

An example of the *activity tracker* file:
TODO: ADD IMAGE


## Usage

Use **preprocess_data** method from [preprocessing.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/preprocessing/preprocessing.py).

Argument | Description
---      | ---
**path** |  path to the directory with files

The requirements for the root directory structure:
- Each folder should have the prefix **di** or **ati**. If the folder has **di** prefix, it means that it contains only _code-tracker_ files. If the folder has **ati** prefix, it means that it contains _activity-tracker_ and _code-tracker_ files.
- All files have to be in the .csv format.
- Activity tracker files should have the prefix **ide-events**.

Todo: add info about files hash prefixes

**Note:** If the current folder with the solutions of one student contains more than one **activity tracker** files, then this folder will be processed without the **activity tracker** files.

An example of the root directory structure before usage:
- collected_data
  - ati_{activity tracker file id}
    - ide-events_{hash prefix}.csv
    - {student file name}_{hash prefix}.csv
    - ...
  - di_{code tracker file id}
    - {student file name}_{hash prefix}.csv
    - …


An example of the root directory structure after usage:
- collected_data_{preprocessing_result}
  - ati_{activity tracker file id}
    - {student file name}_{hash prefix}.csv
    - ...
  - di_{code tracker file id}
    - {student file name}_{hash prefix}.csv
    - …

All **activity tracker** files have been deleted and information from them was transferred to the **code tracker** files to the new columns. We use the same timestamps to merge them.

Todo: add a gif: activity tracker file and code tracker file -> new code tracker file
