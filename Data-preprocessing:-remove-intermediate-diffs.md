## Description

This module allows removing intermediate diffs in the files. This means deleting all intermediate code snapshots during the writing of a code fragment.

For example, if we have three consecutive snapshots:
- ...
- `prin`
- `print`
- `print(5)`
- …,

we would like to delete the first 2 fragments because these are not final states.

## Usage

Use **remove_intermediate_diffs** method from [intermediate_diffs_removing.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/preprocessing/intermediate_diffs_removing.py).

Argument                     | Description
---                                 | ---
**path**                        |  path to a directory with files in a single language
**output_directory_prefix** |  the output directory name prefix. The default value is **remove_intermediate_diffs**

An example of the root directory structure before usage:

- python
    - pies
      - ati_{activity tracker file id}\_{student file name}\_{hash prefix}.csv
      - ...
      - di_{code tracker file id}\_{student file name}\_{hash prefix}.csv
      - ...
