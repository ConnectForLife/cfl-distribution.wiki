# Patient and caregiver dashboards

## Table of contents

* [Patient dashboard](#patient-dashboard)
	* Introduction
	* Dashboard
		* Header
		* Widgets
		* General actions panel
			* Patient profile
			* Messages
			* Visits
			* Conditions
			* Allergies
			* Delete patient
			* Initiate call
* [Caregiver dashboard](#caregiver-dashboard)
	* Introduction
	* Dashboard
		* Header
		* Widgets
		* General actions panel
			* Caregiver profile
			* Messages
			* Delete caregiver
			* Initiate call

## Patient dashboard

### Introduction

The "Patient dashboard" provides an overview of information needed to quickly assess patient conditions, planned visits and adherence feedback. It gives access to details of the patient profile as well.

### Dashboard

On the home page, click on the "Find patient record" button and select a patient by clicking on the patient name. You are then redirected to the patient dashboard. It consists of a few elements:

1. header,
2. widgets,
3. general actions panel.

[[/uploads/int2.1.png]]

**Note:** If the patient is assigned as a caregiver to another patient, the link to this profile is available from the dashboard:

[[/uploads/int2.2.png]]

See [caregiver dashboard documentation](#caregiver-dashboard) for further information.

#### Header

The Patient header displays basic information about a patient provided during the registration process and the status of the patient. Patient ID shows the system generated ID. Right after registration, the patient status is set to “No consent”. It’s required to obtain consent due to gaining a possibility to send automated Connect for Life messages.

Status can be changed to ‘consent’ in three ways:

* phone call initiated from general actions panel (outbound call)
* patient dialing in to the provided number (inbound call)
* Application user changing the status manually in the header.

Consent validation can be turned off per implementation by admin (see “Consent validation” chapter in [[“Administration” section|Patient-and-Caregiver-Interface-Administration]]).

The patient header is displayed on every page.

#### Widgets

Information displayed on widgets reflects provided data to the Patient Profile.

* "Diagnoses" widget is populated from the intake and follow up visit notes (see [[visit notes section|Visits-Notes]]
* "Family" widget is populated from relatives' section in register form and edit profile form (see [[patient register section, caregiver register section|Registration]], and edit profile section below)
* "Program" widget shows to what programs patient is enrolled (see [[programs module documentation|Patient-and-Caregiver-Interface-Programs]]
* "Conditions" widget reflects conditions and symptoms for patient (see [[conditions module documentation|Patient-and-Caregiver-Interface-Conditions]]
* "Allergies" widget shows allergies (see [[allergies module documentation|Patient-and-Caregiver-Interface-Allergies]]
* "Adherence feedback graph" reflects patient’s answers to adherence report daily service (if scheduled). Answers can be displayed by week or month (see “Adherence feedback graph” chapter in [[“Administration” section|Patient-and-Caregiver-Interface-Administration]]. Exemplary graph:

	[[/uploads/int2.3.png]]

* "Patient flags" widget draws attention to issues that can be alarming. Exemplary flags:
	* No consent - this flag is raised if consent is not given
	* Low adherence flag - this flag is raised when patient's reported adherence is below a defined threshold for a defined period
	* Wrong pin - is raised in a case when patient provides wrong pin 3 times during one phone call
	* More information about flags is available in the  [patient flags](https://wiki.openmrs.org/display/docs/Patient+Flags+Module)  documentation
* "Latest observation" widget is populated from follow up visit notes and reflects the last observation (see the [[visit notes section|Visits-Notes]]
* On "Visits" widget, 1 past visit and 2 upcoming visits are displayed. Number of displayed visits is customizable (see “Visits widget” chapter in [[“Administration” section|Patient-and-Caregiver-Interface-Administration]]
* "Messages" widget shows the best contact time scheduled for patient and caregiver(s) if added

A few of modules can be customizable by concepts, for example allergies or programs modules. For more information see “Concepts” chapter in the [[Administration section|Patient-and-Caregiver-Interface-Administration]].

#### General actions panel

General actions panel consists of the links to navigate to the different modules to manage a patient in OpenMRS. The description of elements on the list is available below.

##### Patient profile

The element allows editing patient information. It is a form consistent with registration form, including the same set of sections, in the same order. The difference is that the user can skip the sections freely since all of them are already filled in.

[[/uploads/int2.4.png]]

All of the provided changes are applied after saving the edit profile form. To save this form, the user needs to click on the“Confirm” button in the “Confirm” section.

See “Patient registration” section in [[registration documentation|Registration]] for further information.

##### Messages

This link navigates to the "Messages" module, allowing to schedule messages for patient and caregiver(s) if added.

The link sends the user directly to the "Calendar overview" of scheduled messages.

"The Best Contact Time" for patient and caregiver(s) are displayed on the message widget on the dashboard.

See [[messages module documentation|Messages]] for further information.

##### Visits

This link sends to the Visit module, allowing to schedule visits for patients. The user is redirected to the Manage visits page.

The most recent visits with statuses are displayed on the "Visits" widget on the dashboard.

See the [[visits module documentation|Visits-Module]] for further information.

##### Conditions

This link sends the user to the managing conditions page. The user can add, remove, and deactivate conditions from this page. 

Active conditions are displayed on the "Conditions" widget.

See the [[conditions module documentation|Patient-and-Caregiver-Interface-Conditions]] for further information.

##### Allergies

This link sends the user to the managing allergies page in the allergies module. On this page, allergies can be added, edited or removed.

Provided allergies are displayed on the allergies’ widget.

See the [[allergies module documentation|Patient-and-Caregiver-Interface-Allergies]] for further information.

##### Delete patient

This link causes patient removal from the system – that means that all of the provided information from all of the modules will be removed. Patient will be removed from his/her relatives widgets as well. A patient won’t be available on the patient records’list.

After clicking “Delete Patient”, the confirmation dialog appears. At this point the user can cancel this process or confirm this. To successfully confirm patient removal, the reason for deletion needs to be provided.

[[/uploads/int2.5.png]]

##### Initiate call

This link is used to obtain a patient's consent to receive messages. While clicking this link, the phone call is performed to the provided phone number, and a message asking for the consent is played. The patient needs to provide "yes" or "no" answer in order to change the patient status.

Positive answers result in status change to activated; negative answers don't change anything on the patient profile.

Call initiation for patients with statuses activated and deactivated results in the phone call to the provided phone number, but the patient is not asked for consent anymore.

## Caregiver dashboard

### Introduction

The "Caregiver dashboard" provides an overview of information about the patient(s) under his care. It gives access to the details of the caregiver profile as well.

### Dashboard

After clicking the desired caregiver from the "Search caregiver" page, the user is sent to the caregiver dashboard. It consists of a few elements:

1. header,
2. widgets,
3. general actions panel.

[[/uploads/int2.6.png]]

**Note:** for patient assigned as a caregiver for another patient, the link to patient dashboard is available:

[[/uploads/int2.7.png]]

#### Header

Caregiver header displays basic information about the caregiver provided during the registration process. Additionally, generated and assigned ID and status of a caregiver are displayed.

Right after registration, the caregiver status is set to “No consent”. It’s important to get consent due to gain a possibility to send automated Connect for Life messages.

Status can be changed in three ways:

* initiating call from general actions panel (outbound call)
* caregiver dialing into the provided number (inbound call)
* manually changing status in the header.

Consent validation can be turned off per implementation by admin (see “chapter” chapter in the [[“Admin” section|Patient-and-Caregiver-Interface-Administration]].

The caregiver header is displayed on every profile page.

#### Widgets

The information displayed on widgets reflect provided data.

* The "Family" widget is populated from relatives' section in register form and edit profile form (see [[patient register section, caregiver register section|Registration]] and edit profile section below)
* The "Adherence feedback graph" reflects his/her patient’s answers to adherence report daily service (if scheduled). Answers can be displayed by week or month (see“Adherence feedback graph” chapter in [[“Administration” section|Patient-and-Caregiver-Interface-Administration]]). Exemplary graph:

	[[/uploads/int2.8.png]]
	
* Messages widget shows the best contact time scheduled for caregiver and patient(s) under his care.

**Note:** the adherence feedback graph for the caregiver aggregates the answers. For example, if caregiver is assigned to 2 patients, and during a week answers to the adherence report daily question 3x “yes” and 4x “no” for the first patient and 5x “yes” and 2x “no” for the second patient, on the graph 2 bars will be displayed for this week, with 5 “yes” answers and 6 “no” answers (see “Setting adherence report daily” and “Setting adherence feedback” chapters in the [[“Messages module” documentation|Messages]] for more information).

#### General actions panel

The "General actions" panel consists of links to the modules that are needed to manage the caregiver within the OpenMRS. Description of elements on the list is available below.

##### Caregiver profile

The element allows editing caregiver information. It is a form consistent with the registration form, including the same set of sections, in the same order. The difference is that the user can skip the sections freely since all of them are already filled in.

[[/uploads/int2.9.png]]

All of the provided changes are applied after saving editing caregiver profile form. To save this form, the user needs to click on “Confirm” button in the “Confirm” section.

See the “Caregiver registration” section in [[registration documentation|Registration]] for further information.

##### Messages

The messages link sends the user to the Calendar overview with messages planned for the caregiver per patient.

The messages are scheduled from the patient's profile. Only the "Best contact time" for the caregiver can be changed from the caregiver profile.

See the [[messages module documentation|Messages]] for further information.

##### Delete caregiver

This link causes caregiver removal from the system – that means that all of the provided information from all of the modules will be removed. Caregiver will be removed from his/her relatives widgets as well. The caregiver won’t be available on the caregiver records’ list.

After clicking “Delete Caregiver” the confirmation dialog appears. At this point the user can cancel this process or confirm this. To successfully confirm caregiver removal, the reason needs to be provided.

[[/uploads/int2.10.png]]

##### Initiate call

This link is used to obtain the caregiver’s consent to receive messages. While clicking this link, the phone call is performed to the provided phone number, and a message asking for the consent is played. The caregiver needs to provide "yes" or "no" answer in order to change the caregiver status.

Positive answers result in status change to activated; negative answers don’t change anything on the caregiver profile.

Call initiation for caregiver with statuses activated and deactivated results in the phone call to provided phone number, but the caregiver is not asked for consent.
