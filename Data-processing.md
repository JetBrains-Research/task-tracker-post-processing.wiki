## Requirements for the source data

1. The source data has to be in the .csv format.
2. Activity tracker files have a prefix **ide-events**. We use [activity tracker plugin](https://plugins.jetbrains.com/plugin/8126-activity-tracker).
3. Code tracker files can have any names. We use [code-tracker-plugin](https://github.com/elena-lyulina/codetracker) at 
the same time with the activity tracker plugin.
4. Columns for the activity-tracker files can be found in the [const file](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py) (the **CODE_TRACKER_COLUMN** const).
5. Columns for the code-tracker files can be found in the [const file](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py) (the **ACTIVITY_TRACKER_COLUMN** const).

## Preprocessing

The correct order for data preprocessing is:
1. Primary data processing. See [documentation](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-primary-data-processing).
2. Merge activity-tracker and code-tracker files. See [documentation](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-merge-activity-tracker-and-code-tracker-files).
3. Find tests results for the tasks. See [documentation](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-find-tests-results-for-the-tasks).
4. Reorganize files structure. See [documentation](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-reorganize-files-structure).
5. [Optional] Remove intermediate diffs. See [documentation](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-remove-intermediate-diffs).
6. [Optional, only for Python language] Remove inefficient statements. See [documentation](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-remove-inefficient-statements).
7. [Optional] Add _int experience_ column. See [documentation](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-add-int-experience-column).

**Note:** you can use the actions independently, the data for the Nth step must have passed all the steps before it.

## Available languages

- [x] C++
- [x] Java
- [x] Kotlin
- [x] Python