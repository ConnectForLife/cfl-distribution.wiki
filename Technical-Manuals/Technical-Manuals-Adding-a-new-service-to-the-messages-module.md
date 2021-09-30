# Adding a new service to the messages module

## Overview

This manual describes how to create a new Service in the Messages module. These services represent communication programs, such as pill reminders, visit reminders, etc., and allow enrolling patients into them. Patients enrolled in these services will receive communication from CFL based on the service definition through channels such as IVR, SMS, or WhatsApp.

CFL allows great flexibility when creating these services. This is done through creating appropriate SQL queries that will represent the service - this can be done at runtime, without any need of modifying the code or redeploying the platform.

## Step by step instruction

### 1. Connect with the desired database

Since you are most likely using MySQL as the database, you need to connect with it through an administration tool. This can be the *mysql* command line tool, but a graphical management tool , such as [MySQL Workbench](https://www.mysql.com/products/workbench/) can be used. 

You need to connect with the *openmrs* database*.*

### 2. Prepare service template entry

Managed services are defined within the *messages_template* table. You can take a look at current entries in that table as examples. Use the script below to view only key values that will probably going to be set/changed:

```mysql
SELECT service_query, should_use_optimized_query, calendar_service_query, service_query_type, name FROM openmrs.messages_template; 
```
Columns to set with their descriptions

The following columns need to be set in the message template you are going to create:

- uuid - required by OpenMRS, UUID of the entry, unique, e.g. ***uuid()***
- creator - required by OpenMRS, id of the user that created this entry, e.g. ***1*** (admin)
- service_query - the query used for this template. Query construction will be described further in the document.
- should_use_optimized_query – whether the service query is optimized to be executed once to get data for all patients, or its regular query executed once for each patient. Details are described in the query construction section.
- calendar_service_query – the optional query to use when getting data to show on messages calendar view.
- service_query_type - type of the query, currently only ***‘SQL’*** is supported.
- date_created - required by OpenMRS, e.g.  ***‘2020-01-17 16:32:55’*** or ***now()*** 
- name - the name of the service, e.g. ***‘Visit reminder’***

Example query without optional columns:

```mysql
INSERT INTO openmrs.messages_template 
(uuid, service_query, service_query_type, date_created, name) 
VALUES ( uuid(), 'SELECT \'empty\' FROM dual WHERE false;', 'SQL', now(), Visit reminder'); 
```
Example query with optional columns:

```mysql
INSERT INTO openmrs.messages_template 
(uuid, service_query, should_use_optimized_query, calendar_service_query, service_query_type, date_created, name) 
VALUES ( uuid(), 'SELECT 'empty' FROM dual WHERE false;', 0, 'SELECT \'empty\' FROM dual WHERE false;', 'SQL', now(), 'Visit reminder' ); 
```

### 3. Prepare customizable fields for the service

After creating the template, you have to specify fields and assign them to the template. These fields will be set for each actor enrolled in the service and allow customizing the service behavior on a per-actor basis (actors are usually patients, but can also be persons related to them, e.g.: caregivers).

Use the script below to see existing rows as examples, retrieving only those values that you will have to set/change:

```mysql
SELECT name, mandatory, default_value, template_id, template_field_type 
FROM openmrs.messages_template_field; 
```

The columns to set with their descriptions

These columns need to be set for each template field we create:

- uuid - required by OpenMRS, UUID of the entry, unique, e.g. ***uuid()***
- creator - required by OpenMRS, id of the user that created this entry, e.g. ***1*** (admin)
- mandatory - tells us if this field is required, e.g. ***true***  
- default_value - the default value of the field, e.g. ***‘Call’***
- date_created - required by OpenMRS, e.g.  ***‘2020-01-17 16:32:55’*** or ***now()*** 
- name - the name of the field, e.g. ***‘Start of messages’** will be displayed on the Messages edit site; also, that name will be used in the service query as a parameter - in the parameter name, spaces will be replaced by underscores (‘_’)*
- template_id - the id the template, this should be the id of the template we created earlier
- template_field_type - the type of the field, e.g. ***‘START_OF_MESSAGES’***. It defines the type of input shown for this field on the Messages *edit site.* The list of possible types is below.

Available field types

These are the available field types that can be used by message template fields:

- SERVICE_TYPE - radio button: Call/SMS/Deactivate service 
- MESSAGING_FREQUENCY_DAILY_OR_WEEKLY_OR_MONTHLY - radio button Daily/Weekly/Monthly
- MESSAGING_FREQUENCY_WEEKLY_OR_MONTHLY radio button Weekly/Monthly
- DAY_OF_WEEK - checkbox multichoice Monday/Tuesday/Wednesday/Thursday/Friday/Saturday/Sunday
- DAY_OF_WEEK_SINGLE - radio button Monday/Tuesday/Wednesday/Thursday/Friday/Saturday/Sunday
- START_OF_MESSAGES - date picker
- END_OF_MESSAGES  radio button No end date/date picker/After X times
- CATEGORY_OF_MESSAGE - multichoice drop-down list of Health tip category

Example query:

```mysql
INSERT INTO openmrs.messages_template_field 
(name, mandatory, default_value, template_id, uuid, creator, date_created, template_field_type) 
VALUES('Start of messages', false, '2020-01-30', 34, uuid(), 1, now(), 'START_OF_MESSAGES'); 
```
Service query parameters

The next step is to write the service query itself - the logic behind the service. The query is responsible for returning messages that should be sent to a given actor in a given time period.

The query is executed by the system with a specific list of parameters set. At this stage, the difference between optimized and regular query (should_use_optimized_query column) comes to play.

Regular service query parameters

The regular service query will have the following parameter set during execution:

- :patientId - the id of the patient. When the service executes it happens in the context of a patient - the message is intended for this patient or someone related to them.
- :actorId - the actor id. The actor is the person that should physically receive the message. Often this will be the patient (so the value will be the same as for patientId), however in some cases this can be a caretaker for the patient. **Important:** Do not assume actorId will equal patientId. Actors have to have their entry in the person table, so this is the id of the person table.
- :startDateTime/:endDateTime - **required**, parameters come from calendar view/scheduler or from patient_template_field_value. The query should return only the messages that need to be delivered in this time range.
- :bestContactTime - this is the best contact time in a day for the given actor, and should be used as guidance when selecting the contact time.
- All parameters from messages_template_field_value created in the previous step 

Optimized service query parameters

The optimized service query will have the following parameter set during execution:

- :startDateTime/:endDateTime - **required**, parameters come from calendar view/scheduler or from patient_template_field_value. The query should return only the messages that need to be delivered in this time range.

The difference here is that the query is expected to return executions for all patients that should receive them – it will not be executed on a per patient basis.

### 4. Query construction

Regular service query construction

Now we can start construction of the service query - its purpose is to return message executions in the given context (patient, actor, date range, etc. - see parameter descriptions in the previous section).

Following example will show the creation of an Adherence report daily service.

1. Returned value 

The top level select has to return at least 4 parameters EXECUTION_DATE, MESSAGE_ID, CHANNEL_ID, STATUS_ID in that spelling. The query can return any number of parameters without specific order. 

EXECUTION_DATE is the date time at which the message should be sent to the recipient through the appropriate channel.

CHANNEL_ID is the channel through which this message should be delivered: SMS, Callflow or ‘Deactivate Service’ are options.

STATUS_ID for new message should be null.

The MESSAGE_ID is reserved for future use, and for now, it should always be equal to 1.

All values of the extra columns returned by the query will be available to use as-is in the call flow and SMS templates.

Example: 

```mysql
SELECT EXECUTION_DATE, 
        MESSAGE_ID, 
        CHANNEL_ID,  
        null AS STATUS_ID 
```

Note that the service can execute in two context:

- Scheduler
- Calendar

The scheduler context will come with a date range in the future, and the service is expected to return upcoming executions in that period. These executions will be saved in the database and then executed.

The calendar context is when a user looks at the messages for a given patient on the GUI. In that case, the date range can span over the future, past or both. The service should return past executions from the executions table instead of creating new ones – the reason being is that these message executions might have their fields such as status changed, for example (i.e. they were delivered to the recipient).

2. DATES_LIST_10_DAYS 

**1) What is it?**

