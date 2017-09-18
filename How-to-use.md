This guide will explain how to use the application. Before coming here please have a look on [How it works](https://github.com/ICT4H/bahmni-shiny/wiki/How-It-works), which will give an idea about a basic flow of the application.

### Search Tab Usage:-
This tab is mostly used for fetching the data for visualization. You can give a date range or fetch all the data applicable for the plugin. On successful fetch, it will show the data in a [datatable](https://rstudio.github.io/DT/) below apply button. This data can be downloaded in CSV by clicking on the download button below the data-table.

#### Adding a derived column:-
For few visualization, you will need to add a derived column which is based on one or two other columns, e.g:- Visualizations based on Age Group. Here is how can you add a derived column.

For the first time, you need to define the derived column.
- Expand `Add Column` panel in search tab.
- Go to the `New Column Definition` tab. Give the new column a name. Check the `Using Two Variables` checkbox if it uses two variables.
- Add categories for different ranges. For every category give a name and variables to use and ranges for that category.
- Click on add category. It will show the added category in a table.
- Once done with all categories, click on save column definition. It will be stored in a json file which you can use later.

Once you have defined the derived column, you can view and apply on `Saved Column Definitions` tab.

### Bar & Chart Tab Usage:-
On this tab, you can plot all the visualizations with the data fetched at search tab. Below are the types of visualization available.

#### Table View:-
This shows a tabular view with the selected factors from the fetched data. You can download this data as CSV file by clicking on the download button.

#### Line Chart/Bar Chart:-
These charts are used to visualize the number of patients over a period of time using one or two factors and given interval. 
- The X axis will be time series and Y axis will be the number of patients.
- If only one factor is selected it will show lines/bars for each category in that factor of different color.
- If selected two factors, it will create horizontal grids for every category of the second factor and show the lines/bars for every category of the first factor.
- You can choose a time interval for time-series.
- If the proportional checkbox is checked, the lines/bars will be created according to the percentage and not the numbers.
- If you want to hide a particular line/bar, click on that category in legend section, that line/bar will be hidden. Clicking again will show that line/bar again.
- If you want to show only a particular line/bar, double click on that category in legend section, all other lines/bars will be hidden. Double clicking again will show all the lines/bars again. 
- For Line chart, there are standard functions which can be used to draw another line which will represent the `average`, `sum`, `standard deviation`, and `median` of the values.

#### Histogram:-
This will be the number of people for a range of selected continuous factor, e.g - `Age`. It can work with one or two factors.
- The X axis will be ranges of select factor 1 and Y axis will be the number of patients.
- Factor1 needs to be a continuous value, e.g.:- Age, Amount, Systolic Value.
- When selected only one factor it will create ranges for the values and show bars with the height being the number of patients for that range.
- When selected factor two it will create categories for the second factors create a legend and the bars will multiple colors according to the number of patients in that category for that range.
- You can change the width for range using the slider.
- The `Proportional` and `Time Interval` options are not used for this visualization.

#### Box Plot:- 
This plot is used to see the visualization of median values for continuous variables like `Age`, `Cost`, `Systolic Value` etc.
- The X axis will be time series and Y axis will be the selected Factor1.
- If selected second factors it will create one box for each category of the second factor with a different color.

#### Map Plot:-
Map plot is used to see the number of patients from different states/districts over a google map. It will show a small circle with the number of patients from that location. Clicking on the circle will show the name of the place. The `Factor2`, `Time Interval`, and `Proportional` are not used in this visualization.

#### Scatter Plot:-
This will be used to visualize two continuous variables over X & Y axis. We will always use Gender to color dots in two different colors.

On bar & charts tab for any visualization, you can add that to the dashboard by giving a unique title for that visualization. 

### Dashboard Tab:- 
On the dashboard tab, you will see all the visualizations added to the dashboard of that plugin. For every visualization, you will see a collapse panel with the given title for the visualization. Expanding that collapse panel will show a date range and `Apply` button to fetch the data for the visualization. You can provide a date range and see the visualization for available data after clicking on `Apply` button.

You can remove a visualization from the dashboard by clicking on `Remove from Dashboard`.

#### Note:-
While adding a visualization to the dashboard, please make sure to give it a unique title. If there is an existing visualization, it will be replaced with the current one. To avoid duplication of visualization names you can have title in below format

 `<Factor1> <Factor2 if Present> <Prapotioanl if applicable> <Chart Type> over <Time Interval>.`

E.g., If you are viewing a bar chart for Gender in different states over quarters, you can name it `Gender State Bar Chart Over Quarters`. 