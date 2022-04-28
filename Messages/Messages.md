# Messages module

## Table of contents

##### Messages - Application user

* [Introduction](#introduction)
* [Messages - Patient](#messages---patient)
	* Messages types
* [Messages functionalities - Patient](#messages-functionalities---patient)
	* Calendar overview - Patient
		* Page content
			* Calendar settings
			* Displayed messages
			* Filtering
			* Tabs
			* Action buttons
	* Manage messages - Patient
		* Page content
			* Best contant time
			* Time zone
		* Edit messages
			* Page content
			* Setting available message types
			* Setting adherence report daily
			* Setting adherence report weekly
			* Setting adherence feedback
			* Setting health tips
			* Setting visit reminder
	* Scheduling messages - step by step
		* Step 1 - Patient dashboard
		* Step 2 - Calendar overview
		* Step 3 - Manage messages, best contact time
		* Step 4 - Edit messages
	* Status and consent
* [Messages - Caregiver](#messages---caregiver)
	* Messages types
* [Messages functionalities - Caregiver](#messages-functionalities---caregiver)
	* Calendar overview - Caregiver
		* Page content
			* Calendar settings
			* Displayed messages
			* Filtering
			* Tabs
			* Action buttons
	* Manage messages - Caregiver
		* Page content
			* Best contact time
			* Time zone
		* Edit messages
		
# Messages - Application user

## Introduction

Connect for Life allows sending messages to the phones of patients and caregivers. The system administrator defines the type and content of those messages according to the specific needs. The message schedule for each patient and their caregiver is configurable adjustable to the individual treatment plan.

The Messages module is an outreach module. It facilitates staying in touch with patients and encouraging them to take care of themselves throughout the therapy with regularly sent messages like pill reminders, visit reminders, or adherence reporting. 

All of the message types can be scheduled for patients and their caregivers (or other related persons), both as interactive voice response calls (IVR) or SMS messages. When and how the messages types are sent is defined in a call flow. The Messages module interacts with the Callflow module in order to achieve that.

## Messages - Patient

### Message types

Each patient who is registered in the system can receive a set of configured messages of different types and content. Connect for Life allows both: using pre-configured messages already implemented in the application and creating new message types when required. 

The Connect for Life distribution comes with predefined messages types:

- **Adherence report daily** - its purpose is to daily check with the patient whether they have taken the prescribed medication and to remind them about doing so.
- **Adherence report weekly** - its purpose is to weekly check with the patient whether they have taken the prescribed medication and to remind them about doing so
- **Adherence feedback** - informs about the Patient’s compliance with their medication schedule based on the answers provided to the adherence daily and adherence weekly reports.
- **Visit Reminders** - informs about an upcoming visit scheduled for the Patient in the medical facility. The message reminds a Patient about the date, the time, and the location of the appointment.
- **Health Tips** - empower Patients, motivate them while on treatment, and help them to gain knowledge on a variety of topics like disease awareness, the importance of therapy compliance, and healthy eating. The list of message types shown in implementation can be reduced or extended by the system administrator.

For every particular patient, there is a possibility to modify the following parameters of received messages:

- **Service type** - allows selecting whether the message is delivered via IVR call or SMS. 
**Note:** To deactivate the given message type for a selected patient completely, please select the “Deactivate service” option here.
- **Frequency of the message** - allows setting how frequently the given message type is delivered, for example daily, weekly, or monthly. Messages scheduled on a monthly basis are scheduled for the first chosen weekday of the month.
- **Week day of delivering a message** - allows selecting on which days in the week a given message type will be sent to the Patient. Days can be checked and unchecked. 
- **Start of messages** - allows picking the initial date for sending a given message type for a Patient. The default setting is Today. 
**Note:** To start sending messages to Patients, please also make sure that their status in the system is set to “Active”. 
- **End of messages** - allows defining when the given message type is no longer sent to the Patient. The messages can stop after a fixed number of times or on a certain date or can have ‘no end date’.
- **Health tips categories** - it is the parameter specific for health tips message type. It allows selecting topics for health tips sent to the Patient.

The above parameters are adjustable manually for every particular patient’s messages if needed. To make the process of creating a message schedule for a patient faster, Connect for Life offers an option to use a default message schedule, which can be defined by the system admin. The default message schedule allows applying the same message settings to all the Patients registered in the system at once. 

**Note:** If the Caregiver is enabled for a Patient, the same settings need to be configured for each Caregiver of the Patient.

## Messages functionalities - Patient

### Calendar overview - Patient

This Calendar Overview screen displays all the scheduled messages regarding a selected Patient. The first tab of the Calendar, which is selected by default, shows all the messages sent directlyto the Patient. If the Patient has Caregivers, their message schedules regarding this Patient are placed in the following tabs of the Calendar. 

[[/uploads/mes1.png]]

#### Page content

##### 1. Calendar settings

* It's possible to set the displayed period to a month, week or day.
* The default time frame displayed in the calendar is a month.
* The current month is displayed by default.

##### 2. Displayed messages

* The calendar is always empty before saving any message on the Manage Messages page.
* When the messages are already saved and scheduled, they appear in the calendar as tiles.
* Every tile contains information about the message type and the message’s result indicator. 
* The result indicator notifies whether the message has been already received by the patient (green icon), missed (red icon), or scheduled in the future (grey icon).
* The messages scheduled for a Patient whose status is deactivated appear as greyed out.
* The time of delivering the message is always displayed above the name of the message type in the tile.

##### 3. Filtering

* The filtering feature is placed on the right side of the calendar.
* It allows selecting message types that will be displayed on the calendar.
* To be able to see a particular message type on the calendar, make sure that its checkbox in the filtering panel is checked. To hide a particular message type from the calendar, uncheck its checkbox.
* Checkboxes for all available message types are checked by default.

##### 4. Tabs

* In the Calendar Overview page for Patient, there might be more than one tab available.
* If the Patient has a Caregiver registered in the system, there will be additional tabs in the Calendar Overview page to display the message schedule for each Caregiver separately.
* There are no additional tabs displayed if the Patient has no registered Caregiver or the Caregiver functionality is disabled.

##### 5. Action buttons

* Manage messages button navigates to the screen where the message schedule can be altered. It is further described in the next section.

### Manage messages - Patient

Manage Messages provides an overview of the message schedule in the form of a table. The table depicts persons and Caregivers if added. On this page, it is possible to edit the message schedules for Patients and Caregivers.

#### Page content

##### Best contact time

The user can set the best contact time for a Patient and their Caregivers (if enabled). A default best contact time is set by the application administrator. 

The purpose of best contact time functionality is to establish the exact time of delivering scheduled messages to Patients and Caregivers. If both call and SMS are scheduled for the same day, both should be received at the same time. If different message types are scheduled at the same time eg. an adherence report daily and a health tip, they will be played in the same call or send as text at the same time.

##### Time zone

The Time zone is depicted in a 24-hour format and is customizable for the application administrator. This best contact time is displayed below the patient/caregiver header on the Calendar Overview page, Manage messages page, and Messages settings page.

[[/uploads/mes1.1.png]]

The message schedule as well as the best contact time are always displayed in the Time zone set for the system by the application administrator. If you preview the data from the location using a different time zone than the one set for the system, the notification is presented in the Calendar Overview, Manage message pages. Exemplary notification:

[[/uploads/mes2.png]]

#### Edit messages

##### Page content

The Edit messages page contains information about each patient’s message schedule. Every message type needs to have its parameters set appropriately to initiate the process of delivering this message to the Patient. If the fields like servicetype, frequency, start or end date, etc. are not filled, the message won’t be scheduled nor sent to the Patient. The start date of messages setting is set to the Patient’s registration day by default. The default values for the other parameters are set by application admin.

##### Setting available message types

The list of available message types is shown on the left pane. Every tab in this pane allows configuring the settings for the patient. The application administrator can define default values for the settings of every message type.

##### Setting adherence report daily

The basic usage of this service is sending a reminder about taking pills and gathering info about the regularity of taking prescribed medication on a daily basis. The feedback is delivered either via an IVR call or SMS. Users can check on which days those messages go out to the Patient or Caregiver. 

The values to be defined for the patient are: 

* Service type: IVR, SMS or deactivate the service for this patient. If the message is sent via IVR, the patient can report pill intake by pressing a number on the phone keypad. This is called adherence reporting and the responses from the patient are shown as a graph on the patient dashboard.
* Days to deliver the message to the patient: days can be checked or unchecked 
* Start of messages: the default setting is today.
* End of messages: the messages can stop after a fixed number of times or on a certain date or can have ‘no end date’.

If Caregivers are enabled, the same settings need to be configured for each Caregiver of the patient.

Parameters to set:

[[/uploads/mes3.png]]

##### Setting adherence report weekly

The basic usage of this service is sending a reminder of taking pills and gathering info of regularity of taking prescribed medication on a weekly basis. The feedback is delivered either via an IVR call or SMS. Users can check on which day of the week those messages are sent to the Patient or Caregivers. 

The values to be defined for the patient are: 

* Service type: IVR, SMS or deactivate the service for this patient. If the message is sent via IVR, the patient can report pill intake by pressing a number on the phone keypad. This is called adherence reporting and the responses from the patient are shown as a graph on the patient dashboard. The adherence is reported as ‘yes’ or ‘no.
* Days to deliver the message to the patient: days can be checked or unchecked 
* Start of messages: the default setting is today.
* End of messages: the messages can stop after a fixed number of times or an on a certain date or can have ‘no end date’.

The daily and weekly adherence reports are defined to allow the configuration of a schedule in which the patient reports daily on the pill intake for the first month (service is ended after 28 times) and weekly reporting is defined as of month 2.

If Caregivers are enabled, the same settings need to be configured for each caregiver of the patient.

Parameters to set:

[[/uploads/mes4.png]]

##### Setting adherence feedback

This service is used to give feedback to Patients about their compliance with the medication schedule based on the adherence they have reported. A motivational message can be added to the feedback. For instance: the ‘Adherence Report Daily’ is activated for a patient. The patient receives a call every day and reports every time they have taken the medication. At the end of the week, the adherence feedback message will tell the patient, their adherence is 100% and they are doing fantastic.

Adherence feedback messages can be sent weekly or monthly. Messages scheduled on a monthly basis are scheduled for the first chosen weekday of the month.

The calculation of the adherence is done based on the patient responses to the adherence report daily call and presented to the Patient or Caregivers with encouragement to continue taking their medicine correctly. The adherence in the current period (a week of the given month) can be compared to the previous period to provide feedback on whether the adherence is rising, falling, or stable.

For adherence feedback three elements are calculated and presented in the message:

* Adherence level – the number of positive answers provided during a week  presented in percentages
* Adherence trend – comparison adherence of levels from the last period and the period before
* Benchmark period – number of days for which the adherence level is calculated.

**Default calculation basis:**

* Adherence level:
	* 90% ≤ of positive answers - HIGH
	* 70%-90% of positive answers - MEDIUM
	* ≤ 70% of positive answers - LOW
* Adherence trend:
	* Over 5% less of positive answers in comparison to the previous time period – FALLING
	* Between 5% less and 5% more of positive answers in comparison to the previous time period – SAME
	* Over 5% more of positive answers in comparison to the previous time period – RISING

**Benchmark period:**

* 7 days

All of the above calculation bases are customizable by the Application administrator

**Note:** adherence feedback can sometimes vary between patients and their caregivers. It is because the results are calculated based on their own respective answers which may differ.

*Example:*

A new patient is registered and activated. Adherence report daily via call IVR is scheduled for every day of the week. The patient receives all of the scheduled messages for the whole week and gives positive answers for adherence report daily for seven days. With 100% positive answers the patient will get an adherence feedback message with a “high” adherence level and “same” adherence trend. Next week the patient receives all of the scheduled messages as well but gives one positive answer and six negative answers. The adherence level is now ~14% -that means that adherence feedback compared to the previous one should include “low” adherence level and “falling” adherence trend. 

Parameters to set:

[[/uploads/mes5.png]]

##### Setting health tips

Health tips messages empower Patients or Caregivers, motivate them while on treatment, and help to gain knowledge on a variety of topics like disease awareness, the importance of therapy compliance, and healthy eating. This message type contains useful hints on health-related topics organized into categories. Each health tip provides a Patient with one piece of advice. Every Patient can receive a personalized set of health tips from selected categories. 

The application users select the relevant categories from the dropdown list. A health tip is sent from every category alternatively. Health tips are only played once. When all health tips are played, the patient will no longer receive these messages.

During an IVR call, the patient can be asked whether they liked the health tip that was played. The responses are stored in the database.

Available Health tips categories:

* Contact Tracing
* Caregiver
* Side Effect
* Treatment
* Prevention
* Spread

Parameters to set:

[[/uploads/mes6.png]]

##### Setting visit reminder

A Patient can receive a message whenever they have an upcoming visit scheduled in the medical facility. 

The message reminds a Patient about the date, the time, and the location of the appointment. 

By default, Visit reminders are scheduled 7 days and 1 day before a planned visit. The Visit reminder message uses data from the Visit module.

Parameters to set:

[[/uploads/mes7.png]]


### Scheduling messages - step by step

This section explains in detail how to schedule messages for a Patient for the first time when their message schedule is created. 

[[/uploads/mes8.png]]

#### Step 1 - Patient dashboard

[[/uploads/mes9.png]]

In the Patient Dashboard page, select Messages link in the right General Actions menu. The link navigates to the Calendar Overview page.

#### Step 2 - Calendar overview

[[/uploads/mes10.png]]

In the Calendar Overview page, click the Manage Message button. The button navigates to the Manage Messages page.

#### Step 3 - Manage messages, best contact time

[[/uploads/mes11.png]]

On the manage messages page, the Best Contact Time is chosen from the time picker (1.). It is important to click the “Save” button (2.) before changing the page to save the chosen contact time.

The default settings of the implementation are shown as long as no specific patient schedule is saved. 

**Note:** No messages are sent until a Patient’s schedule is saved. The application users can decide to just save the default settings for this patient. Or, if the patient requires a different schedule for a specific message type, theapplication users can click the pen icon on the right to edit the settings. 

Pen icons navigate to the messages settings (3.). Icons are placed accordingly, so to set adherence report weekly the user should click the pen icon in the adherence report weekly row.

#### Step 4 - Edit messages

[[/uploads/mes12.png]]

From this page, the user can set desired settings for the chosen message type.

To navigate between message types, the panel on the left (1.) or the “Next” button (2.) can be used. “Save” button (2.)saves settings from all of the messages types and navigates the user to the Calendar Overview, where all of the set services are displayed. 

**Note:** It’s not possible to save settings if at least one of the services is marked with a red indicator –it means that required fields are missing and need to be completed.

The “Cancel” button(3.) doesn't save the settings and navigates the user to the Manage Messages page.

*Example:*

A doctor wants to set a Health tip message for a Patient and the Adherence report weekly message for their Caregiver. A Health tipfor the Patient should be sent from Monday to Thursday via call at 7 pm. The Adherence report weekly for the Caregiver should be sent every Friday via IVR call at 8:30 am.

Steps to achieve this:

1. Open the Patient Dashboard.
2. Click the “Messages” link in the General Actions menu on the right side of the Patient Dashboard.
3. On the Calendar Overview page click the “Manage Messages” button.
4. Choose 19:00 as the Best Contact Time for the patient. 
5. Choose 8:30 as the Best Contact Time for the Caregiver. 
6. Click the “Save” button.
7. Click the pen icon in the row where the Health tip data are displayed.
8. Fill out the form for a Health tip for the Patient as follows:
	* Select  “Call” as the service type.
	* Select the Frequency of delivering messages to “Daily”.
	* Select “Monday”, “Tuesday”, “Wednesday”, “Thursday” as the week days of delivering a message.
	* Select a Start date from the date picker.
	* Select the categories of Health tips to be delivered from the dropdown.
	* Select the End date from the date picker.
9. For the Caregiver select “Deactivate service” in the Service type section of Health tip message type.
10. Click the Adherence report daily section in the left menu panel of the Edit Messages page.
11. For the Patient select “Deactivate service” in the Service type section of the Adherence report weekly message type.
12. Fill out the form for the Adherence report weekly for the Caregiver as follows:
	* Select “Call” as the service type.
	* Select “Friday” as the week day of delivering a message.
	* Select a Start date from the date picker.
	* Select an End date from the date picker.
13. Go through the rest of the message types and check the “Deactivate” radio button for the Patient and caregiver for each one of them.
14. Click on the “Save” button to save all the changes. 

This will result in the services being configured for the patient & caregiver pair and will now start running.

### Status and consent

To make sure that messages are received by the person, the status of this person should be “Activated”. The status is shown in the header. If the person’s status is “No consent” or “Deactivated” messages will be scheduled, but not sent.

The concept of consent is implemented so that neither Patients nor Caregivers receive unwanted messages. The requirement of obtaining consent before sending messages can be enabled or disabled by the Application administrator. Newly registered Patients or Caregivers have a “No consent” status set by default. 

To obtain consent, a doctor initiates a phone call by clicking “Initiate call” in the general actions panel. The call is initiated immediately and allows theperson to provide (or deny) consent to receive messages. 

In case of providing consent, the person’s status changes to “Activated”. In the other case, the status remains “No consent”.

If the Application administrator disables the consent feature, the doctor changes manually the Patient’s or Caregiver’s status from “Deactivated” to “Active” with no additional confirmation required from them.

## Messages - Caregiver

### Message types
Each Caregiver who is registered in the system can receive a set of configured messages of different types and content. Connect for Life allows both: using pre-configured messages already implemented in the application and creating new message types when required. 

The Connect for Life distribution comes with predefined messages types:

* **Adherence report daily** - its purpose is to daily check with the Caregiver whether they have taken the prescribed medication and to remind them about doing so.
* **Adherence report weekly** - its purpose is to weekly check with the Caregiver whether they have taken the prescribed medication and to remind them about doing so
* **Adherence feedback** - informs about the Caregiver’s compliance with their medication schedule based on the answers provided to the adherence daily and adherence weekly reports.
* **Visit Reminders** - informs about an upcoming visit scheduled for the Caregiver in the medical facility. The message reminds a Caregiver about the date, the time, and the location of the appointment.
* **Health Tips** - empower Caregivers, motivate them while on treatment, and help them to gain knowledge on a variety of topics like disease awareness, the importance of therapy compliance, and healthy eating. The list of message types shown in implementation can be reduced or extended by the system administrator.

For every particular Caregiver, there is a possibility to modify the following parameters of received messages:

* **Service type** - allows selecting whether the message is delivered via IVR call or SMS. 
**Note:** To deactivate the given message type for a selected Caregiver completely, please select the “Deactivate service” option here.
* **Frequency of the message** - allows setting how frequently the given message type is delivered, for example daily, weekly, or monthly. Messages scheduled on a monthly basis are scheduled for the first chosen weekday of the month.
* **Week day of delivering a message** - allows selecting on which days in the week a given message type will be sent to the Caregiver. Days can be checked and unchecked. 
* **Start of messages** - allows picking the initial date for sending a given message type for a Caregiver. The default setting is Today. 
**Note:** To start sending messages to Caregivers, please also make sure that their status in the system is set to “Active”. 
* **End of messages** - allows defining when the given message type is no longer sent to the Caregiver. The messages can stop after a fixed number of times or on a certain date or can have ‘no end date’.
* **Health tips categories** - it is the parameter specific for health tips message type. It allows selecting topics for health tips sent to the Caregiver.

The above parameters are adjustable manually for every particular Caregiver’s messages if needed. To make the process of creating a message schedule for a Caregiver faster, Connect for Life offers an option to use a default message schedule, which can be defined by the system administrator. The default message schedule allows applying the same message settings to all the Caregivers registered in the system at once. 

**Note:** If the Patient has more than one Caregiver, the appropriate message settings should be configured for each of them. 

## Messages functionalities - Caregiver

### Calendar overview - Caregiver

The Caregiver’s Calendar Overview screen displays all the scheduled messages that a Caregiver receives about each of their Patient. The message schedule for each Patient is stored in a separate tab visible on the Calendar Overview screen. A Caregiver can have multiple Patients assigned.

[[/uploads/mes13.png]]

#### Page content

##### 1. Calendar settings

* It's possible to set the displayed period to a month, week or day.
* The default time frame displayed in the calendar is a month.
* The current month is displayed by default.

##### 2.Displayed messages

* The calendar is always empty before saving any message in the Manage Message page.
* When the messages are already saved and scheduled, they appear in the calendar as tiles.
* Every tile contains information about the message type and the message’s result indicator. 
* The result indicator notifies whether the message has been already received by the Caregiver (green icon), missed (red icon), or scheduled in the future (grey icon).
* The messages scheduled for a Caregiver whose status is deactivated appear as greyed out.
* The time of delivering the message is always displayed above the name of the message type in the tile. 

##### 3. Filtering

* The filtering feature is placed on the right side of the calendar.
* It allows selecting message types that will be displayed on the calendar.
* To be able to see a particular message type on the calendar, make sure that its checkbox in the filtering panel is checked. To hide a particular message type from the calendar, uncheck its checkbox.
* Checkboxes for all available message types are checked by default.

##### 4. Tabs

* In the Calendar Overview page for Caregiver, there might be more than one tab available.
* If the Caregiver has multiple Patients, there will be additional tabs in the Calendar Overview page to display the message schedule for each Patient separately.
* There are no additional tabs displayed if the Caregiver has only one Patient.

##### 5. Action buttons

* Manage messages button navigates to the screen where the message schedule can be altered. It is further described in the next section.

### Manage messages - Caregiver

Manage Messages provides an overview of the message schedule in the form of a table. The table depicts all the Caregiver’s Patients. On this page, it is only possible to edit a Caregiver’s Best Contact Time if needed. The Caregiver’s message schedule for each Patient can’t be edited on this page. It is because the message schedule for both Patient and their Caregiver(s) should be set and edited in the **Patient’s Manage Message** page. 

#### Page content

##### Best contact time

The user can set the best contact time for a Caregiver. A default best contact time is set by the application administrator. 

The purpose of best contact time functionality is to establish the exact time of delivering scheduled messages to Caregivers. If both call and SMS are scheduled for the same day, both should be received at the same time. If different message types are scheduled at the same time eg. an adherence report daily and a health tip, they will be played in the same call or send as text at the same time. 

[[/uploads/mes14.png]]

##### Time zone

The Time zone is depicted in a 24-hour format and is customizable for the application administrator. This best contact time is displayed below the Caregiver/caregiver header on the Calendar Overview page, Manage messages page, and Messages settings page.

The message schedule as well as the best contact time are always displayed in the Time zone set for the system by the application administrator. If you preview the data from the location using a different time zone than the one set for the system, the notification is presented in the Calendar Overview, Manage message pages. Exemplary notification:

[[/uploads/mes15.png]]

#### Edit messages

It is not possible to edit Caregiver’s message schedule in Caregiver’s Manage Message. The messages for the Caregiver regarding a particular Patient should be edited in this Patient’s Manage Message screen. 
