# Reference

## Jump syntax

In the server nodes of the call flow, the following syntax is used to jump to other nodes:

* |entry| -jumps to a node in the current flow named entry
* |$someNode| -jumps to a node in the current flow whose name is the value of $someNode
* |SubFlow.| -jumps to the first node of a flow by name SubFlow. Note the . character
* |SubFlow.main| -jumps to the main node of another flow by name SubFlow|
* ${someFlow}.| -jumps to the first node of a flow whose name is the value of $someFlow
* ${someFlow}.main| -jumps to the main node of a flow whose name is the value of $someFlow

**Note:** Though white spaces can be liberally used in the jump syntax on either side of the pipe characters, it is recommended to stick to the syntax specified here.

## List of variables available in velicity templates

| Variables | Description |
| --- | --- |
| $internal.callId | the current call’s UUID |
| $internal.jumpTo | represents the requested outbound flow. Not set for a inbound call |
| $internal.callDirection | either of INCOMING or OUTGOING |
| $internal.baseURL | the base URL of the server:   http://{server}:{port}/openmrs (can be used to construct otherURLs) |
| $internal.nextURL | The call continuation URL |
| $internal.actor | Write-only variable. The value of this variable is persisted as the actor. Associated with the call flow - can be used for reporting. You can set the phone number of the caller or a application specific ID that identifies the caller. Use the #set directive to set this and internal.actorType |
| $internal.actorType | Write-only variable. If you have different kinds of callers like patients and doctors, there is a likelihood thatthe internal.actor might conflict and therefore this field can be set to clarify this |
| $internal.externalID | Write-only variable. The value of this variable is persisted as the external ID associated with the call flow and can be used for reporting. Identifies the unique ID/ UUID used by other service provider. |
| $internal.external | TypeWrite-only variable. Identifies the type of service provider’s external ID. |
| $internal.played | MessagesUsed to store information of played messages. |
| $internal.refKey | A reference passed by different systems integrated with call flow module to identify the relation with calls -can be used for reporting as well. |

All incoming parameters are under the key: $params.

*For example:*

	$params.pin, $params.get("session.callerid")

Params are shortlived for a single request.

The designer has to manually persist using the #set directive. $params.playedMessages can be used to store the messages played in any of the user nodes. 

The designer has to manually persist using the #set directive in corresponding system node to set the value of voice files being saved. Data stored in each node are separated by | separator. 

*For example:*

a user node entry plays voice files hello and welcome_test
then in system node entry-handler, designer need to set as

	#set($params.playedMessages = "hello|welcome_test")
	
Supposing that control navigates to user node active which plays enter_pin voice file, then, in system node active-handler, designer need to set as

	#set($params.playedMessages = "enter_pin")
	
This will be stored in db as 

	hello|welcome_test|enter_pin
	
## List of static classes available in velocity templates

Some java classes have very useful static methods that cpuld be used to designing callflows. These classes are included in title case and since they start with an upper case character, they generally won’t clash with the variables that you create using the #set directive in your velocity templates. 

* $String, 
* $Integer, 
* $Long, 
* $Float, 
* $Double, 
* $Math
* $Date, 
* $SimpleDateFormat, 
* $Calendar, 
* $DateUtils

**Developers note:** More classes can be added in omrs-callflows/omod/src/main/java/org/openmrs/module/callflows/web/controller/CallController
