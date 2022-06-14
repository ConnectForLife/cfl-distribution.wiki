# Architecture

The "Call Flows" module’s architecture is depicted in the figure below. 

[[/uploads/cf3.1.png]]

The caller’s call is connected with the call flows module by the IVR provider using HTTP requests. Once connected, the call flow module uses a specific call flow that was designed earlier to conduct the interaction. 

The call flow module calls upon configured Spring beans to perform complex business operations at runtime and generates a VoiceXML or CCXML, depending on which extension was used when invoking the call flow. 

External Storage is an external server where the files are held. 

## VoiceXML Interaction Sequence 

Below are presented sequences of interactions that follow in a Voice XML based voice interaction with the caller: 

1. Caller calls a number which internally connects his call to the IVR Provider’s end.
2. The IVR Provider looks up its registry to determine the called number to an application mapping. 
3. An HTTP request is made to our application URL: 

   	http://{server}:{port}/openmrs/ws/callflows/in/{config}/flows/{flow}.vxml</br>

	Where: </br>
    {server}:{port} is the external host name and port of our server accessible over the internet and</br>
    {config}: is one of our configured providers and</br>
    {flow}: is the name of the call flow to invoke.</br>
    
	**Note: **Notice the “in” in the above URL that marks this URL as a request for an inbound call. The call flows module supports a similar URL to initiate an outbound call, if “in” is replaced by “out”.

4. The application generates a VoiceXML response to the IVR Provider with a conversation continuation URL.
5. The IVR Provider translates the response to voice output over the line, requesting for say some input from the caller.
6. Caller speaks his/her input voice or presses keys on the phone DTMF.
7. IVR Provider passes the input in the form of request variables to our conversation continuation URL that has the form:

	http://{server}:{port}/openmrs/ws/callflows/calls/{callId}.vxml </br>
	Where: </br>
	{callId} is a universally unique identifier UUID, that is unique for this call.

8. The subsequent requests and responses continue to use the URL above, as the call flows module manages its own state, and determines how to conduct the conversation.

## CCXML Interaction Sequence

CCXML based interactions are very similar to Voice XML. The only difference is that CCXML is used to manage the call state, including call connection and disconnection, while VXML is used to manage the conversation. The advantage of CCXML is that it provides a rich event-based system to listen to various call events.

It’s also possible to create a pure CCXML based interaction without Voice XML if the renderer template is changed accordingly.

1. The caller calls a number which internally connects his call to the IVR Provider’s end.
2. The IVR Provider looks up its registry to determine the called number to an application mapping.
3. An HTTP request is made to application URL:
	http://{server}:{port}/openmrs/ws/callflow /in/{config}/flows/{flow}.ccxml</br>
	Where:</br>
    {server}:{port} is the external host name and port of our server accessible over the internet and</br>
    {config}: is one of our configured providers and</br>
	{flow}: is the name of the call flow to invoke.</br>
	
	**Note:** Notice the ccxml in the URL above. Replacing that with vxml triggers a Voice XML interaction instead.

4. The application generates a CCXML response to the IVR Provider.
5. The CCXML response typically has a way to connect and conduct a VXML based interaction.
6. At this point, the steps in the Voice XML based interaction holds TRUE until call is disconnected.
7. When the call is disconnected, the call disconnection event can be listened and acted upon from the CCXML Template.
8. Whenever call status change events happen, CCXML can be configured to invoke an HTTP request to the call flows module to update the current status:
    http://{server}:{port}/openmrs/ws/callflows/status/{callId}.vxml?status=..&reason=..

See [[Reference|Call-Flows-Reference]] for a list of statusses that can be passed. The reason can be any textual string.