# Advanced ETL

This section will explore more advanced features of the ETL-Lite module.

## Velocity Template for Extract

Though it might not seem so, the extract query also supports velocity template syntax.

There are two ways to invoke the ETL process.

### Event Driven On Demand Execution

Sometimes an application is required to import a single record from an external system on demand in real time. For these cases, the application can send a event using the event relay system with any parameters as required (say a user ID).

The Extract query can access these parameters as part of it’s provided $params script variable. It then has the flexibility to actual perform two different queries:

	#if ($params.userId)
		select * from users where userid = :userId
	#else
		select * from users
	#end
	
The on-demand execution will run the first query where a single user’s record is extracted, transformed and then loaded into the system. If the $params variable is not present as would be the case for a scheduled execution, then the second query would be used.

**Note:** The individual params are also available as BIND variables to the SQL. This is provided as a security feature as otherwise the user would be forced to use a query like:

	select * from users where userid = '$params.userId'
	
Note that this is highly prone to SQL injection attacks. Using BIND variables also improves performance, as the same query can be prepared by the database to be re-used for different values.

### Scheduled execution

Each mapping also comes with a configurable CRON expression to run the mapping periodically. At the scheduled time, the entire ETL process of that mapping will be executed.

[[/uploads/etl7.1.png]]

For this to be really effective, typically you would need one of two conditions to be fulfilled.

The Extract query is intelligent to pick only the new data in the source system depending on say the current time. This is typically done by using a where clause filter in the Extract query.

The Load template is intelligent enough to know when to insert or update data into the system, if a intelligent Extract is not possible.

### Multiple mappings

Sometimes on-demand execution requires executing multiple mappings in order. The first mapping might load a user master record. The subsequent mappings might load entities related to the user record, which otherwise cannot be loaded without a user master record.

This can be achieved by passing a string of mappings to execute to the OpenMRS event and the ETL-Lite module will execute them in order.

### Import Failure Logging in ETL

Sometimes there might be failures during data import from different sources to the OpenMRS. These failures will be logged into the table etl_error_logs along stacktrace of the exception and can be analysed. For this, the parameters sourceKey and sourceValue should be set in the Load template of the mapping. sourceKey would provide the key identifier for a record from the source and sourceValue would be the record value, which would help in identifying the failed records.

For example, we can set sourceKey and sourceValue as below:

	#set ($sourceKey = "PatientId")
	#set ($sourceValue = $row.patientId)
	
Here ‘PatientId’ is the column name, which is key identifier and ‘$row.patientId’ is the unique value for each record.
