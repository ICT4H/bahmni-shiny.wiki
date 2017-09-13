### Startup
As soon as the application starts up you will land to the login page. We are using SQLite to store user details for the application.
 
On successful login, the application reads all the plugins from configured plugins folder. For every plugin folder, it will create a tab in the left side bar with the name of the plugin. For every tab on the right side, you will have 3 tabs Search, Bar & Charts, and Dashboard. 

### Search Tab
On search tab, you need to choose a date range for which you want to see the visualization. Clicking on the apply button will create a new connection with databases and fetch the data for given range. It will show the data in a table below the apply button.

### Bar & Charts Tab
On bar & charts tab,  you can choose the type of visualization with one or two factors. Right now there are 7 types of visualizations.

- Table View
- Bar Chart 
- Histogram
- Scatter Plot
- Map Plot
- Line Chart
- Box Plot

You can add a visualization to the dashboard as well. Next time you can just visit dashboard and view the same visualization for a different date range.

### Dashboard Tab
On Dashboard tab, you will see all the plots which have been added to the dashboard as collapse panels. You can expand a collapse panel, select a date range and view the plot for same factors. 

