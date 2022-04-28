# Interface

To access ETL module user should be logged as an admin and click “ETL Lite” button on system administration page:

[[/uploads/etl5.1.png]]

The ETL-Lite interface consists of two tabs, a Settings tab, where an administrator can create databases as well as configure services and a Mappings tab used to configure the actual ETL process.

[[/uploads/etl5.2.png]]

## Settings

The Settings tab is used to configure services as well as create databases.Click on Add Database to add a database source.

[[/uploads/etl5.3.png]]

When you choose the type of the database, the JDBC URL and the Test Query fields will be auto-populated based on the chosen database.

Supported databases types:

* MYSQL
* POSTGRESQL
* MSSQL.

**Note:** It is recommended to use read only database user in ETL Settings.

## Mappings

The Mappings tab is used to configure the ETL process. You need at least one database in order to be able to save a mapping. You can have multiple mappings for the same database source.

Click on Add ETL Mapping to add a new mapping.

[[/uploads/etl5.4.png]]

For more information on how to create mappings, refer the Process page.

Mappings can be saved by clicking on the Save button. After saving mapping, you will see a Test button to test your mapping right there on the ETL-Lite interface.

Only the extract and the transform parts of ETL can be tested in the interface.

The load part can be tested by querying the OpenMRS database using any database tool to see the inserted data and hence ETL-Lite does not provide any features for the same
