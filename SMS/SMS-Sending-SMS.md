# Sending SMS

## Send a test SMS

In order to send a test SMS message using the OpenMRS user interface, follow the instructions below.

First, from the "SMS" panel, click the “Send” button

[[/uploads/sms2.1.png]]

* Select which configuration you want to use – each configuration represent an SMS provider configured in the system.
* Select your delivery time from presented options – it is possible to set a delay.
* Enter the phone number(s) you want to use, separated by a comma. The format of the number (i.e. whether to include a leading zero) depends on the provider.
* Enter the message body to be sent. 
* Add custom parameters field to override or add lacking provider’s settings. It’s non-mandatory and admissible in a form key:value, for example: parameter:test.
* Click on the Send button.

[[/uploads/sms2.2.png]]

Following these steps should result in text messages being sent to the specified recipients. You can check the status of each message delivery in the SMS Logs.

**Note:** message body field can be limited json file containing templated. Sending SMS with special signs depends on provider’s settings. More information available in [[SMS Settings|SMS-Settings]].
