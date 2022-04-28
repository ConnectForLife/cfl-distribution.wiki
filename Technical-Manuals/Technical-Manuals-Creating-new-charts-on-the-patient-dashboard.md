# Creating new charts on the patient dashboard – how to do it?

## Custom charts in the patient dashboard

Connect for Life allows implementers to include a custom chart widget in the patient dashboard – the view generated for each patient. This view is built from many different widgets, some coming from core OpenMRS, that show the user an overview of the given patient. A chart can be added to this dashboard, built from a custom underlying SQL query, which gives a lot of flexibility and virtually allows including any kind of data on this dashboard.

## The old approach

Our previous approach could only display one graph on the patient dashboard – an adherence graph that displayed information about patient responses whether a patient took medicine or not, took medicine but later than he was supposed to, etc. 

Data required to display this chart was retrieved from the *messages_actor_response* database table. All required query conditions were hardcoded in the Java code. If we wanted to extend this graph with new possibilities e.g., displaying number of days when patient did not respond to a call at all, we had to change the code. In the case we needed data from other tables than *messages_actor_response,* it caused even more changes. Moreover, adding anything to this chart would require us to change the code and test these changes. This approach was problematic and not generic at all, so a new approach was implemented. 

## The new approach

The new approach makes possible to use any SQL query that returns data in proper form and proper structure - a configuration app json file. 

## Chart types

There are two types of charts.

The first type is a bar chart without any grouping on the X-axis: 

[[/uploads/create-charts.1.png]]

The second type, is a bar chart that has data grouping on the X-axis:

[[/uploads/create-charts.2.png]]

## Adding a chart without data grouping

First, we need to add a new data set definition with the SQL query that will be used.

1. Go to *System Administration*

[[/uploads/create-charts.3.png]]

1. Select *Advanced Administration*

[[/uploads/create-charts.4.png]]

1. Select *Data Set Definitions* under *Manager Report Definitions*

[[/uploads/create-charts.5.png]]

1. Click the ‘+’ icon next to **SQL Dataset** to add a new data set definition 

[[/uploads/create-charts.6.png]]

1. Give the data set a name and description and click Submit

[[/uploads/create-charts.7.png]]

1. Enter SQL query in the form. You need to follow a few pointers when creating the query:
   1. The query must return integer values (most often these are count(\*) functions)
   1. Each select statement should be marked with an alias
   1. Patient id, actor id and person id are set automatically, they can be used via parameter names preceded by a colon e.g. :patientId, :actorId, :personId. Since this is a chart shown in the patient dashboard, using at least the patient ID is a must.
   1. You can use subqueries

An example query for returning the number of past and future patient visits:

```sql
select 
(select count(*) from visit where date_started > now() and patient_id = :patientId) as futureVisits, 
(select count(*) from visit where date_started < now() and patient_id = :patientId) as pastVisits; 
```
As we can see query returns integer values (from count(\*) functions) and each ‘select’ statement is marked with an alias. This query requires patient id for each particular patient so :patientId parameter has been used.

**Note:** In order to preview the query in these administration UI tools, you have to provide the pre-set parameters used 	in the query, such as :patientId.

The query can return for example:

[[/uploads/create-charts.8.png]]

The next step is to add a new app JSON file with the dashboard configuration. This app JSON will enable the chart on the dashboard UI.

1. Go to *System Administration*, same as before
1. Select *Manage Apps*

[[/uploads/create-charts.9.png]]

1. Select *Add App Definition*

[[/uploads/create-charts.10.png]]

1. Enter the JSON in the *Definition field.*

JSON to enter:

```json
{
   "id":"messages.graph1Test",
   "description":"Adds visit graph to patient dashboard",
   "extensions":[
      {
         "id":"messages.graph1Test.visitGraph",
         "order":6,
         "extensionPointId":"patientDashboard.secondColumnFragments",
         "extensionParams":{
            "provider":"messages",
            "fragment":"patientdashboard/graph",
            "fragmentConfig":{
               "icon":"icon-bar-chart",
               "label":"Visit Graph",
               "additionalTitle":"Number of past and future patient visits",
               "xAxisLabel":"Past/Future Visits",
               "yAxisLabel":"Number of visits",
               "colorRange":[
                 "#a34a3d",
                 "#10708e"
               ],
               "columnsInfo":{
                  "pastVisits":"Past Visits",
                  "futureVisits":"Future Visits"
               },
               "graphDataSetName":"Visit chart"
            }
         }
      }
   ]
}
```

The most important part of this file is ‘fragmentConfig’ part and its fields:

