# Reference

## List of variables available in Velocity Templates

| Variable | Stage | Description |
| --- | --- | --- |
| $params | ETL | Any parameters supplied to the SQL query in the extract section |
| $rows | TL | Access to the extracted data as an array |
| $outs | TL | Transformation output. Empty array to start with in transformation template |
| $util | ETL | A wrapper for handy util methods |

## List of helpers in $util

| Name | Description |
| --- | --- |
| $util.newObject(String className) | Creates and returns a new object instance using Context from OpenMRS |
| $util.loadClass(String className) | Loads class from OpenMRS Context |
| $util.formatDate(Date date, String format) | Converts the Date object to the required String format |
| $util.toLong(String value) | Converts String to Long |
| $util.stringToDate(String date, String format) | Converts date in String format to Date |
| $util.getLocale(String language) | Creates a locale object from language and country |
| $util.today() | Returns the current date |

## Event to invoke ETL mapping

Event:

* importData mappings - A list of String mappings to perform in order 
* params - All parameters are bundled into $params
