## Description

The module allows removing intermediate diffs in the files. It means to delete all intermediate steps during creating a code snapshot.

For example, if we can 3 consecutive fragments:
- ...
- `prin`
- `print`
- `print(5)`
- ...

We would like to delete the first 2 fragments because these are not final states.

## Usage

You should use **remove_intermediate_diffs** method from [intermediate_diffs_removing.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/preprocessing/intermediate_diffs_removing.py).

Argument                     | Description
---                                 | ---
**path**                        |  path of the files. You should send a folder with files for one language
**result_folder_prefix** |  result folder name prefix. Default value is **remove_intermediate_diffs**

An example of the main folder structure before usage:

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
