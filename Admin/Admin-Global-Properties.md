# Managing Global Properties

OpenMRS allows Users to set global properties (without restarting or recompiling the application), which are configuration variables that the User can set via "System Administration". To access, you need to click on „Manage Global Properties”. For accessing it from Advanced Administration,  click the "Advanced Settings” link in the "Maintenance” section. OpenMRS provides a way to add custom configuration in the form of key-value pairs.

More information about Global Properties in the OpenMRS can be found [here](https://wiki.openmrs.org/pages/viewpage.action?pageId=17268820).

* cfl.supportedActorType
* cfl.supportedActorType.actorPosition
* cfl.supportedActorTypeName

These properties are responsible for Caregiver/Patient relationship. „cfl.supportedActorType” property should have the same uuid as Caregiver/Patient relationship. „cfl.supportedActorType.actorPosition” should have value "A” as the caregiver is on "A” side of the relationship. „cfl.supportedActorTypeName” should have value „Caregiver”.

To find a caregiver/caretaker relationship, you need to click "Manage Relationship Types” on Advanced Administration Page in the Person section.

When clicking the link, details about this relationship should be presented. Both sides of the relationship are described(A is to B(Caregiver), B is to A), and the same uuid as in „cfl.supportedActorType” should be shown.

Removing the uuid from „cfl.supportedActorType” property results in not displaying information whether a patient is also a caregiver and a caregiver is also a patient on "Patient" and "Caregiver" dashboards respectively.

* cfl.person.attribute.identifier

This property is responsible for the Person Identifier that is displayed on Caregiver Dashboard. It should be the same as Person Identifier on Person Attribute Management Page. To Get to the Person Attribute Management Page, you need to click “Manage Person Attribute Types” in the Person Section of the Advanced Administration Page.

[[/uploads/admin3.1.png]]

On the Person Attribute Management Page you can see the Person Identifier link.

[[/uploads/admin3.2.png]]

When clicking on the link you should see the uuid which is the same as „cfl.person.attribute.identifier”, If its value is empty, the Caregiver identifier on both Caregiver Overview and Caregiver Dashboard is not shown.

* cfl.reportingui.reports

This property is responsible for managing overview reports (Home Page -> Reports).

* cfl.person.identifier.source

This property is responsible for determining which identifier is shown as a caregiver id. In the Patient section of the Advanced Administration Page, there is a Manage Patient Identifier Sourceslink. After clicking it, [Manage Patient Identifier Sources Page](https://wiki.openmrs.org/display/docs/Administering+Patient+Identifiers) appears. When clicking „display” button near chosen identifier, it’s source page is displayed. The value from the "First Identifier Base” field is the one that should be put in „cfl.person.identifier.source” to make the chosen identifier appear.

* cfl.environment

This property is responsible for determining wheather cfl logo and message "Welcome to Connect for Life" should be shown on login page or not. When value is set to 'Staging' (irrespective of case) logo is hidden and welcome-message is displayed.

* security.allowedFailedLoginsBeforeLockout

This property is responsible for determining Maximum number of failed logins allowed after which user is locked out.

* security.unlockAccountWaitingTime

This property is responsible for determining Amount of time(value should be in mins) user has to wait to get his account unlock after locking it due to multiple invalid username or password.