It is a view with one column of DATE type in format yyyy-mm-dd, the column name is *selected_date*. To prepare predictions of future messages sent to patients we have to generate Dates from now to a future time. When choosing the dates for messages, we should select them from this view. This view is limited to 10 days in the future. 

There exists also a different view, a DATES_LIST, which contains 2000 days in the future. The usage of that view is discouraged because of the performance impact. 

**2) Operation:**

A) First of all, we have to filter all of the dates from the DATE_LIST view by dateStartTime and dateEndTime params. Example:

```mysql
SELECT * FROM DATES_LIST 
WHERE selected_date <= DATE(:endDateTime) 
AND selected_date >= DATE(:startDateTime) 
```


B) Then, we have to filter by the Day of week or Month. Example:


```mysql
AND (DAYOFMONTH(selected_date) < IF 
(:Frequency_of_the_message = 'Weekly' 
OR :Frequency_of_the_message = 'Daily', 32, 8)) 
AND :Week_day_of_delivering_message 
LIKE concat('%',DAYNAME(selected_date),'%') 
```

C) Next, we should merge the DATE with the best contact time. It should happen in the first sub-select. Example:

```sql
SELECT TIMESTAMP(selected_date, :bestContactTime) AS EXECUTION_DATE 
```

3. Set other parameters

