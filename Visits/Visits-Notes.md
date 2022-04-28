# Visit notes

The "Visit note" can be added after clicking the "stethoscope" icon in a row of a chosen visit on the "Manage Visits" page. Visit note form depends on the selected visit type. There are 3 visit types available by default, and each of them has a matching visit note template.

[[/uploads/vis3.1.png]]

## Follow-up visit note

The "Follow-up" visit note is divided into three sections: "Diagnosis", "Capture vitals" and "Additional information". Above mentioned sections the actual date of visit can be set by choosing it from the date picker.

The actual visit date is validated to today and the future dates. This validation can be turned off by the admin per implementation (see “Actual date validation” chapter in the [[“Administration” section|Visits-Administration]] for further information).

[[/uploads/vis3.2.png]]

To add a diagnosis, you need to type first characters of the diagnosis name into the “Add diagnoses -presumed or confirmed (optional)” field.

The dropdown with matching diseases will display, but non-coded disease can be provided as well. This possibility can be turned off per implementation (see “Enabling non-coded diagnoses” chapter in the [[“Administration” section|Visits-Administration]]).

[[/uploads/vis3.3.png]]

First chosen diagnosis will be set as the "Primary diagnosis". While a primary diagnosis is set, when setting up diagnosis, it is being saved as "Secondary diagnosis". In both sections, more than one diagnosis can be added. For every diagnosis “Primary” and “Confirmed” checkboxes can be checked.

[[/uploads/vis3.3.1.png]]

Diagnoses are displayed on the diagnoses widget on patient's dashboard. If the same diagnosis is confirmed in more than one visit note, the result is not dubled on the widget.

[[/uploads/vis3.4.png]]

In capture vitals the user can provide vital data of the patient captured during visit: 

* Height – validated to numbers not higher than 272
* Weight – validated to numbers not higher than 250
* Temperature – validated to numbers not higher than 43
* Pulse – validated to numbers not higher than 230
* Respiratory Rate – validated to numbers not higher than 999
* Blood Pressure – validated to numbers not higher than 250/150
* Blood Oxygen Saturation – validated to numbers not higher than 100.

Calculated BMI is displayed, based on the provided data.

After filling and saving the "Capture Vitals" form, the collected results display in the Patient Dashboard in the "Latest observation" widget.

[[/uploads/vis3.5.png]]

[[/uploads/vis3.6.png]]

The "Additional information" section is divided. 

Visit outcome consists of 3 sections with checkboxes, as presented on the screenshot, where at least one of the checkboxes needs to be checked to successfully save a visit note.

[[/uploads/vis3.7.png]]

In the next steps section, a list of checkboxes to be marked depending on the next action taken for the patient is available. At least one of them needs to be checked. The "Clinical note" is a field for additional clinical text input.

[[/uploads/vis3.8.png]]

## Medicine refill visit note

The "Medicine Refill Visit Note" includes the "Actual visit date" field. and the "Medication" section with fields: "Medication provided to the Patient" and "Amount of medication provided". 

The "Actual visit date" is validated to today and the future dates. This validation can be turned off by the admin per implementation (see “Actual date validation” chapter in the [[“Administration” section|Visits-Administration]] for further information).

The "Medication provided to the patient" is a dropdown list where you can choose the medication prescribed to the patient. The list of the medication is customizable (see ”Medication list” chapter in the [[“Administration” section|Visits-Administration]]).

In the "Amount of medication provided", you can type the amount of medicine prescribed.

[[/uploads/vis3.9.png]]

## Sputum collection visit note

The "Sputum collection visit note" includes the "Actual visit date" field and the "Sputum collection date" field. The "Actual Visit Date" field is a date picker that should hold the date when the visit took place. The "Sputum Collection Date" field is a date picker where the collection date is supposed to be set.

The "Actual visit date" is validated to today and the future dates. This validation can be turned off by the admin per implementation (see “Actual date validation” chapter in the [[“Administration” section|Visits-Administration]] for further information).

Sputum collection date picker is not validated – past dates can be chosen as well.

[[/uploads/vis3.10.png]]
