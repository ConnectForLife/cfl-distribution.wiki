# Registration Guide

## Table of contents

* [Introduction](#introduction)
* [Patient registration](#patient-registration)
* [Caregiver registration](#caregiver-registration)

## Introduction

Registering a patient is slightly different from registering a caregiver since their roles in the OpenMRS are not the same. This document guides through both registration processes and explains them briefly.

Buttons redirecting to patient and caregiver registrations are available on the homepage:

[[/uploads/reg1.png]]

## Patient registration

To register a patient, the form needs to be completed. Requested data is sorted into the following sections:

[[/uploads/reg2.png]]

Most of requested data is required to successfully register patient (all required fields are marked accordingly):

* name
	* given
	* family name
* gender
* birthdate
	* exact date
	* estimated years and/or estimated months
* address
	* at least one line
* language
* phone number
* patient location.

While filling out the form, the user is not allowed to skip the required section if it remains empty. It is possible to go back to previous sections though.

The "Name" section includes fields for name, family name (those are required) and optionally middle name.

[[/uploads/reg3.png]]

The "Gender" section consists of one required field where the user can choose applicable gender.

[[/uploads/reg4.png]]

On the "Birthdate" section besides fields to input a specific date, a user can provideestimated yearsor months if the birthdate is not known. Those fields are used in case the exact birthdate is not known, and the user has to estimate the age of the patient. The validation for this section means that input can be provided as a specific date or estimated age. Moreover, input different from numbers is blocked.

[[/uploads/reg5.png]]

On the "Address" section at least one field should be filled in in order to complete patient registration:

[[/uploads/reg6.png]]

The "Language" section contains a dropdown field with implemented languages to choose from.

[[/uploads/reg7.png]]

The phone number is validated based on the country selection. The user must first select a country by clicking the “phone” icon and then provide a number accordingly.  

**Note:** in this input, the “+” sign is not allowed.

[[/uploads/reg8.png]]

[[/uploads/reg8.1.png]]

The "Patient Location" section allows registering the patient into the chosen location available in the implementation. The user can choose it from dropdown.

**Note:** doctor can choose the location he/she is assigned to only.

[[/uploads/reg9.png]]

The "Program" identifiers can be required during the registrationprocess. More information on howto add sections is available in the [[“Administration” chapter|Registration-Administration]]. Below descriptions of exemplary program identifiers.

The program identifier named Aadhar number field is validated to a 12-digit number. This field is not mandatory during the registration process.

[[/uploads/reg10.png]]

The program identifier names ART number field is not validated nor required.

[[/uploads/reg11.png]]

In the "Relatives" section, persons already registered in the OpenMRS (patients and caregivers both) can be added to the patient profile. To add a relative, it’s needed to choose “Caregiver” relationship type from the dropdown and type desired name in the person name field. The OpenMRS will show the list of registered persons, and it’s required to choose the desired person from it.

**Note:** a person has to be chosen from the list, typing the whole name will not result in adding a relative. If no person is added, a validation message is displayed above relationship fields.

**Note:** dropdown on the person name fields shows applicable names of existing patients and caregivers, regardless of which relationship type you choose in the relationship field.

[[/uploads/reg12.png]]

This section is not mandatory.

For a patient added as a caregiver, a caregiver profile will be created and the suitable link will be displayed on the patient's dashboard.

[[/uploads/reg13.png]]

By clicking the “+” icon, the user can add as many relatives' fields as needed. And by clicking “-” the desired relative can be removed from the registration process.

[[/uploads/reg14.png]]

The last section in the "Patient registration form" is the "Confirm" section. On this page all data provided in the form is summarized and the user decides to confirm it or not by clicking the “Cancel” or “Confirm” button.

[[/uploads/reg15.png]]

The “Cancel” button sends to the name section. All of the provided data is still available and ready to correct. All of the sections are available from this point as well. From this point, to exit registration form, the user needs to click the logo on the header or home icon on the breadcrumbs.

The “Confirm” button completes the registration process and sends the user to the dashboard of a newly created patient.

For a newly created patient, the ID is generated and patient status is set to “No consent” by default.

Consent validation can be turned off for the implementation, see the [[administration section|Registration-Administration]] for further information.

## Caregiver registration

Caregiver registration is very similar to patient registration but the form contains fewer sections to fill in.

[[/uploads/reg16.png]]

The behavior of this form corresponds with patient registration form:

* the user cannot skip the required section
* the phone number field is validated to digits between 10-13 of them
* the relatives section behaves in the same way.

The "Name" section includes fields for name, family name (those are required) and optionally middle name.

[[/uploads/reg17.png]]

The "Language" section contains a dropdown field with implemented languages to choose.

[[/uploads/reg18.png]]

The phone number is validated based on the country code. The user must first select a country by clicking the “phone” icon, then provide a phone number accordingly. 

**Note:** In this input the “+” sign is not allowed.

[[/uploads/reg19.png]]

[[/uploads/reg19.1.png]]

[[/uploads/reg19.2.png]]


The "Caregiver location" section allows registering a caregiver into the chosen location available in the implementation. The user can choose it from dropdown.

**Note:** doctor can choose the location he/she is assigned to only.

[[/uploads/reg20.png]]

In the "Relatives" section, persons already registered in the OpenMRS can be added to the caregiver profile. To add a relative, it’s needed to choose relationship type from the dropdown (patient) and type desired name in the person name field. The OpenMRS will show the list of registered persons (patients and caregivers) and it’s required to choose the desired person from it.

**Note:** a person has to be chosen from the list, typing the whole name will not result in adding a relative. If no person is added, a validation message is displayed above relationship fields.

[[/uploads/reg21.png]]

**Note:** if you add a relative patient for a caregiver, remember that selecting a person registered only as a caregiver in the system (and not a patient) won't result in creating a patient profile for this person. 

Creating a patient profile requires much more data, so it is only possible through a patient registration form.

By clicking the “+” icon, the user can add as many relatives' fields as needed. And by clicking “-” the desired relative can be removed from the registration process.

[[/uploads/reg22.png]]

Confirmation section contains a summary of provided information about the caregiver.

[[/uploads/reg23.png]]

The “Cancel” button sends to the name section. Information provided is not removed from the form. From this point, to exit registration form, the user needs to click the logoon the header or home icon on the breadcrumbs.

The “Confirm” button creates a caregiver and navigates to the caregiver dashboard. The ID is generated and assigned.

For a newly created caregiver, the ID is generated and caregiver status is set to “No consent” by default.

Consent validation can be turned off for the implementation, see the [[administration section|Registration-Administration]] for further information.
