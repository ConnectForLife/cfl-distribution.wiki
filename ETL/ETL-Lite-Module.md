# ETL Lite Module

The ETL Lite Module is used to extract data from relational databases, transform it using Velocity templates, and then load it into an OpenMRS system using the application provided  Spring services.

This manual is organized into the following sections.

* [[Pre-requisites|ETL-Lite-PreRequisites]]
	* Structured Query Language (SQL)
	* Velocity Templates
	* Cron Syntax
* [[Architecture|ETL-Lite-Architecture]]
* [[Access Rights|ETL-Lite-Access-Rights]]
* [[Interface|ETL-Lite-Interface]]
	* Settings
	* Mappings
* [[ETL Process|ETL-Lite-Process]]
	* Requirement
	* Transformations Identified
	* Solution
	* Setup
	* Extract
	* Transform
		* The Simplest Transform
		* Name Transformation
		* Other Transformation
		* Verification
	* Load 
* [[Advanced ETL|ETL-Lite-Advanced-ETL]]
	* Velocity Template for Extract
		* Event Driven On Demand Execution
		* Scheduled Execution
	* Multiple Mappings
	* Import Failure Logging in ETL
* [[Reference|ETL-Lite-Reference]]
	* List of variables available in Velocity Templates
	* List of helpers in $util
	* Event to Invoke ETL Mapping
