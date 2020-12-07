## Description

This module allows to visualize how the score of the solution was changed. 
We consider only correct code snapshots (the score is not -1)

**Note**: Run _after_ [find tests results for the tasks](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/Data-processing:-find-tests-results-for-the-tasks).

## Usage

Use **plot_scoring_solutions** method from [scoring_solutions_plots.py](https://github.com/JetBrains-Research/task-tracker-post-processing/blob/master/src/main/plots/scoring_solutions_plots.py).

Argument | Description
---      | ---
**tt_file_path** |  path to a code tracker file

**TODO**: change images?

Some examples of charts:

<details><summary>First example</summary>
<p>

![First example](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/resources/images/scoring_1.png)

</p>
</details>


<details><summary>Second example</summary>
<p>

![First example](https://github.com/JetBrains-Research/task-tracker-post-processing/wiki/resources/images/scoring_2.png)

</p>
</details>
