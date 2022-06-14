# Providers

At least one provider needs to be configured in order for call flows to be run. This is applicable even for the test runner. To access providers page, the admin user should click “Providers” button on the "Call flows" page:

[[/uploads/cf5.1.png]]

## Minimal configuration required

An IVR provider’s name and any Spring beans that are required for the call flow are required. These two parameters are sufficient to test callflows, for INBOUND flows only.

### Spring Beans

Spring beans are the key concepts of the Spring Framework. These are backbone elements of the application that are managed by the Spring IoC container. More information can be found here:

* https://docs.spring.io/spring-javaconfig/docs/1.0.0.M4/reference/html/ch02s02.html
* https://www.tutorialspoint.com/spring/spring_bean_definition.htm
* https://docs.spring.io/spring-javaconfig/docs/1.0.0.m3/reference/html/creating-bean-definitions.html

Each Spring Bean has assigned a unique identifier that can be used in the scope of the Call Flow module (the id can be found in the code spring application context definition). 

To use the Spring beans in the call flow you need to place the information about bean in the `Injected services map` in the scope of Call Flow provider configuration. This field stores a map of services that can be injected in IVR templates. Key is the name used in Velocity, Value is the id of Spring Bean you need. For instance:

	"patientService:patientService,cflPersonService:cflPersonService,personService:personService,messagesService:messages.messagingService,openmrsContext:context,patientTemplateService:messages.patientTemplateService"

Next in the IVR template, you can use the key as a reference to the service injected by Spring.

## Outbound call configuration

Enter a name for the configuration and relevant services.

[[/uploads/cf5.2.png]]

The outgoing call URI template is used to communicate with your IVR provider for outbound calls. If you have only inbound calls, this field can be left blank.

For a IVR provider like voxeo, this URL is takes the form:

	http://api.voxeo.net/SessionControl/4.5.41/CCXML10.start?tokenid=TOKEN&numbertodial=[phone]&jumpTo=[internal.jumpTo]&callId=[internal.callId]&phone=[phone]
	
Replace the TOKEN with the outbound dialling token provided by voxeo.

**Note:** For outbound calls to work, ensure that your IVR provider can hit successfully the URL that you include in the outgoing call URI template.

If IVR provider demands the request to be sent with headers and parameters embedded in body of the request, POST method of outgoing call HTTP should be selected.

[[/uploads/cf5.3.png]]

You need to populate POST header parameters and POST parameters fields based on the IVR provider.

If you register test users in the system, that URL will take precedence over the outgoing call URI template. This can be used for testing call flows with simulators even in a production server without affecting other callers of the application.

## Call queueing

The "Call flow" module comes with call queuing support.

[[/uploads/cf5.4.png]]

To enable this, first identify the number of calls allowed at a time in your contract with yourIVR provider.

For example, if 200 active calls are allowed to be active at the same time, identify the percentage (%) of calls that you want to allocate for outbound dialling. If 70% of your active calls is outbound calls, then set the call limit as 140 (70% of 200). The retry secs ensures that in case the limit is hit, the call flows module will queue the call and attempt to retry call for the configured retry attempts after the configured retry secs.

If all retry attempts are exhausted, you can also determine whether the call should still be made (possibly at additional cost that you might incur, depending on your contract with your IVR provider) or should the call fail. Making or declining the call is controlled by the last parameter„”Call after all retry attempts”. By default this should be checked.

**Attention:** For call queueing to work correctly, you need to use CCXML renderer either by itself or in association with the VXML renderer. This is because the CCXML renderer is responsible for providing the correct upto-date state of every call in the system and identifying this number at real time. It’s critical to know whether the call should be queued or not.

## Deleting providers

To delete a provider configuration, open the relevant provider and click on the x icon right to the configuration. 

[[/uploads/cf5.5.png]]

This activity needs to be confirmed.

[[/uploads/cf5.6.png]]

Be aware that at least one provider is required in order for calls to be tested either with the test runner or with a simulator.
