## Description

This module allows removing inefficient statements in the files. We use [pylint](https://pypi.org/project/pylint/) library to detect such kinds of statements. For example, in the code fragment:
```
a = input()
print
```
the statement `print` is an inefficient statement.

**Note**:  available only for Python language.


## Usage

You should use **remove_inefficient_statements** method from [inefficient_statements_removing.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/preprocessing/inefficient_statements_removing.py).

Argument                 | Description
---                      | ---
**path**                        |  path to a directory with files in a single language
**output_directory_prefix** |  the output directory name prefix. The default value is **remove_inefficient_statements**

An example of the root directory structure before usage:

- python
    - pies
      - ati_{activity tracker file id}\_{student file name}\_{hash prefix}.csv
      - ...
      - di_{code tracker file id}\_{student file name}\_{hash prefix}.csv
      - ...
