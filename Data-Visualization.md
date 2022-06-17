# Data Visualization

## Table of contents
* [Uuid of the report](#uuid-of-the-report)
* [Create Global Properties](#create-global-properties)
* [Add Data Visualization links to Metadata Apps configuration](#add-data-visualization-links-to-metadata-apps-configuration)
* [Manage Data Visualization Configuration](#manage-data-visualization-configuration)
* [An example of a line chart configuration](#an-example-of-a-line-chart-configuration)
* [An example of a bar chart configuration](#an-example-of-a-bar-chart-configuration)
* [Manage Data Visualization](#manage-data-visualization)
* [An example of data visualization in a line chart](#an-example-of-data-visualization-in-a-line-chart)
* [An example of data visualization in a bar chart](#an-example-of-data-visualization-in-a-bar-chart)

## Uuid of the report
To configure the report for data visualization, you need to know the report's uuid.

1. From Home page enter System Administration.
[[/uploads/System_Administration.png]]

2. Then enter Advanced Administration.
[[/uploads/Advanced_Administration.png]]

3. Find Manage Report Definitions section and go to Report Administration.
[[/uploads/Report_Administration.png]]

4. Select the previously created report and click the edit icon.
[[/uploads/Edit_Report_Administration.png]]

5. The report's uuid will be in the url.

## Create Global Property
Create global property named cflui.reportsForDataVisualizationConfiguration.uuid.list that contain the report uuids that you want to configure for data visualization.

1. From Home page enter System Administration.
[[/uploads/System_Administration.png]]

2. Then enter Manage Global Properties.
[[/uploads/Manage_Global_Properties.png]]

3. Search for cflui.reportsForDataVisualizationConfiguration.uuid.list if such global property already exists. If such global property exist, edit it be clicking on the pencil icon. If it doesn't exist, click the Add New Global Property button at the top of the page
4. The global property name should be exactly cflui.reportsForDataVisualizationConfiguration.uuid.list.
5. The description is optional.
6. Value should contain the report uuids.
[[/uploads/Add_New_Global_Property_reportsForDataVisualizationConfiguration.png]]

7. Click Save button.
 
## Add Data Visualization links to Metadata Apps configuration
Links to data visualization and data visualization configuration should be on the Configure Metadata page in the CFL section.

1. From Home page enter System Administration.
[[/uploads/System_Administration.png]]

2. Then enter Manage Apps.

[[/uploads/Manage_Apps.png]]

3. Find cflui.configureMetadataApps and edit it by clicking pencil icon.

[[/uploads/Configure_Metadata_Apps.png]]

4.Inside "extentions" add two links:
* First for manage data visualization configuration,

    {
        "id": "cflUi.dataVisualizationConfiguration",
        "extensionPointId": "org.openmrs.module.adminui.adminLinks",
        "type": "link",
        "label": "Manage Data Visualization Configuration",
        "url": "owa/cfl-ui/index.html#/data-visualization-configuration",
        "extensionParams": {
            "group": "cflUi.adminGroup"
        }
    }

* Second for manage data visualization page.

    {
        "id": "cflUi.dataVisualization",
        "extensionPointId": "org.openmrs.module.adminui.adminLinks",
        "type": "link",
        "label": "Manage Data Visualization",
        "url": "owa/cfl-ui/index.html#/data-visualization",
        "extensionParams": {
            "group": "cflUi.adminGroup"
        }
    }
[[/uploads/Edit_App_Definition_for_Data_Visualization.png]]

5. Click Save button.
 
## Manage Data Visualization Configuration
Manage Data Visualization Configuration page is use to configure selected reports. It is not necessary to configure all of the provided reports in global property cflui.reportsForDataVisualizationConfiguration.uuid.list but at least one report should be properly configured to be able to see the result on the Manage Data Visualization page.

1. From Home page enter Configure Metadata.
[[/uploads/Configure_Metadata.png]]

2. Then enter Manage Data Visualization Configuration in CFL section.
[[/uploads/Configure_Metadata_CFL_Section.png]]

3. First, select the report you want to configure.
[[/uploads/Select_Report_Data_Visualization_Configuration.png]]
4. Click the expand button to see details.
5. Chart title is pre-filled by default and is the same as report name. It is possible to change it.
6. Chart type selectable from Bar or Line Chart.
7. X-Axis, Y-Axis, Legend selects with options corresponding to the name of columns in the database for a given report.
8. Chart description, pre-filled by default if provided on the Home -> System Administration -> Advanced Administration -> Manage Report Definitions -> Report Administration page, the ability to change to another, the only optional field that may be empty.
9. Inputs with margins and colors, pre-filled with the possibility of changing.
10. The add new report button creates a new, empty section for the next report to select and configure.
11. Blank or incomplete report cannot be saved.
12. The return button takes you to the previous page without saving your configuration.
13. The save button saves the configuration if all fields except the description are filled, otherwise an error message appears, and empty fields are highlighted.

## An example of a line chart configuration
[[/uploads/Line_Chart_Configuration_Example.png]]

## An example of a bar chart configuration
[[/uploads/Bar_Chart_Configuration_Example.png]]

## Manage Data Visualization
The Manage Data Visualization page maps the configuration of your reports from Manage Data Visualization Configuration page. If a report has been configured incorrectly, the page may either display the wrong chart or display no chart.

1. From Home page enter Configure Metadata.
[[/uploads/Configure_Metadata.png]]

2. Then enter Manage Data Visualization in CFL section.
[[/uploads/Configure_Metadata_CFL_Section.png]]

3. Each tab corresponds to the chart that has been configured.
4. Each chart has:
* Title in the middle of the page,
* The legend on the right, where you can filter the data,
* X and Y scale,
* Description, if provided.
5. A bar chart:
* Filter on the x scale, there is a selection for this with options at the top of the page,
* The sum of the data is displayed above each bar.
6. The line chart has a table summarizing the data from the chart.
[[/uploads/LIne_Chart_Matrix_Table.png]]
7. The chart should show data related to the selected filters, unless the selected filters are mutually exclusive (no data) then the graph shows all data as when first loaded.
8. The return button takes you to the previous page.
9. The download csv button allows you to download a csv file with the data that is mapped on the chart with active filters.

## An example of data visualization in a line chart
[[/uploads/Line_Chart_Visualization.png]]

## An example of data visualization in a bar chart
[[/uploads/Bar_Chart_Visualization.png]]