# Visits Administration

## Managing visit types

### Adding visit types

The "Visit Types" can be added per implementation by the admin user. To achieve this, the user needs to access System Administration -> Advanced Administration –> Visits -> Manage Visit Types page.

[[/uploads/vis5.1.png]]

On this page a list active and retired visit types is available. The link allowing to create a new visit type is available as well.

[[/uploads/vis5.2.png]]

To create a new visit type, name and optionally description need to be provided. Saved visit type will be displayed on current visit types list.

[[/uploads/vis5.3.png]]

Created visit type will be accessible on the "Visit type" dropdowns on the scheduling and editing visit pages at the patient profile.Documentation regarding creating visit form is available [here](https://wiki.openmrs.org/display/docs/Html+Form+Entry+Module).

### Editing visit type

To edit the visit type the user needs to click the "Name" of the visit type that needs changes. On this page, the user can edit the "Name" and the "Description" of the "Visit type".

[[/uploads/vis5.4.png]]

Edited visit type will be accessible on the visit type dropdowns on the scheduling and editing visit pages in visits module available on general actions panel on patient’s dashboard.

### Retiring visit type

On editing visit type page, the user can retire desired visit type. This means that visit type won’t be available on schedule/edit visit pages for patients.

[[/uploads/vis5.5.png]]

Retired visit type is displayed on managing visit types list, but the name of this type is crossed out.

[[/uploads/vis5.6.png]]

Retired visit type can be unretired on editing visit type page.

[[/uploads/vis5.7.png]]

### Deleting visit type

Visit type can be deleted from the system on editing visit type page. This means complete removal of visit type and its form. 

Deleted visit type won’t be displayed on managing visit types page nor scheduling/editing visit pages for patients.

**Note:** Visit type cannot be deleted if it is selected for any past visits. error “This object is being referenced and cannot be deleted forever “ will be shown in the UI screen.

## Editing visit times

The default available visit times consist of:

* morning
* afternoon
* evening.

Dropdown options for visit times can be edited by “visits.visit-times” global property. The value includes a comma-separated list of visit times. Those types are available on the visit time dropdown on scheduling and editing visit pages for patients.

Exemplary value:

	Morning,Afternoon,Evening
	
[[/uploads/vis5.8.png]]

The effect:

[[/uploads/vis5.9.png]]

## Editing visit locations

The "Visit locations" available on the dropdown on scheduling and editing visit pages for patients are configured by adding visit tag to desired location. To acquire this, the user needs to open “Manage locations” link on the advanced administration page.

[[/uploads/vis5.10.png]]

On the displayed locations list, the user needs to click the name of the desired location and on the editing location page, check the “Visit location” checkbox.

[[/uploads/vis5.11.png]]

All of the locations tagged this way will be available on the scheduling and editing visit pages for patient.

## Visit statuses

The default visit statuses available consist of:

* scheduled
* occurred
* missed.

The list of statuses can be edited by “visits.visit-statuses” global property. In the value field should be provided a comma-separated list of desired statuses. Note that for newly created visit, the first status on the list is displayed.

Exemplary value input:

	SCHEDULED,OCCURRED,MISSED,newVisitStatus,testStatus
	
[[/uploads/vis5.12.png]]

Statuses provided for this global property are used on the "Managing visits" page, editing visit page and on visits widget on the patient dashboard.

### Global properties for visit statuses customization

Below the list of global properties that need to be edited due to change desired status appearance.

| Name | Description | Global properties |
| --- | --- | --- |
| Missed| By default, if visit note for scheduled visit was not filled to the 1 day after planned date, the status will change to MISSED. | “visits.visit-statuses”; “visits.statusOfMissedVisit” |
| Occurred | By default, if visit note for scheduled visit was filled, the status will change to OCCURRED. | “visits.visit-statuses”; “visits.statusOfOccurredVisit”|
| Ended | By default, the status of ended visit will change to OCCURRED. | “visits.visit-statuses"; “visits.statusesEndingVisit” |

**Note:** the status name needs to be implemented in both global properties above, in the same spelling for this feature to work.

To change amount of days to mark visit as missed, the value of “visits.minimumVisitDelayToAutomaticallyMarkItAsMissed” global property needs to be changed. The input should consist of integers, for example: 

	5
	
## Visit notes availability

To enable visit notes availability (stethoscope icon on the manage visit page for patient), the right global properties should be set.

[[/uploads/vis5.13.png]]

The first global property, “visits.visit-form-uri", should have value with the URI leading to current visit form, which consists of patient and visit uuid.

Exemplary value input for “visits.visit-form-uri" global property:

	/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&definitionUiResource=referenceapplication:htmlforms/simpleVisitNote.xml
	
The second global property, “visits.visit-form-uris“, should be implemented with the URI templates leading to current visit form. The value of this property is a JSON map. This map allows to specify URIs based on the visit type. 

The key in the map could be visitTypeUuid or visitTypeName or 'default'. The value is a nested JSON map which could consists of 2 entries -'create' and 'edit' URI templates. The template could consist of {{patientId}},{{encounterId}} and {{visitId}} variables which will be replaced if URLs are used. 

**Note:** 

* if invalid URI is set, no form will be used
* if URI is no specified, the form from 'default' settings will be used
* if specific and default URIs are not defined, no form will be used.

Exemplary input for “visits.visit-form-uris“ global property:

	{'Medicine refill':{'create':'/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&definitionUiResource=cfl:htmlforms/cfl-medicine-refill.xml'},'Sputum collection':{'create':'/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&definitionUiResource=cfl:htmlforms/cfl-sputum-visit-note.xml'},'default':{'create':'/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&definitionUiResource=cfl:htmlforms/cfl-visit-note.xml','edit':'/htmlformentryui/htmlform/editHtmlFormWithStandardUi.page?patientId={{patientId}}&encounterId={{encounterId}}'}}
	
## Actual date validation

By default, the actual visit date on visit note page cannot be set in the past. This validation can be turned off by changing “visits.encounterDatetimeValidation” global property value from “true” to “false”.

## Enabling non-coded diagnoses

To enable providing non-coded diagnoses on the follow-up visit note, the UUID of non-coded concept needs to be provided into “conditionList.nonCodedUuid” global property value.

Exemplary UUID of non-coded concept:

	5622AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
	
## Medication list

The medication list available from the dropdown on the "Medicine refill visit note" can be customizable by the concept. For further information please check [concepts documentation](https://wiki.openmrs.org/display/docs/Administering+Concepts).
