# Managing Visits

The Access to the “Visits” module is available from the patient’s dashboard:
* dedicated widget
* general actions panel

[[/uploads/vis2.1.png]]

The user is redirected to the "Manage Visits" page, where a table with scheduled visits is available. This table provides brief information about visits in the past and in the future, including: 

* Planned Date, 
* Actual Date, 
* Time, 
* Location, 
* Type, 
* Status. 

The "Schedule Visit” button is available as well. It redirects to the page allowing to schedule a new visit. 

[[/uploads/vis2.2.png]]

## Scheduling a new visit

As mentioned, the “Schedule Visit” button redirects to the "Schedule Visit" page. 

The "Planned date" field consists of a date picker (allowing to choose the past date and the future as well). The rest of the fields to set: "Visit time", "Visit location" and "Visit type" are dropdown type. 

Visit date and visit type are required to successfully schedule a visit. 

The “Save” button causes scheduling a visit and the “Cancel” button redirects back to the "Manage Visit" page without scheduling any visit.

[[/uploads/vis2.3.png]]

### Planned date

This field includes the date picker allowing to choose the date for the visit the user wants to schedule. It is allowed to schedule visit in the past.

[[/uploads/vis2.4.png]]

### Visit time

The "Visit time" specifies the time of day for a scheduled visit. The user can choose one of the available visit times from the dropdown list.

The list of available visit times is customizable (check the “Editing visit times” chapter in the [[“Administration” section|Visits-Administration]].

This field is optional.

Available visit times:

[[/uploads/vis2.5.png]]

### Visit location

The "Visit locations" specify places for scheduled visits. The user can choose one of the available visit locations from the dropdown.

The locations list is customizable and includes locations with a visit tag. For more information check the “Editing visit location” chapter in the [[“Administration” section|Visits-Administration]].

This field is optional.

Exemplary locations:

[[/uploads/vis2.6.png]]

### Visit types

A visit can have one of three visit types: follow-up, sputum collection, medicine refill.

More information about visit types presented below can be found in the [[visit notes section|Visits-Notes]].

[[/uploads/vis2.7.png]]

Visit types can be added, edited and removed. For more information check the “Managing visit types” chapter in the [[“Administration” section|Visits-Administration]].

## Editing a scheduled visit

To edit a scheduled visit, the user needs to click on the "pen" icon in the row of a chosen visit. After clicking on the icon, the user is redirected to the "Edit Visit" page. 

Elements available on this page are similar to those in the scheduling visit page. Additional element is the dropdown with visit status. Visit date, visit type and visit status are required.

The “Save” button causes saving provided changes and “Cancel” button redirects back to managing visits page without changes.

[[/uploads/vis2.8.png]]

### Visit statuses

A visit can have one of three statuses: SCHEDULED, OCCURRED and MISSED. After scheduling a visit it is initially set to SCHEDULED. Visit status can be changed to OCCURRED manually or by entering a visit note (see the [[visit notes section|Visits-Notes]] for details). 

The status changes to MISSED automatically after one day passes from the date of the scheduled visit,  if the doctor didn't set the status to OCCURED. The number of days that must pass before the status changes automatically can be customized by the Application administrator.

Statuses can be added, changed and deleted by the Application administrator (see “Visits statuses” chapter in [[“Administration” section|Visits-Administration]]).

[[/uploads/vis2.9.png]]

Visit can also be changed to OCCURED by adding a visit note (see the [[visit notes section|Visits-Notes]] for details)

[[/uploads/vis2.10.png]]

## Deleting a scheduled visit

To delete a scheduled visit you need to click the “x” icon in the row of the visit you want to remove.

[[/uploads/vis2.11.png]]

After clicking the “x” icon, the confirmation dialog with “NO” and “YES” buttons is displayed.

[[/uploads/vis2.12.png]]
