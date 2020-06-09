## Description

The module allows removing inefficient statements in the files. Use [pylint](https://pypi.org/project/pylint/) library to detect such kind of statements. For example, in the code fragment:
```
a = input()
print
```
the statement `print` is an inefficient statement.

**Note**: it is available only for Python language.


## Usage

You should use **remove_inefficient_statements** method from [inefficient_statements_removing.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/preprocessing/inefficient_statements_removing.py).

Argument                 | Description
---                      | ---
**path**                 |  path of the files. You should send a folder with files for one language
**result_folder_prefix** |  result folder name prefix. Default value is **remove_inefficient_statements**

An example of the main folder structure before usage:

- python
    - pies
      - ati_{activity tracker file id}_{student file name}_{hash prefix}.csv
      - ...
      - di_{code tracker file id}_{student file name}_{hash prefix}.csv
      - ...
