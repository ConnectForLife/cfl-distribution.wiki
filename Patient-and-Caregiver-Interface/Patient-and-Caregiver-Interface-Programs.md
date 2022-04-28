# Programs module

## Introduction

Patients can be enrolled to available programs –that means that they could be taken care of within program, with systemized period of treatment or medication.

## Guide

Access to the "Programs" module is available from the dedicated widget on patient’s dashboard:

[[/uploads/int5.1.png]]

Clicking the "+" icon shows dropdown with available programs. The user can choose the desired program and enroll the patient to it.

**Note:** the "+" icon is not displayed if the patient is enrolled to the program.

[[/uploads/int5.2.png]]

“Enroll” button sends the userto the program page, where the details can be provided:

[[/uploads/int5.3.png]]

This “Enroll” button opens applicable fields, read to fill-in:

[[/uploads/int5.4.png]]

There are a few limitations to mentioned fields while providing information:

* Enrollment date cannot be set to the future 
* Enrollment location can only be the place the user is assigned to
* Program medication consist of set of medication
* Program status:
	* On treatment – implies patient’s active status in the program
	* Not on treatment – implies patient’s non-active status in the program
	* Treatment completed - implies patient’s non-active status in the program

After enrolling patient with “Not on treatment” or “Treatment completed” status, the user will have the possibility to enroll the patient again to the program since those statuses imply participation completion.

**Note:** date of enrolling to the program in this situation will be limited between previous enrollment and performing activity date.

[[/uploads/int5.5.png]]

After enrolling patient to the program with “On treatment” status, the actual program information is displayed and editable by pencil icon. Completed programs information is editable as well:

[[/uploads/int5.6.png]]

**Note:** active program is displayed on the recent position on previous history section as well.

Information about programs enrollment is displayed on the dedicated widget:

[[/uploads/int5.7.png]]

**Note:** patient can be enrolled to only one program at a time –so + icon won’t be available if patient is enrolled.

## Administration

The programs module is administered with the concepts. Those are used for creating programs and, for example, to add/remove medication and statuses. Visit [Concepts OpenMRS wiki page](https://wiki.openmrs.org/display/docs/Administering+Concepts) and [Programs OpenMRS wiki page](https://wiki.openmrs.org/display/docs/Programs) for more information.
