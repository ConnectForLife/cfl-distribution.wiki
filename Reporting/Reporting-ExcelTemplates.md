# Reports and Excel Templates in OpenMRS

## Configuration in OpenMRS

The reporting administration can be found using the following path from the home page:
System Administration -> Advanced Administration -> Manage Report Definitions.

[[/uploads/Reports_Nav1.png]]

### Create dataset in OpenMRS

Go to data set definitions. You can use the datasets that already defined for you and continue on those tables for the reports or build a new one.
To create a new dataset, the best way is to create a SQL dataset and write the SQL that would retrieve the data that you want from the database. The database model and tables are similar to the standard OpenMRS model as well as the relationships between the tables. It is recommended to use MySQL workbence (or other database UI tool) to first explore and create your query there and then copy/paste the query in OpenMRS.

[[/uploads/Reports_Nav2.png]]

### Create report in OpenMRS

Go to report administration. Here you can edit or create new reports that use the defined datasets in OpenMRS. The report will use the output of the dataset as input and depending on the format you choose, will render it in that format. Choose Custom Report (Advanced)

[[/uploads/Reports_Nav3.png]]

Define the name of the report and a description

First select the dataset(s) you want to work on by adding a dataset of OpenMRS (like the one you created in "Configuration in OpenMRS")

[[/uploads/Reports_Nav4.png]]

Then choose format you need. If you just need an export of the dataset, you can choose csv or excel (default) and the report will generate the full dataset in that format. If this is enough, you can save the report and immedialy go the the second part "Configure reports UI". If you want to use excel template, go to the next step of this documentation

[[/uploads/Reports_Nav5.png]]


## Excel Templates

### Configuration in OpenMRS

If you selection Excel Template, you have more options to configure beside the name of the report.
You also need an excel file that will be used as template for the data and define how the data should be exported to that excel file

The Excel template line is where you need to put your excel. You can also download the current one by click on the name and it will download the current excel being used. If you want to upload a new one, press "change " and browse to your new excel file.

In repeating section you need to define where in the excel the data will be written to and which dataset needs to be used. Use the dataset name that you selected. In the picture below, the data will be written on sheet 2 of the excel starting from row 2 and use the "DoseEvolution" dataset.


[[/uploads/Reports_Nav6.png]]

[[/uploads/Reports_Nav7.png]]



### Configuration in Excel file

You need to define where OpenMRS needs to put the data from the query, you can do this in excel with referencing the specific OpenMRS dataset followed by the column name after a “.”. OpenMRS will start the output the values for that column on that cell. The references can be found in the data sheet of the excel template.

In the case below, the field "Report date", will be mapped to column A and will start from row 2. "Report date" is a field that exists in the dataset that you defined in OpenMRS

[[/uploads/Reports_Nav8.png]]

#### Dynamic Pivot tables and Charts

To make the pivot table and charts in your excel dynamic, we need to define the input range of the data to be used in tables and charts. To avoid blanks in the table or having to set the range fixed. We use a dynamic range based on a formula to create the input table. In the reports, this table is stored as “PivData” and can be viewed in the formula pane under defined names. PivData is defined as =OFFSET(Data!$A$1;0;0;COUNTA(Data!$I:$I);12).
It counts the number of rows in column I that are not empty and uses that to define the number of rows. It starts from A1 and selects the first 12 columns starting from A1 (the “12” in the formula) and goes the defined number of rows done based on the count.

[[/uploads/Reports_Nav9.png]]

#### Table Range in Pivot table

We use the table range in the pivot table to get the functionalities of the Pivot table for the visuals. This allows us to have a slicers and timelines. All the PivotTable and PivotCharts in the excel file use the same table range created by the formula so any changes will be available for all.

#### Slicers & TimeSlicers

Once we have the data we can add slicers and timelines. Slicers and Timelines can be added to PivotTables and PivotCharts. They will make it possible for the user to filter and defilter data in a user friendly way. After adding the slicer and timeline, you can do some formatting by selecting the slicer and go to the specific slicer pane.

[[/uploads/Reports_Nav10.png]]