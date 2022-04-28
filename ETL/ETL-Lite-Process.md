# Process

Working with ETL mainly involves setting up at least one database source and one mapping.

The ETL process is best demonstrated with an example.

## Requirement

Given there exists a table called patient with the following data.

Table: Patient

| Fieldid | first_name | last_name | age | phone_number | last_visit_time |
| --- | --- | --- | --- | --- | --- |
| 1 | John | Doe | 33 | +48 666 777 666 | 2017-08-17 13:00:05 |
| 2 | James | Smith | 12 |  | 2018-11-12 12:10:02|
| 3 | Ralph | Kowalski | 88 | 666777666 | |
| 4 | Don | Don | 31 | 900 900 900 | |
| 5 | Bob | Bob |  | +48 123 456 789 | |
| 6 | Alice | Malice |  | 0000000000 | 2019-02-03 14:18:15 |
| 7 | Victoria | Lure | 44 |  | 2017-08-17 19:22:58|
| 8 | Diana | Nowak | 109 | 12345678 | 1999-01-03 03:11:29 |
| 9 | Benny | Bill | 19 |  | |
| 10 | Linda | Lay | 72 | 666777666 | 1992-11-05 04:22:11 |

And a table: patient_address

| id | patient_id | street | city | state_province | country | zip_code |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 14th Street | New York | New York | USA | 81818 |
|2 | 1 | Konwaliowa | Gdynia | Pomorskie | Poland | 81651 |
| 3 | 2 | Dmowskiego | Gdańsk | Pomorskie | Poland | 80423 |
| 4 | 2 | Lelewela | Mlawa | Mazowieckie | Poland | 06500 |
| 5 | 4 | Długa | Wąchock | Świętokrzyskie | Poland | 27215 |
| 6 | 5 | Kings Cross | London | NULL | England | 12345 |
| 7 | 8 | NULL | Moscow | NULL | Russia | NULL |
| 8 | 9 | La Rambla | Barcelona | NULL | Spain | NULL |
| 9 | 9 | NULL | Madrid | NULL | Spain | NULL |

We can transform those tables to get the following data (Only the patients with age less than 100 that are referenced in both tables along with their zip codes).

| firstName | lastName | zipCode | Id | lastVisitDate | age |
| --- | --- | --- | --- | --- | --- |
| John | Doe | 81818 81651 | 1 | 2017-08-17 | 33 |
| James | Smith | 80423 06500 | 2 | 2018-11-12 | 12 |
| Don | Doe | 27215 | 4 |  | 31 |
| Benny | Bill |  | 9 | 19 |

## Solution

We’ll now use the ETL-Lite module to setup a mapping to perform this transformation and perform the load.

## Setup

In the Settings tab, click on Add Database and setup the source database to point to our OpenMRS database and click on Save to save the setting. Once saved, ensure that the test connectivity to the source database is successful by clicking on the Test button.

[[/uploads/etl6.1.png]]

## Extract

In the Mappings tab, click on Add ETL Mapping to create a new mapping.

[[/uploads/etl6.2.png]]

[[/uploads/etl6.3.png]]

Choose the source as the source created in the earlier step and provide the SQL in Query (Extract) to create the resulting table.

	SELECT
		p.id id,
		p.first_name firstName,
		p.last_name lastName,
		p.age,
		p.last_visit_time lastVisitTime,
		pa.zip_code zipCode
	FROM patient p
	JOIN patient_address pa ON p.id = pa.patient_id
	WHERE p.age < 100;
	
This SQL query chooses only patients with age less than 100 from the patient and patient_address table join.

The field Fetch Size is the parameter to retrieve the data in chunks and field Test Results Size is the maximum number of test results to be displayed on the interface. By default they are set with values 1000 and 10 respectively.

Click on Save to save the mapping. The ETL-Lite module should respond with a successful save message.

The Test button should now be visible. Since we have only the extract section filled-in, click on the Test button to run only the extraction query. The results should be displayed in-screen.

We are now ready to move to stage II of the ETL process, the Transform of this data.

## Transform

The Transform section accepts a velocity template. The Transform template provides two in-built velocity script variables for use in the template.

	$rows
	
The output of the extracted query is available in this variable as a array of maps.

	$outs
	
This array is initially empty. The output of transformation goes into this variable againas a array of objects

## The simplest transform

In the same mapping we just created, try making the transform template contain the following expression:

	$rows
	
Click on Save and click on the Test button. You will notice that there was no additional outputas a result of transformation.

Even with the transform template as:

	$outs
	
there is no visible additional output.

#### Attention

It’s important to realize that the output of the transformation step is not the output of the velocity template, but what gets added to the $outs array.

With the following transform template:

	#foreach ($row in $rows)
		$outs.add($row)
	#end
	
We finally see the output of both the extract and the transformation step!

Since we have done just a pass-through of the extracted data, wesee that the results of both the extract and the transform steps are the same at this point in time.

## Final transformation

	#set($patient_map = $util.newMap());
	#foreach( $row in $rows )
		#if ($patient_map.containsKey($row.id))
			#set($patient =$patient_map.get($row.id))
		#else
			#set($patient = $util.newMap());
			
			$patient.put("id", $row.id);
			$patient.put("firstName", $row.firstName);
			$patient.put("lastName", $row.lastName);
			$patient.put("age", $row.age);
			
			$patient.put('lastVisitDate', $util.formatDate($row.lastVisitTime, "YYYY-MM-dd"));
		#end
		
		#if (!$patient.containsKey("zipCodes"))
			$patient.put("zipCodes", "");
		#end
		
		#if ($row.zipCode)
			$patient.put("zipCodes", $patient.get("zipCodes").concat(" ").concat($row.zipCode));
		#end
		
			$patient_map.put($patient.id, $patient);
	#end

	$outs.addAll($patient_map.values());
	
This transformation creates a new map, goes through each row of the table input from SQL, and puts it’s values into created mapping.
We get the transformed output in the application

[[/uploads/etl6.4.png]]

## Load

The Load template is also velocity template driven and has access to both the extracted data as $rows as well as the transformed data $outs.

**Note:** Since both the Transform template and the Load template are both velocity templates, it’s possible to completely eliminate the Transform step and perform transformation directly in the Load step, thus making the ETL a two step process. The three seperate steps however provide greater clarity when designing a mapping.

Using any service beans injected in the Settings tab, we can load the transformed data into our system. Services are injected using the following syntax:

	userService:com.janssen.connectforlife.service.UserService,
	patientService:com.janssen.connectforlife.service.PatientService
	
Individual services are seperated using a , and the service variable name for use in the velocity template is seperated from the fully qualified class name using a : colon character.

A hypothetical Load template might however look like this:

	#if ($outs.size() > 0)
		#foreach ($out in $outs)
			$userService.load($out)
		#end
	#end
	
This load template loads all records from the transformation to application.

## Troubleshooting

1. **Data fails to import. What can I do to check what went wrong?**

	Sometimes there might be failures during data import to the OpenMRS. These failures will be logged into the table etl_error_logs along stacktrace of the exception and can be analysed. For this, the parameters sourceKey and sourceValue should be set in the Load template of the mapping. sourceKey would provide the key identifier for a record from the source and sourceValue would be the record value, which would help in identifying the failed records.
	
	For example, we can set sourceKey and sourceValue as below:

		#set ($sourceKey = "PatientId")
		#set ($sourceValue = $row.patientId)
	
	
	Here ‘PatientId’ is the column name, which is key identifier and ‘$row.patientId’ is the unique value for each record.
	