# SMS events

## SMS module API

The SMS module produces the following events in through the SMS events module:

* Outbound SMS - Retrying
* Outbound SMS - Aborted
* Outbound SMS - Scheduled
* Outbound SMS - Pending
* Outbound SMS - Dispatched
* Outbound SMS - Delivery Confirmed
* Outbound SMS - Failure Confirmed
* Inbound SMS

These are the values of the event subject. The definition of these constants can be found in the following class. A separate module can use these to listen to events published by the SMS module.

## API

The SMS module provides a single service interface for raising Send SMS events in the system. The SMS API will split a single message into multiple messages based on a maximum character count of 160. Each split message will have its own send SMS event raised in the system.

In order to send the SMS the SmsService can be used. Interface for that service was placed below:

	public interface SmsService extends OpenmrsService {
	
		/**
			* This method allows sending outgoing sms messages through HTTP. The configuration specified in the {@link OutgoingSms}
			* object will be used for dealing with the provider.
			*
			* @param message the representation of the sms to send
			*/
		@Authorized(PrivilegeConstants.SMS_MODULE_PRIVILEGE)void send(final OutgoingSms message);
	}
	
The `send` method can be used to send the SMS based on provided configuration by `OutgoingSms` object.

In order to avoid adding a dependency to SMS module the event module can be used, and we can prepare and fire the event (with ` send_sms ` subject) which will be subscribed by SendSmsEventListener (/api/src/main/java/org/openmrs/module/sms/api/event/SendSmsEventListener.java).

SMS event structure expects the following properties:

* “config” - (optional) can be used to specify the name of the configuration, if missing the default configuration will be used (represented as String)
* “recipients” - One or more recipients (represented as List<String>)
* “message” - The content of the message to send (represented as String)
* “delivery_time” - If specified will schedule the message for future delivery using the OpenMRS scheduler (represented as Date)
* “failure_count” - (optional) Internal failure counter (represented as Integer)
* “openmrs_id” - (optional) OpenMRS specific message GUID (represented as String)
* “provider_message_id” - (optional) Provider specific message id (represented as String)
* “custom_params” - Map of custom parameters (represented as ` Map <String, String> `)
