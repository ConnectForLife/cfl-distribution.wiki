# How add and configure program widgets

Programs widget is displayed on the patient's dashboard. The widget displays all available programs in our system to which
the patient can be enrolled. It can be enabled, disabled, edited or deleted via related app definition (System Administration -> Manage Apps).  

If the patient is not enrolled to a program yet, then next to the program name ENROLL button will be visible. After clicking this button
user is redirected to the appropriate program form.

If patient is already enrolled to the program and patient program is still active then next to the program name two 
icons will be visible. Pencil icon to the edit the details of program and cross icon to the discontinuation a program. 

Apart from these two icons, if patient has an active program, label with start date and 'Current' text will be visible e.g.
20.Jan.2022 - Current. If patient's program is completed then label with start and stop date and pencil icon are visible. Clicking pencil icon user is redirect to the program form where treatment history is available. When the user adds a new treatment for a patient then program is re-activated.

## How to configure everything to work properly?

1. Add new program to the system. 
   1. Go to the System Administration -> Advanced Administration -> Manage Programs -> Add a new program
   2. Fill in the required fields (name of the program will be needed in one of the next steps) and click Save.
2. Add proper app definition.
   1. Go to the System Administration -> Manage Apps -> Add App Definition.
   2. Fill in App ID and Definition fields. Example below:
      1. App ID: ```cfl.programsWidget```
      2. Definition:
```
{
   "id":"cfl.programsWidget",
   "instanceOf":"coreapps.template.dashboardWidget",
   "description":"Programs widget",
   "order":3,
   "extensions":[
      {
         "id":"cfl.programsWidget",
         "extensionPointId":"patientDashboard.firstColumnFragments",
         "extensionParams":{
            "provider":"cfl",
            "fragment":"dashboardwidgets/program",
            "fragmentConfig":{
               "icon":"icon-stethoscope",
               "label":"Programs widget",
               "programMapList":[
                  {
                     "name":"Program_1_Name",
                     "programFormUuid":"c1ca8706-dc62-4c8c-939f-92ae833079bc",
                     "discontinuationFormUuid":"eb9e853b-876d-4197-8538-f87c6f69051e",
                     "enterModeOnly":true
                  },
                  {
                     "name":"Program_2_Name",
                     "programFormUuid":"ad796f8c-b966-11eb-9ad8-0242ac120002",
                     "discontinuationFormUuid":"39258edb-92c5-11eb-bf66-0242ac120002",
                     "enterModeOnly":false
                  }
               ]
            }
         }
      }
   ]
}
```

The most important part of above configuration is 'programMapList' section. There are three properties:  

`name` - the name of a program we added in point 1.

`programFormUuid` - the uuid of form related to the program. This uuid is available at the beginning of the related html form  

`discontinuationFormUuid` - the uuid of form related to the discontinuation program

`enterModeOnly` - after enrolling the patient to the program there is an option to edit the form from patient dashboard 
clicking pencil icon. This flag determines if user is redirected to form in enter or edit mode. 
Default behaviour should be redirecting user to form in edit mode but because of some specific requirements it is also possible 
to redirect to enter mode

If we add a new program to the system we have to update this app definition by simply adding configuration for the new program:
```
{
   "name":"New_program_name",
   "programFormUuid":"Uuid_of_form_related_to_the_new_program",
   "discontinuationFormUuid":"Uuid_of_form_related_to_the_new_discontinuation_program"
 }
```

Additional notes: 
1. If we add a new program then programs widget app definition must be updated with the new configuration of the newly added program, otherwise patient's dashboard page will not load successfully.
2. Each program should consist of two forms - main program form and form for program discontinuation.
3. Always make sure that related forms are properly implemented - especially when it comes to all uuid values:
   1. `programFormUuid` and `discontinuationFormUuid` from configuration point to the form uuids (not htmlform uuids!)
   2. program form (htmlform in this case) must have `enrollInProgram` tag in its implementation that points to program uuid. Without this tag patient will not be enrolled to the program
   3. discontinuation form (htmlform in this case) must have `completeProgram` tag in its implementation that point to program uuid. Without this tag patient program will not be completed
   4. at the beginning of each htmlform is `htmlform` tag which includes formUuid, formName, formEncounterType, formVersion - make sure there are correct values set
