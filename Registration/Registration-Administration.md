# Registration - Administration

## Table of contents

* [Administration](#administration)
	* [Adding a new registration app](#adding-a-new-registration-app)
	* [Consent validation](#consent-validation)
	* [Patient identifiers](#patient-identifiers)
	
## Administration

Both register apps are available from the "System Administration" page on the "Manage apps" page.

[[/uploads/reg24.png]]

Registration forms are built-in apps and are not customizable. To provide a changed registration form, built-in app has to be stopped by the “stop” icon and a new app needs to be created.

[[/uploads/reg25.png]]

### Adding a new registration app

At the top of managing apps page, the user can find the “Add App Definition” button which allows to add a new, customizable app to the implementation:

[[/uploads/reg26.png]]

This button sends to the page allowing to add a new app, in this case, registration app:

[[/uploads/reg27.png]]

In the definition field, json with the created app needs to be put, the app ID should be the same as the one provided in json definition (check the screenshot above).

Exemplary app definition json for patient registration:

	{
		"id":"cfl.registerPatient2",
		"instanceOf":"registrationapp.registerPatient",
		"label":"CFL Register Patient app",
		"description":"Create a new Patient Record",
		"extensions":[
			{
				"id":"cfl.registrationapp.registerPatient.homepageLink",
				"extensionPointId":"org.openmrs.referenceapplication.homepageLink",
				"type":"link",
				"label":"CFL Register Patient 2",
				"url":"registrationapp/registerPatient.page?appId=cfl.registerPatient2",
				"icon":"icon-user",
				"order":1,
				"requiredPrivilege":"App: registrationapp.registerPatient"
			},
			{
				"id": "cfl.registrationSummary.includeFragments",
				"extensionPointId": "patientDashboard.includeFragments",
				"extensionParams": {
					"provider": "cfl",
					"fragment": "includeFragments/disableLegacyPatientEdit"
				}
			},
			{
				"id": "cfl.editPatientInfo",
				"extensionPointId": "patientDashboard.overallActions",
				"type": "link",
				"label": "cfl.editPatientInfo.label",
				"url": "registrationapp/editSection.page?patientId={{patient.patientId}}&sectionId=demographics&appId=cfl.registerPatient",
				"icon": "icon-pencil",
				"order": 2,
				"requiredPrivilege": "App: registrationapp.registerPatient"
			}
		],
		"config":{
			"afterCreatedUrl":"/coreapps/clinicianfacing/patient.page?patientId={{patientId}}",
			"allowUnknownPatients":false,
			"sections":[
				{
					"id":"demographics",
					"label":"Demographics",
					"questions":[
						{
							"legend": "Person.address",
							"fields": [{"type": "personAddress","label": "registrationapp.patient.address.question",
							"widget": {
								"providerName": "uicommons",
								"fragmentId": "field/personAddress"
							}
						}
					]
				},
				{
					"legend":"Language",
					"id":"languageLabel",
					"fields":[
						{
							"type":"personAttribute",
							"label":"Select language",
							"formFieldName":"personLanguage",
							"uuid":"ff34db58-c1f4-475b-8bac-30f26e251333",
							"widget":{
								"providerName":"uicommons",
								"fragmentId":"field/dropDown",
								"config":{
									"options":[
										{
											"label":"English",
											"value":"English"
										},
										{
											"label":"Marathi",
											"value":"Marathi"
										},
										{
											"label":"Hindi",
											"value":"English"
										}
									],
									"hideEmptyLabel":true,
									"expanded":false
								}
							},
							"cssClasses":[
								"required"
							]
						}
					]
				},
				{
					"legend":"registrationapp.patient.phone.label",
					"id":"phoneNumberLabel",
					"fields":[
						{
							"type":"personAttribute",
							"label":"registrationapp.patient.phone.question",
							"formFieldName":"phoneNumber",
							"uuid":"14d4f066-15f5-102d-96e4-000c29c2a5d7",
							"widget":{
								"providerName":"uicommons",
								"fragmentId":"field/text",
								"config":{
									"regex":"^([0-9]{10,13}|)$"
								}
							},
							"cssClasses":[
								"phone",
								"required",
								"regex"
							]
						}
					]
				},
				{
					"legend":"Patient Location ",
					"id":"patientLocationLabel",
					"fields":[
						{
							"type":"personAttribute",
							"label":"Select Location",
							"formFieldName":"locationId",
							"uuid":"bfdf8ed0-87e3-437e-897d-81434393a233",
							"widget":{
								"providerName":"locationbasedaccess",
								"fragmentId":"field/locations"
							},
							"cssClasses":[
								"required"
							]
						}
					]
				},
				{
					"legend":"Aadhar Number",
					"id":"AadharNumberLabel",
					"fields":[
						{
							"type":"patientIdentifier",
							"label":"Aadhar Number",
							"formFieldName":"Aadhar Number",
							"uuid":"4aa897a3-0b05-4ec9-8d70-a93a336be548",
							"widget":{
								"providerName":"uicommons",
								"fragmentId":"field/text"
							}
						}
					]
				},
				{
					"legend":"ART Number",
					"id":"ARTNumberLabel",
					"fields":[
						{
							"type":"patientIdentifier",
							"label":"ART Number",
							"formFieldName":"ART Number",
							"uuid":"2a4c3f45-405b-41ab-b6cd-f3c5ad2f5007",
							"widget":{
								"providerName":"uicommons",
								"fragmentId":"field/text"
							}
						}
					]
				},
				{
					"legend": "registrationapp.person.relationship.label",
					"header": "registrationapp.person.relationship.question",
					"fields": [
						{
							"type": "personRelationships",
							"widget": {
								"providerName": "cfl",
								"fragmentId": "field/personRelationship"
							}
						}
					]
				}
			]
		}
	]
	}
	
At this point, sections order, validation, type of fields (text fields, dropdowns, available options), fields names in the form can be applied –and edited in any moment.

### Consent validation

Consent validation is activated by default, but by the suitable global property it can be turned off.

To access global property, click “Manage Global Properties” button on the admin panel:

[[/uploads/reg28.png]]

Next, find “message.consent.validation” on the list and click the "pen" icon in the property’s row:

[[/uploads/reg29.png]]

On the edit global property page change value from “true” to “false” and save it. This action will remove consent validation for both patient and caregiver.

### Patient identifiers

Some sections of the registration form allow adding identifiers to the patient profile.

To connect desired fields with identifier, the UUID needs to be included in the part of app definition json referring to identifier.

For example, Aadhar number available in this implementation, includes UUID for this identifier:

	{
		"legend":"Aadhar Number",
		"id":"AadharNumberLabel",
		"fields":[
			{
				"type":"patientIdentifier",
				"label":"Aadhar Number",
				"formFieldName":"Aadhar Number",
				"uuid":"4aa897a3-0b05-4ec9-8d70-a93a336be548",
				"widget":{
					"providerName":"uicommons",
					"fragmentId":"field/text"
				}
			}
		]
	},
	
	
Managing patients identifiers is available from advanced administration page in patients' section:

[[/uploads/reg29.1.png]]


[[/uploads/reg30.png]]

Manage identifier types page consists of a list of created identifier types that can be used in the OpenMRS implementation. This page allows creating a new identifier type as well.

Mentioned Aadhar number is implemented with regex format. UUID for this patient identifier is marked on the screenshot below:

[[/uploads/reg31.png]]
