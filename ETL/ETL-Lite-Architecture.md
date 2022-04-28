# Architecture

The architecture of the ETL-Lite module is as depicted in the figure.

[[/uploads/etl3.1.png]]

For the system to work, at the least one database and one mapping needs to be configured.

ETL-Lite extracts data from a source database, transforms it on the fly and loads it into the target system.

* The source database can either be the database of the current installation or a supported external database 
* The target database is always the database associated with the current installation.

A mapping consists of the details of how to extract, transform and load a certain set of data.

Loading data into the target database is implementation specific and needs to use services deployed as Spring beans provided by that specific OpenMRS deployment.

The ETL-Lite module also performs certain mappings periodically.

The settings for databases are stored using the Config Service with all sensitive data like passwords encrypted.
