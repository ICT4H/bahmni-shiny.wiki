This guide will explain how to use the application. Before coming here please have a look on [How it works](https://github.com/ICT4H/bahmni-shiny/wiki/How-It-works), which will give an idea about a basic flow of the application.

### Search Tab Usage:-
This tab is mostly used for fetching the data for visualization. You can give a date range or fetch all the data applicable for the plugin. On successful fetch, it will show the data in a [datatable](https://rstudio.github.io/DT/) below apply button. This data can be downloaded in CSV by clicking on the download button below the data-table.

### Bar & Chart Tab Usage:-
On this tab, you can plot all the visualizations with the data fetched at search tab. Below are the type of visualizations available.

#### Line Chart:-
This chart is used to visualize the number of patients over a period of time using one or two factors and given interval. 
- If only one factor is selected it will show lines for all possible categories of different color.
- If selected two factors, it will create horizontal grids for every category of the second factor and show the lines for every category of the first factor.
- You can choose a time interval for time-series.
- If the proportional checkbox is checked, the lines will be created according to the percentage and not the numbers.
- There are list of standard functions which can be used to draw another line which will represent the `average`, `sum`, `standard deviation`, 