If you need additional fields (for example for the call flow that will process the messages), now is the time to get them by joining tables. Example: 

```mysql
SELECT TIMESTAMP(selected_date, :bestContactTime ) AS EXECUTION_DATE, 
MESSAGE_ID, 
:Service_type AS CHANNEL_ID, 
visitTypeId, 
locationId, 
visit_dates AS dateStarted 
(...) 
JOIN ( 
    SELECT date_started AS visit_dates, 
    visit_type_id AS visitTypeId, 
    location_id AS locationId 
    FROM visit 
    WHERE patient_id = :patientId 
) dates_of_vist 
```

Remember that the alias you set in the service query will be the key in the parameter map sent to the call flow.**

4. Final limiting of prediction

You need to make sure that the data you return is in the range of startDateTime, endDateTime and there is no already scheduled message for the exact same time or later on the day, also you need to check if the service is not deactivated.  

You can also define SQL procedures to use in the query. The example below uses visit information to validate the execution time of the date.

Example: 

```mysql
WHERE EXECUTION_DATE <= :endDateTime 
AND EXECUTION_DATE >= :startDateTime 
AND EXECUTION_DATE > GET_PREDICTION_START_DATE_FOR_VISIT(:patientId, :actorId) 
AND CHANNEL_ID != 'Deactivate service' 
```

Below is the procedure definition, which should be defined independently of the service.

```mysql
DELIMITER $$ 
CREATE FUNCTION `GET_PREDICTION_START_DATE_FOR_VISIT`(patient_id long, actor_id long) RETURNS datetime 
BEGIN 
                    	DECLARE mssg_date DATETIME; 
                    	SET mssg_date = 
                        (SELECT EXECUTION_DATE FROM 
(SELECT mssg.msg_send_time AS EXECUTION_DATE, 1 AS MESSAGE_ID, 
                       mss.channel_type AS CHANNEL_ID, mss.status AS STATUS_ID 
                       FROM messages_scheduled_service mss 
                       JOIN messages_patient_template mpt on mpt.messages_patient_template_id = mss.patient_template_id 
                       JOIN messages_template mt on mt.messages_template_id = mpt.template_id 
                       JOIN messages_scheduled_service_group mssg on mssg.messages_scheduled_service_group_id = mss.group_id 
                       WHERE 
                       mt.name = 'Visit reminder' 
                       AND mpt.patient_id = patient_id 
                       AND mpt.actor_id = actor_id 
                       ORDER BY 1 DESC) 
                       a LIMIT 1); 
                    	RETURN if(mssg_date > NOW(), mssg_date, NOW()); 
            END 
$$ 
```

