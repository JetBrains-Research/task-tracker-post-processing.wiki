## Description

The module allows adding _int experience_ column in the files. It can be useful if you need to sort the experience values. _Int experience_ values can be found in the [const file](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py) (the **INT_EXPERIENCE** const).

## Usage

You should use **add_int_experience** method from [int_experience_adding.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/preprocessing/int_experience_adding.py).

Argument                 | Description
---                      | ---
**path**                 |  path of the files
**result_folder_prefix** |  result folder name prefix. Default value is **int_exp**

An example of the main folder structure before usage:

- python
    - pies
      - ati_{activity tracker file id}_{student file name}_{hash prefix}.csv
      - ...
      - di_{code tracker file id}_{student file name}_{hash prefix}.csv
      - ...
