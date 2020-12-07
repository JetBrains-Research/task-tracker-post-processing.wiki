## Requirements for the source data

1. The source data has to be in the .csv format.
2. _Activity-tracker files_ have a prefix **ide-events**. We use [activity-tracker plugin](https://plugins.jetbrains.com/plugin/8126-activity-tracker).
3. _TaskTracker files_ can have any names with a prefix of the key of the task, the data for which is collected in this file. 
We use [TaskTracker plugin](https://github.com/JetBrains-Research/task-tracker-plugin) at the same time with the activity tracker plugin.
4. Columns for the _activity-tracker files_ can be found in the [const file](https://github.com/JetBrains-Research/task-tracker-plugin/src/main/util/consts.py) (the **ACTIVITY_TRACKER_COLUMN** const).
5. Columns for the _task-tracker files_ can be found in the [const file](https://github.com/JetBrains-Research/task-tracker-plugin/src/main/util/consts.py) (the **TASK_TRACKER_COLUMN** const).

## Processing

The correct order for data preprocessing is:
1. Primary data processing. See [documentation](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/Data-processing:-primary-data-processing).
2. Merge activity-tracker and task-tracker files. See [documentation](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/Data-processing:-merge-activity-tracker-and-task-tracker-files).
3. Find tests results for the tasks. See [documentation](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/Data-processing:-find-tests-results-for-the-tasks).
4. Reorganize files structure. See [documentation](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/Data-processing:-reorganize-files-structure).
5. [Optional] Remove intermediate diffs. See [documentation](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/Data-processing:-remove-intermediate-diffs).
6. [Optional, only for Python language] Remove inefficient statements. See [documentation](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/Data-processing:-remove-inefficient-statements).
7. [Optional] Add _int experience_ column. See [documentation](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/Data-processing:-add-int-experience-column).

**Note:** you can use the actions independently, the data for the Nth step must have passed all the steps before it.

## Available languages

- [x] C++
- [x] Java
- [x] Kotlin
- [x] Python