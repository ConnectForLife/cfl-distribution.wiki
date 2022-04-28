# Metadata export in CfL

The metadata is data which must be present in the system prior to the start of a productive work. It consists, but is not limited to, entities, configuration, and configuration files.

## OpenMRS Metadata Sharing module

The go-to method of exporting and importing metadata in CfL is the OpenMRS Metadata sharing module.

The detailed guide on how to use the features provided by the module to export and import metadata objects are provided [here](https://wiki.openmrs.org/display/docs/User's+Guide+for+Metadata+Sharing+Module). The short guide of how to use the module in a context of the CfL is covered in the next chapter.

## Metadata Sharing Quick-guide

The following chapter shows the basics of how to export and import metadata objects using the Metadata Sharing module.

### Accessing Metadata Sharing module package export page

*For a video showing this process, see: Movies/01-Into-metadata-sharing.gif*

The metadata package export page allows the creation of an export package and contains an overview of an already created packages. The page is available at Advanced Administration view, Metadata Sharing section, the Export Metadata link.

[[/uploads/Metadata-export.1.png]]



## Configure export package

*For video showing this process see: Movies/02-Configure-example-package.gif*

The configuration of an export package informs system what objects to export and creates the download-able file. The configuration consists of the three steps:

1. At the Metadata Export page, click “Create Package” action, decide upon Name and Description of the package, it cannot be changed later. Click “Next” button to continue to the second step.

[[/uploads/Metadata-export.2.png]]

[[/uploads/Metadata-export.3.png]]

1. In the second step, you decide which objects need to be included in the package. Clicking “Add metadata to package” button shows the list of all object categories which can be exported, to select objects for export click one of: 
   1. “Add all” – adds all objects of the given category; 
   1. “Add non-retired” – adds all objects of the given category which ware not deleted; 
   1. “Choose individually” – allows selection of individual objects within the category.

The list of all CfL-relevant objects is covered in chapter “CfL Metadata”. The most users should choose 2nd option (**Warning**: Always use 1st option for Role category!).
After all objects you want to export are added, click “Export” to begin the last step.

[[/uploads/Metadata-export.4.png]]
[[/uploads/Metadata-export.5.png]]



1. At the last step, the page shows progress of the package export process. It will also show any errors encountered during the export process. Once export completes, the creation of an export package is concluded.


[[/uploads/Metadata-export.6.png]]



## Download exported package

*For a video showing this process, see: Movies/03-Download-package-from-result.gif and Movies/04-Download-from-main-menu.gif*

The export package is a ZIP file containing exported Metadata, it can be downloaded immediately after exporting or later.

To get the package immediately after export completes, click the “package” link visible on the package export result page. The link will redirect you to the package overview page, then click on the download icon.

To get the package later, navigate to the Metadata Module export page, select the package you want to download by clicking its name. It will redirect you to the package’s overview page, then click on the download icon.

[[/uploads/Metadata-export.7.png]]

## Import package

*For a video showing this process, see: Movies/05-Import-metadata-package.gif*

Once you have your Metadata package file – a ZIP – you are able to import it into any CfL system.

The import process consists of four steps:

1. Navigate to the Metadata Sharing import page. Click the “Import package” button, use the “Choose” button to select a file to import, click the “Next” button. On the following page, you can review the basic information about the package. Click “Next” to continue to the next step.
1. At the second step, you decide on the mode of the import to make. Each type is described on the page. For details, check the original documentation of the Metadata Sharing module, for the most use cases select “From Master” option and click “Next” to continue to the next step.

[[/uploads/Metadata-export.8.png]]
[[/uploads/Metadata-export.9.png]]

[[/uploads/Metadata-export.10.png]]

1. At the third step, you can customize the import mode (**Warning**: If you’re import contains Location or PersonAttributeType, it is advised to use “Omit” option at the “Exact Match” section). 
   Check the “Skip Assessing” option and click the “Next” button.
   1. Optionally, leaving the “Skip Assessing” option unchecked leads the user to the page which shows an overview of all individual objects which will be imported into the system and their respective import mode (whether it’s a new object or edited object) and allows to customize the import for each individual object.

[[/uploads/Metadata-export.11.png]]

1. The last page shows the progress of the package import process once it completes the package import is concluded.

[[/uploads/Metadata-export.12.png]]



## CfL Metadata

The following chapter contains a list of all exportable object categories which are relevant in the CfL application.

- **Apps (User)** – the custom app configuration, extension points, e.g.: Additional links on a Patient’s dashboard.
- **Apps State (All)** – the state (enabled or disabled) of custom and build-in app configurations, e.g.:  Disabling apps build-in into OpenMRS which are not used by particular implementation of the CfL. 
- **CallFlow** – the Call flow designs. 
- **CallFlow Renderer** – the Call flow renderers.
- **Concept** – the Concepts directory. Includes all Concepts and any related object.
- **EncounterType** – the Encounter types.
- **Flag** – the configuration of Flag to apply to Patient if some criteria are met, e.g.: “Missed last 3 visits” flag when user has 3 or more last visits in status “Missed”.
- **Form** – the configuration of visit’s form. Includes any related object. Usually, should be selected for export together with the HtmlForm.
- **Global Property** – the settings of the application, it contains all the settings in the system.
- **HtmlForm** – the configuration of visit’s form. Includes any related object. Usually, should be exported together with the Form.
- **Location** – the list of available Locations (**Warning:** if your metadata package contains Locations, it’s advised to use “Omit” option for the Exact matches.
- **LocationAttributeType** – the list of available attributes of a Location.
- **Mapping** – the ETL Lite Mappings.
- **PatientIdentifierType** – the list of available Patient Identifiers, e.g.: ART Number.
- **PersonAttributeType** – the list of available types of Person attributes, e.g.: Telephone number, Best contact time.
- **RelationshipType** – the list of available types of relationship between Patients or/and Persons in the system, e.g.: Caregiver to Patient relation.
- **ReportDesign** – the Report designs.
- **ReportDesignResource** – the configuration of Report resources.
- **LocationTag** – the list of available Location Tags, e.g.: Visit Location Tag for locations where visits can happen.
- **Role** – the list of all Roles in the system (**Warning**, do not use “Add non-retired” option!).
- **SMS Provider Template** – the list of available Provider Configuration templates, each template allows administrator to configure specific SMS providers, e.g.: a template for configuring turnIO connection.
- **Template** – the Messages Template configuration, e.g.: a Visit reminder template.
- **VisitType** – the list of available types of visits.
- **VisitAttributeType** – the list of available types of attributes a visit can have.
