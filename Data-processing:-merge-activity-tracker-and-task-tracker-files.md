## Description

At this stage, merging data from the [TaskTracker plugin](https://github.com/elena-lyulina/task-tracker-plugin) and 
[activity tracker plugin](https://plugins.jetbrains.com/plugin/8126-activity-tracker) takes place.
Code snapshots that did not find activity tracker events are assigned empty values.

## Usage

Use **merge_ct_with_ati** method from [merging_ct_with_ati.py](https://github.com/JetBrains-Research/task-tracker-post-processing/blob/master/src/main/processing/merging_ct_with_ati.py).

Argument               | Description
---                    | ---
**path**               |  path to the directory with files
**to_filter_ati_data** |  to filter events in **activity tracker** data or not. Default value is `True`. the list of values that will be left in the **activity tracker** file can be found [here](https://github.com/JetBrains-Research/task-tracker-post-processing/blob/master/src/resources/activity_tracker_keys_info) (marked ✅).

All **activity tracker** files have been deleted and the information from them was transferred to the **codetracker** files into new columns. 
We use the matching timestamps to merge the data.
