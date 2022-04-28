#Patient and Caregiver interface - Administration

## Table of contents

* [Searching feature](#searching-feature)
	* Changing search options
	* Other possibilities
* [Dashboards](#dashboards)
	* Consent validation
	* Adherence feedback graph
	* Visits widget
	* Messages widget
	* Status appearance
	* Concepts

## Searching feature

Admin can customize searching options for patients and caregivers.

### Changing search options

By default, only system generated identifier and name search are supported in the implementation. To enable more search options, a few adjustments have to be done.

[[/uploads/int1.8.png]]

On managing global properties, two of them need to be found and edited:

* “person.attributeSearchMatchMode” needs to be set to “ANYWHERE”
* “patient.listingAttributeTypes” should be set to values that are supposed to be available at patient and caregiver search, for example “Telephone Number”.

### Other possibilities

There are a few global properties that can make search feature more customizable for every implementation:

| Global Property | Description | Exemplary value |
| --- | --- | --- |
| cfl.findPerson.filter.strategy | used to specify Spring bean name which points on strategy dedicated for filtering people displayed in the people overview (eg. to display only caregivers). If this value remains empty, results will not be filtered | cfl.findPersonWithoutRelationshipOrWithCaregiverRoleStrategy |
| cfl.lastViewedPatientSizeLimit | specifies the system wide number of people to store as last viewed for a single user, defaults to 50 if not specified | |
| cfl.person.attribute.identifie | used to specify the UUID of person attribute type which will be used to store the additional person identifier value | |
| cfl.person.attribute.location | specifies attribute name used to store information about person localization | LocationAttribute |
| cfl.person.identifier.source | used to specify the ID or UUID of idgen identifier source which will be used to generate person identifier | |
| cfl.possibleRelationshipTypes | comma separate list of relationship types UUIDs which can be use with the CFL person relationship fragment. If null then all possible types will be used | acec590b-825e-45d2-876a-0028f174903d |
| cfl.redirectToPersonDashboard | true/false flag that decides if CFL module can override the patient's coreapps dashboard by redirecting to CFLm person dashboard. Default value is true | |

## Dashboards

### Consent validation

Consent validation is activated by default, but can be switched of by the system administrator by changing global properties.

To access the "Global property", click the “Manage Global Properties” button on the admin panel”:

[[/uploads/int2.11.png]]

Next, find “message.consent.validation” on the list and click the "pen" icon in the property’s row:

[[/uploads/int2.12.png]]

On the edit global property page change value from “true” to “false” and save it. This action will remove consent validation for both patient and caregiver.

### Adherence feedback graph

The default form of the adherence feedback graph is available at managing apps page. It’s a built-in app and it’s not customizable. It can be disabled by clicking the stop icon.

[[/uploads/int2.13.png]]

In order to add a new, customizable adherence feedback graph, the user needs to click the “Add App Definition” button at the top of the managing apps page. Fields should be implemented with the app id and json defining the new adherence feedback graph.

**Note:** the app id has to be identical to the id from the json with definition.

[[/uploads/int2.14.png]]

Exemplary json with adherence feedback graph definition:

	{
		"id":"messages.patientDashboard.graph2",
		"description":"Adds new actor response graph in the patient dashboard",
		"extensions": [
			{"id": "messages.patientDashboard.graph2.actorResponse",
			"order": 6,
			"extensionPointId": "patientDashboard.secondColumnFragments",
			"extensionParams": {
				"provider": "messages",
				"fragment": "patientdashboard/actorResponseGraph",
				"fragmentConfig": {
					"icon": "icon-bar-chart",
					"label": "Second adherence graph",
					"additionalTitle": "messages.dashboard.actorResponse.additionalTitle",
					"xAxisLabel": "messages.dashboard.actorResponse.xAxisLabel",
					"yAxisLabel": "messages.dashboard.actorResponse.yAxisLabel",
					"colorRange": ["#009384", "#5B57A6", "#4eaaba", "#8c66b0"],
					"columnsInfo": { "yes": "Yes", "no": "No"},
					"responseMode": 
					"TEXT","aggregateMode": "MONTH",
					"dataDateRange": 3,
					"questionId": 1
				}
			}    
		}
		]
	}
	
A few aspects, like label, color, available answers, date range can be changed at this level.

The “aggregateMode” can switch displaying answers on the graph between WEEK and MONTH range.

If the adherence feedback graph built-in app was not disabled, and a new adherence feedback graph app was added and activated, both of them will be displayed on patient and caregiver dashboards.

Below the exemplary adherence feedback graph that can emerge from added app:

[[/uploads/int2.15.png]]

### Visits widget

The number of visits displayed on "Visits" dashboard is customizable and can be done by global properties:

* "visits.upcoming-visits-limit" -defines number of upcoming visits displayed on the widget, including today’s date, the default value is 2
* "visits.past-visits-limit" -defines number of past visits displayed on the widget, with both “occurred” and “missed”statuses, the default value is 1.

Both mentioned global properties’ values have to be expressed in integers.

### Messages widget

On the "Messages" widget the information about time zone is displayed. The time zone can be changed by “messages.defaultUserTimezone” global property.

See the [[Messages module documentation|Messages]] for further information.

### Status appearance

Status appearance can be customized by global properties as well.

By “message.personStatus.configuration” global property, the colors of status field are customizable. The default value of this global property:

	[
		{
			"name": "NO_CONSENT",
			"style": "background-color: #EEA616; border-color: #EEA616; color: #f5f5f5;"  },
		{
			"name": "ACTIVATED",
			"style": "background-color: #51a351; border-color: #51a351; color: #f5f5f5;"  },
		{
			"name": "DEACTIVATED",
			"style": "background-color: #f23722; border-color: #f23722; color: #f5f5f5;"  },
		{
			"name": "MISSING_VALUE",
			"style": "background-color: #EEA616; border-color: #EEA616; color: #f5f5f5;" }
	]
	
By “message.personStatus.reason.values” global property, the list of deactivation reasons can be changed. In the value field, a comma separated list of reasons should be provided.

Exemplary valued field input:

	Deceased,Temporary pause,On vacation,Transferred,Other
	
### Concepts

The basic definition of concept, according to [OpenMRS Glossary](https://wiki.openmrs.org/display/docs/OpenMRS+Glossary), is “The fundamental unit of capturing clinical information within OpenMRS. Concepts represent a single idea and include both questions and answers. "cough", "address", "duration", and "yes" are a few examples.”To access this module, the user needs to go from System Administration to Advanced Administration, and from there choose applicable link to concepts subpage:

[[/uploads/int2.16.png]]

For more information see [OpenMRS wiki page](https://wiki.openmrs.org/display/docs/Administering+Concepts).

In the application, the user can find a few modules that use concepts. To search for desired concept, the user needs to provide id or partial name on the concept dictionary page. For example, search performed to find concepts connected with allergies:

[[/uploads/int2.17.png]]

The list of modules:

* Allergies - see [[allergies module documentation|Patient-and-Caregiver-Interface-Allergies]]
* Programs - see [programs module](https://wiki.openmrs.org/display/docs/Programs) documentation and [[programs user guide|Patient-and-Caregiver-Interface-Programs]]
* Conditions - see [conditions module](https://wiki.openmrs.org/display/projects/Condition+List) documentation and the [[conditions user guide|Patient-and-Caregiver-Interface-Conditions]]
* Diagnoses - see [[visit notes documentation|Visits-Notes]]
