# SMS Settings

## SMS provider configuration

In order to use the module to send text messages, you need to configure it to connect to an SMS provider.

To access this page, you need to click the “Settings” button on the "SMS" panel.

[[/uploads/sms3.1.png]]

An SMS service provider is a business entity that provides SMS messaging services but is not a mobile network operator. It
 acts as a middleman between mobile network operators and SMS service users. SMS service providers are also known as SMS
 gateway providers, SMS resellers or SMS brokers. This module was tested with Nexmo and Voxeo, however any SMS provider
 that exposes a REST API should be possible to integrate with this module.

While the module can be used with most SMS providers that support HTTP, a configuration template needs to be defined for a given provider. These templates define multiple technical aspects of configuration, such as interpreting response codes or mapping values to payload fields. 

Regardless of the selected provider, you can define a script to create an automatic response to messages sent to the
 Connect for Life instance. For more information see [Automatic Response Script](#automatic-response-script) section.

In order to use a particular provider, you need to define a configuration template for it.

The module however comes with templates predefine for several popular SMS providers, such as:

* Nexmo
* Voxeo
* Clickatell
* Nuntium
* IMI_Mobile
* Twilio
* KooKoo
* Plivo
* Vootoo
* Rancard.

Depending on the SMS service you use, the required fields will differ and their values will differ. Make sure that the name of your configuration contains no spaces. The authorization credentials should be provided by the SMS service provider. If you are not sure what certain fields, please consult the documentation of your provider.

Remember to save the configuration before moving on.

[[/uploads/sms3.2.png]]

[[/uploads/sms3.3.png]]

You can also use this screen to import JSON files of configuration templates for additional providers. 

### How to build JSON configuration template

Templates are defined via json files including fields needed for desired provider settings. Example for Nexmo provider: 

    [
        {
            "name": "nexmo",
            "configurables": [
                "from",
                "api_key",
                "api_secret"
            ],
            "outgoing": {
                "maxSmsSize": "160",
                "maxRecipient": "1",
                "millisecondsBetweenMessages": "1",
                "exponentialBackOffRetries": "true",
                "hasAuthentication": "false",
                "request": {
                    "type": "POST",
                    "urlPath": "https://rest.nexmo.com/sms/json",
                    "recipientsSeparator": ",",
                    "bodyParameters": {
                          "api_key": "[api_key]",
                          "api_secret": "[api_secret]",
                          "from": "[from]",
                          "to": "[recipients]",
                          "text": "[message]"
                    }
                },
                "response": {
                    "multiLineRecipientResponse": "true",
                    "singleRecipientResponse": "true",
                    "extractSingleSuccessMessageId": "^ID: ([0-9a-zA-Z]+)$",
                    "extractSingleFailureMessage": "^ERR: (.*)$",
                    "extractSuccessMessageIdAndRecipient": "^ID: ([0-9a-zA-Z]+) To: ([0-9]+)$",
                    "extractFailureMessageAndRecipient": "^ERR: (.*) To: ([0-9]+)$"
                }
            },
            "status": {
                "messageIdKey": "apiMsgId",
                "statusKey": "status",
                "statusSuccess": "003|004|008",
                "statusFailure": "005|006|007|009|010|012|014"
            },
            "incoming": {
                "messageKey": "text",
                "senderKey": "from",
                "recipientKey": "to",
                "msgIdKey": "moMsgId",
                "timestampKey": "timestamp"
            }
        }
    ]
    
**name** – name of provider

**configurables** – section containing configurable fields (visible on UI):

* from – sender phone number 
* api_key – api key available from provider account
* api_secret – api secret available from provider account
* type – coding type

**outgoing** – section containing configuration fields for outgoing SMS:

* maxSmsSize – maximum size of one message
* maxRecipient – number of recipients for which one event is created
* millisecondsBetweenMessages – minimal number of milliseconds before sending next message to the provider
* exponentialBackOffRetries – flag determines if the module should back off exponentially between retries
* hasAuthentication – flag determines if the provider requires authentication

**request** – section containing config fields related to the request sending

* type – type of HTTP request method
* urlPath – url to which the request is sent
* recipientsSeparator – separator used to separate recipients for the SMS
* millisecondsBetweenMessages - the number of milliseconds to wait between message requests

**bodyParameters** – section containing fields of request body

* api_key - api key available from provider account
* api_secret - api secret available from provider account
* from – sender phone number
* to – recipient phone number
* text – content of message 
* type – coding type 

**response** – section containing fields related to the provider response 

* multiLineRecipientResponse – determines if recipients are provided in multiple lines
* singleRecipientResponse – determines if provider has a different type of response for single recipient
* extractSingleSuccessMessageId – the regex pattern that can be used for extracting ID from single success messages
* extractSingeFailureMessage - the regex pattern that can be used for extracting ID from single failure messages
* extractSuccessMessageIdAndRecipient – the regex pattern used for extracting the success message ID and its recipients 
* extractProviderStatus – the regex pattern used for extracting the raw provider status
* extractFailureMessageAndRecipient - the regex pattern used for extracting the success message and its recipients

**status** –section containing specific response statuses for provider:

* messageIdKey – the key of the ID of the message this status relates to
* statusKey – the key of the status
* StatusSuccess – the expected success status
* StatusFailure – the expected failure status

**incoming** – section containing config fields which provider uses to deal with incoming messages:

* messageKey – the key used by the provider to indicate the message
* senderKey – the key used by the provider to indicate the sender
* recipientKey – the key used by the provider to indicate the recipient
* msgIdKey – the key used by the provider to indicate the message ID 
* timestampKey – the key used by the provider to indicate the timestamp

### Automatic Response Script

The Automatic Response Script is an optional function which allows advanced administrators or system integrators to define
 what response should be sent automatically to messages received by the system from the particular provider.
 
The Automatic Response Script is written in the [Velocity template language](https://velocity.apache.org/engine/2.3/user-guide.html#velocity-template-language-vtl-an-introduction).

The template execution must result in a valid JSON String representing an object with two properties. An mandatory `message` 
 String with the test to sent and optional `customParameters` with an object which represents key-value pairs of custom
 parameters. The custom parameters are present during creation of outgoing request, see: 
 [How to build JSON configuration template](#how-to-build-json-configuration-template)

    {
        "message": String,
        "customParameters": {}
    }

The Velocity context contains a reference with a information about message which caused the script to execute and
 references to configured Java services.

The `messageContext` reference is an object with following properties:
* config - the SMS Configuration which has received the message, for details see: `org.openmrs.module.sms.api.configs.Config`
* senderPhoneNumber - a String with phone number of the message sender, as provided by the SMS provider (e.g.: it may not
 contain a plus prefix for a country code)
* message - a String with the message text
* receivedAt - a Java Date object of a date when the message was received
* providerMessageId - am ID of the message as provided by the SMS provider

Additionally, any service configured by Global Parameter: `sms.velocity-template.context.beans.map`. The Global Parameter
 description has more details.

#### Simple Example

The example below shows the script with static response to any message from any sender.

    { "message": "Thank you for your message. If you have questions please contact your caregiver." }

[[/uploads/sms3.4.png]]

To any message received by the system, a following message will be sent:

    Thank you for your message. If you have questions please contact your caregiver.

#### Advanced example

The example below shows the script with different response text depending on whether the sender's phone number is
 registered in the system or not.
 
The GP `sms.velocity-template.context.beans.map` must be used to configure `cflPersonService` to be added to Velocity
 context:

    cflPersonService:cflPersonService

The Automatic Response Script will render different JSON based on whether the phone number has been found or not:

    #set($normalizedSenderNumber = $messageContext.senderPhoneNumber)
    #set($persons = $cflPersonService.findByPhone($normalizedSenderNumber, false))
     
    #if($persons.size() > 0)
    { "message": "Thank you for your message. If you have questions please contact your caregiver." }
    #else
    { "message": "I'm sorry, we don't recognize your phone number." }
    #end

[[/uploads/sms3.5.png]]
