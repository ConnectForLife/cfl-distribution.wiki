# Managing countries

## Managing countries

To go to the manage countries, navigate to "System Administration", then to "Advanced Administration". Under "CFL Module", you find the manage countries page.

[[/uploads/adminmanagecountries1_1.png]]

### Adding a new country

There are two ways to add a country:
1. Manually using the user interface
2. Upload file with countries

#### Manually creating country using interface

To add a new country, you need to click the "Add New Country" button.

[[/uploads/adminmanagecountries1_2b.png]]

On this page, in the "Country name" section, country name needs to be filled in. In the "Country code" section, a country codee can be filled in. You also have the option to add clusters (e.g. state, regions, provinces) to the location. You have to seperate them by a comma if you add multiple clusters to one country.

[[/uploads/adminmanagecountries1_3.png]]

#### Upload file with countries

Only .txt or .csv are accepted file for uploading. 
No duplicates will be created, if a country already exists the values of the file will overwrite the current country with the corresponding clusters.
Each country and related code and cluster must be separated by a colon (US: Texas). Cluster must be separated by a comma.
Definition of each country must be in separate line (without any delimiter)
Example:
US: Alabama, Texas, Nevada
India: Asam, Goa, Kerala

In the example, two countries will be created if they don't exist already (US and India) with their respective country code. The clusters will be added to the countries and if the country already existed, overwrite the clusters.


[[/uploads/adminmanagecountries1_4.png]]

### Edit an existing country

To edit an existing country, you need to click the "Edit" button next to the country you want to edit.

[[/uploads/adminmanagecountries1_2b.png]]

On this page, in the "Country name" section, country name can be changed and in the "Country code" section, country code can be changed. You also have option to add or change the clusters (e.g. state, regions, provinces) to the location. You have to seperate them by a comma if you add multiple clusters to one country. 

When you press the "Save" button, the old record will be changed to the new data that has been entered. 

[[/uploads/adminmanagecountries1_5.png]]

Removed clusters will be set to "retired". You can also edit the country when you click on the countries name and then at the top navigation bar "edit".

[[/uploads/adminmanagecountries1_6.png]]

This edit page has much more options for editting and allows you to delete the country if necessary. You can also set different names for the country depending on the language.

[[/uploads/adminmanagecountries1_7.png]]


