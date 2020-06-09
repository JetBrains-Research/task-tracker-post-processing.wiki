## Description

The module allows visualizing the participant's distribution. 

**Note**: Run _before_ [split the data](https://github.com/JetBrains-Research/codetracker-data/wiki/Data-preprocessing:-split-the-data) because the structure of the old file is used to count unique users.

## Usage

You should use **get_profile_statistics** method from [statistics_gathering.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/statistics_gathering/statistics_gathering.py) to get and save profiles statistics.

Argument | Description
---      | ---
**path** |  path of the files. You should use a folder for one language.

After that, you should use **plot_profile_statistics** method from [profile_statistics_plots.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/plots/profile_statistics_plots.py)to visualize it.

Argument        | Description
---             | ---
**file**        |  path of the file from the previous step.
**column**      |  type of distribution. Available values: `AGE` and `EXPERIENCE` from `STATISTICS_KEY` Enum class from [plots const file](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/plots/util/consts.py).
**plot_type**   |  chart type. Available values: `BAR` and `PIE` from `CHART_TYPE` Enum class from [plots const file](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/plots/util/consts.py).
**to_union_rare**|  allows to merge the rare values. The rare value means the frequency of the value is less than or equal to `STATISTICS_RARE_VALUE_THRESHOLD` from [consts.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/plots/util/consts.py). Default value for `STATISTICS_RARE_VALUE_THRESHOLD` is 2. Default value for **to_union_rare** is `False`.
**format**        |  allows to save the output into a file in different formats. The default value is `html` because the plots are interactive. Available values: `html` and `png`. Please use these values from [consts.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/util/consts.py)(the **EXTENSION** const).
**auto_open**     |  allows to open plots automatically. The default value is `False`.
**x_category_order**|  allows to choose the sort order for **X** axis. Available values are stored in `PLOTTY_CATEGORY_ORDER` from [consts.py](https://github.com/JetBrains-Research/codetracker-data/blob/master/src/main/plots/util/consts.py). The default value is `PLOTTY_CATEGORY_ORDER.TOTAL_ASCENDING`. More info about `category_order plottly parameter` see in [documentation](https://plotly.com/python/reference/#layout-xaxis-categoryorder).

An example of `BAR` chart type:

![An example of `BAR` chart type](https://github.com/JetBrains-Research/codetracker-data/wiki/images/participants_distribution_bar.gif)

An example of `PIE` chart type:

![An example of `PIE` chart type](https://github.com/JetBrains-Research/codetracker-data/wiki/images/participants_distribution_pie.gif)
