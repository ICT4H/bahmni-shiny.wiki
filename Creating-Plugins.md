This guide will describe how to configure new plugins for diseases in the application.

#### Plugin Structure 
The plugin is a folder, ideally with the same name as disease. This folder will contain two files.
- config.json:- For now, we are just getting the name of the plugin from this file.
- dao.R:- This R file will need to have a function called `fetchData` which will take the MySQL and PSQL connections and return model data for that disease.

#### Steps to configure new plugin
- Gather the list of requirements to visualize.
- Figure out the list of variables which need to be fetched from the databases for these visualizations.
- The `fetchData` function in `dao.R` file needs to fetch these variables from DB and return a data-frame with these variables.
- The same data-frame will be shown in a table on the search tab for that plugin. On bar & charts tab same variables will be shown to choose as Factor1/Factor2 for visualization.

#### Notes:-
- The data-frame must contain a column named as `Visit Date`. This column is used while plotting a time-series.
- If a data-frame doesn't contain a column called `Gender`, the scatter plot visualization will not work since we always try to plot different colors of dots for different Gender.
- If the model includes variables for state & district, please make sure to name them as `State` & `District`.

#### Examples
You can find example plugins in [github](https://github.com/ICT4H/bahmni-shiny/tree/master/plugins). There are two plugins one for diabetes and one for hypertension. 

The hypertension plugin is based on below requirements:-
- Male and Female hypertensives over a period of time.
- Median Age of Hypertensives over a period of time.
- Patients by districts.
- Patients by states.
- Hypertensives in different BMI categories.
- The median cost of care per month for different care type(OPD/IPD).

Below are the variables from above requirements:-
- Gender
- Age
- District
- State
- BMI, BMI Category
- Cost, care-type.

###### Note:- The above example plugins are under development and might change over a period of time. This is just to give an idea of how you can go about creating a plugin.