- "icon": "icon-bar-chart" -> icon that is displayed next to graph label (optional field)
- "label": "Visit Graph" -> header of the graph **(required field)**
- "additionalTitle": "Number of past and future patient visits" -> additional label displayed under the main label (optional field)
- "xAxisLabel": "Past/Future Visits" -> label that is displayed under the X axis (optional field)
- "yAxisLabel": "Number of visits" -> label that is displayed next to the Y axis (optional field)
- "colorRange": ["#a34a3d", "#10708e"] -> array of hex values of column colors, should be as many values as number of aliases in ‘columnsInfo’ section below, first value from ‘colorRange’ array matches first alias in ‘columnsInfo’, second color matches second alias etc. **(required field)**
- "columnsInfo": { "pastVisits":"Past Visits", "futureVisits": "Future Visits"} -> here is a map with aliases returned in the **sql query** we created earlier, with related labels which are displayed on graph **(required field)**. 
- "graphDataSetName":"Visit chart" -> the name of data set definition to use, the one we created earlier **(required field)**

After saving the new app, the chart will now be visible after entering a patient dashboard.

[[/uploads/create-charts.11.png]]

## Adding a grouped chart

The procedure for adding a grouped chart is exactly the same as for adding the non-grouped chart described in the previous section. The only two differences are the contents of the **SQL query** and the **JSON app definition.** Please follow the instructions from the previous section, but use the SQL and JSON provided below.

SQL for retrieving data in a grouped a form:

```sql
select  
    response as responseAlias,  
    week(answered_time,1) as weekNumber,  
    count(*) as numberOfResponses  
    from messages_actor_response  
    where question = 165874  
    and patient_id = :patientId 
    and actor_id = :actorId 
    and answered_time > (select now() - interval 1 month) 
    and answered_time < now() 
    group by weekNumber, responseAlias 
union select  
    'Not responded' as responseAlias, 
    week(date_created,1) as weekNumber,  
    count(*) as numberOfResponses  
    from     messages_scheduled_service  
    where patient_template_id = (select messages_patient_template_id from messages_patient_template where patient_id = :patientId and actor_id = :actorId 
    and template_id = (select messages_template_id from messages_template where name = "Adherence report daily"))  
    and service = "Adherence report daily" 
    and group_id not in  
    (select source_id from messages_actor_response where question = 165874 and actor_id = :actorId and patient_id = :patientId  
    and answered_time > (select now() - interval 1 month) 
        and answered_time < now())  
      group by weekNumber, responseAlias; 
```


When executed It will return for example: 

[[/uploads/create-charts.12.png]]

As we can see in this type of graph our query should return possible results (responseAlias column), number of particular results (numberOfResponses columns), and values by which data should be grouped (weekNumber column). It is important that the query will return these three columns – how they are retrieved by the query from the database is totally up to the implementer and their requirements.

The JSON app file for a grouped chart is similar to the one used for the ungrouped chart:

```json
{
    "id":"messages.graph2Test",
    "description":"Adds visit graph to patient dashboard",
    "extensions": [
     {
       "id": "messages.graph2Test.adherenceGraph",
       "order": 6,
       "extensionPointId": "patientDashboard.secondColumnFragments",
       "extensionParams": {
       "provider": "messages",
       "fragment": "patientdashboard/graph",
        "fragmentConfig": {
           "icon": "icon-bar-chart",
           "label": "Adherence Graph",
           "additionalTitle": "Patient adherence results",
           "xAxisLabel": "Week number",
           "yAxisLabel": "Number of responses",
           "colorRange": ["#a34a3d", "#10708e", "#eba45b"],
           "columnsInfo": {"165913":"Taken on Time","166007":"Not taken","Not responded":"Not Responded"},
           "graphDataSetName":"Adherence graph",
           "responseAlias":"responseAlias",
           "countResultAlias":"numberOfResponses",
           "groupByAlias":"weekNumber"
          }
        }
      }
    ]
}
```

The fields to pay attention to are:

- "columnsInfo": {"165913":"Taken on Time","166007":"Not taken","Not responded":"Not Responded"} - > here we have to include all possible results which we want to take into account when displaying graph
- "responseAlias":"responseAlias" -> here we have to set alias name which we used in SQL query for returning possible results (look on query above)
- "countResultAlias":"numberOfResponses" -> here we have to set alias name which we used in SQL query for returning number of results from possible results (look on query above)
- "groupByAlias":"weekNumber" -> here we have to set alias name which we used in SQL query for determine by which value we want to group returned results (look on query above)

The chart should then show up on the patient dashboard:



[[/uploads/create-charts.13.png]]