5. Get all already scheduled messages to print on the calendar view. 

Finally, we need to get all already scheduled messages to print them on the calendar view if necessary – for the case when this query gets executed in the calendar context, where the date range can cover past dates. In that case we get the information from the message executions already scheduled instead of doing any calculations. Example:

```mysql
UNION 
    SELECT 
        mssg.msg_send_time AS EXECUTION_DATE, 
        1 AS MESSAGE_ID, 
        mssg.channel_type AS CHANNEL_ID, 
        mss.status AS STATUS_ID 
    FROM 
        messages_scheduled_service mss 
    JOIN messages_patient_template mpt on 
        mpt.messages_patient_template_id = mss.patient_template_id 
    JOIN messages_template mt on 
        mt.messages_template_id = mpt.template_id 
    JOIN messages_scheduled_service_group mssg on 
        mssg.messages_scheduled_service_group_id = mss.group_id 
    WHERE 
        mt.name = 'Adherence report daily' 
        AND mpt.patient_id = :patientId 
        AND mpt.actor_id = :actorId 
        AND mssg.patient_id = :patientId 
        AND mssg.msg_send_time >= :startDateTime 
        AND mssg.msg_send_time <= :endDateTime 
    ORDER BY 
        1 desc; 
```

6. Let's put it all together

The complete regular service query for an Adherence report daily is below.

Your query in the end will have to a similar format. 

```mysql
SELECT 
    EXECUTION_DATE, 
    MESSAGE_ID, 
    CHANNEL_ID, 
    null AS STATUS_ID 
FROM 
    ( 
    SELECT 
        TIMESTAMP(selected_date, :bestContactTime) AS EXECUTION_DATE, 
        1 AS MESSAGE_ID, 
        :Service_type AS CHANNEL_ID 
    FROM 
        ( 
        SELECT 
            * 
        FROM 
            (SELECT * FROM DATES_LIST_10_DAYS) v 
        WHERE 
            selected_date <= DATE(:endDateTime) 
            AND selected_date >= DATE(:startDateTime) 
            AND :Week_day_of_delivering_message 
                                LIKE concat('%', DAYNAME(selected_date), '%')  
            ) dates  
        ) temp 
WHERE 
    EXECUTION_DATE > GET_PREDICTION_START_DATE_FOR_ADHERENCE_DAILY(:patientId, :actorId, :executionStartDateTime) 
    AND EXECUTION_DATE <= :endDateTime 
    AND EXECUTION_DATE >= :startDateTime 
    AND CHANNEL_ID != 'Deactivate service' 
UNION 
SELECT 
    mssg.msg_send_time AS EXECUTION_DATE, 
    1 AS MESSAGE_ID, 
    mssg.channel_type AS CHANNEL_ID, 
    mss.status AS STATUS_ID 
FROM 
    messages_scheduled_service mss 
JOIN messages_patient_template mpt on 
    mpt.messages_patient_template_id = mss.patient_template_id 
JOIN messages_template mt on 
    mt.messages_template_id = mpt.template_id 
JOIN messages_scheduled_service_group mssg on 
    mssg.messages_scheduled_service_group_id = mss.group_id 
WHERE 
    mt.name = 'Adherence report daily' 
    AND mpt.patient_id = :patientId 
    AND mpt.actor_id = :actorId 
    AND mssg.patient_id = :patientId 
    AND mssg.msg_send_time >= :startDateTime 
    AND mssg.msg_send_time <= :endDateTime 
ORDER BY 
    1 desc; 
```

This query content should replace the query content we inserted in **step 2 –** the ***service_query*** field of the entry in the **o*penmrs***.***messages_template** should be updated accordingly with the full query in string format.*
