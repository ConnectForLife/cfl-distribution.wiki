# Sending an Ad Hoc Message

This page allows you to send ad hoc messages and define the content of built-in SMS and Calls that will be sent to the target patient population. 

To access the “Ad hoc Message” page, you need to select the “System Administration” and click the ‘Advanced Administration’. In the legacy UI, navigate to 'Ad hoc message' link in the ‘CFL Module’ section.

[[/uploads/adhoc-1.png]]

[[/uploads/adhoc-2.png]]

[[/uploads/adhoc-3.png]]

You will be then redirected to the “Ad hoc message” page.

[[/uploads/adhoc-4.png]]

## Parameters

In the parameters section you have to define when and what message you want to send. 

First you have to define when you want to send the message. Choose a date from the date picker and time by using the time slicers

[[/uploads/adhoc-5.png]]

For channel you can pick sms and/or call.

For call you need to pass the call Flow name of the message voicefile. This file will then be used for the call.

For SMS you need to input the text using velocity template

[[/uploads/adhoc-6.png]]

## Target Patients

Generally, there shall be 3 types of filters (from backed perspective, from user's perspective there shall be no difference)
1.  Filters on Patient fields, e.g.: gender, date of birth
    *   Configurable via global parameter
2.  Filters on any Person Attribute, e.g.: Regimen ('Vaccination program'), LocationAttribute
    *   Configurable via global parameter
3.  Special, calculated filters, e.g.: Number of received dosages (related to Regimen, calculated based on occurred visits of visit type configured by special global parameter, the parameter defines vaccination process - how many dosages, what visits, during which visit a vaccination is done)

In case a selection is chosen, the following options should be there (all optional, can be combined):

*   Country
*   Site location
*   Regimen
*   Number of received dosages
*   Gender
*   Minimum age
*   Maximum age

[[/uploads/adhoc-7.png]]
