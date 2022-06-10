# Searching Feature Guide

## Table of contents

* [Introduction](#introduction)
* [Patient search](#patient-search)
* [Caregiver search](#caregiver-search)

## Introduction

OpenMRS needs a way to access patient and caregiver records. To acquire that, search features for patient and caregiver records are available. Both of them are accessible from the homepage:

[[/uploads/int1.1.png]]

## Patient search

A list of the recent patient searches from this user in the assigned location is displayed in the form of a table with a search feature. The pagination is enabled when more than 15 records are available on the list.

The table provides basic information overview needed to recognize a desired patient.

[[/uploads/int1.2.png]]

When clicking on any field in a row, the user is redirected to the chosen patient dashboard.

The search field allows to filter records by:

* identifier (patient identifier generated and user assigned during registration is used)
* name
* phone number
* ART number.

[[/uploads/int1.3.png]]

[[/uploads/int1.4.png]]

The search feature looks in every mentioned above section (identifier, name, phone number and ART number) for provided input, so if the same sequence is available in more than one section, all fitting records will be displayed.

If the user provides a white space into the search field between words, both words need to be present in one of the fields covered by search. This means that if the user provides for example “John Smith”, those two words have to be present in the name of one patient. 

The “x” button in the search fields deletes input from it and displays the whole list of records.

In the OpenMRS, by default, the search is executed through patients’ IDs and names. The search settings are changeableby admin per implementation (see “Changing search options” chapter in the [[“Admin” section|Patient-and-Caregiver-Interface-Administration]].

## Caregiver search

Find caregiver record page looks very similar: it includes a table and the search feature. 

The table displays information about caregivers in the assigned location: the ID, name and phone number to identify the desired person. 

The pagination is enabled when more than 15 records are available on the list.

[[/uploads/int1.5.png]]

**Note:** If a caregiver on the list was registered as a patient and then added as a caregiver to another patient, his patient ID would be displayed on the “Identifier” column.

The whole rows are clickable and redirect to the chosen caregiver dashboard.

The search feature allows filtering records by:

* Identifier (caregiver identifier generated and assigned during registration is used)
* name
* phone number.

[[/uploads/int1.6.png]]

[[/uploads/int1.7.png]]

The search term is checked against every column of the table, so if the same sentence is available in more than one column, all matching records will be displayed.

During the search, if the user provides the white space into the search field between the words, those words need to be present in any of the fields covered by the search. This means that if the user provides for example, “1D1GC7 Smith”, it will look for all of the caregivers with “1D1GC7” and “Smith” present in any of the fields covered by search.

The “x” button in the search fields deletes input from it and displays the whole list of records.

By default, the search is executed through caregivers’ names. The search settings are changeable by admin per implementation (see “Changing search options” chapter in the [[“Admin” section|Patient-and-Caregiver-Interface-Administration]].
