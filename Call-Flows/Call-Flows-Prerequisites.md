# Pre-Requisites 

This section indicates the pre-requisite skills required for configuring callflows. 

The following technical skills are required to be able to work with the "Call Flows" module effectively. 

## Understanding of HTTP request-response cycle 

Voice Interactions with a caller and the call flows module work around the web’s HTTP request-response model with a IVR Provider’s server as an intermediary node. The application simply needs to respond to HTTP requests and send back HTTP responses. The translation of these requests and responses from voice and to voice is handled by the technology at the IVR provider’s end. 

The "Call flows" module leverages this understanding in order to generate a voice based HTTP response in the form of VoiceXML / CCXML / CallXML or any other configured custom format. 

The "Call flows" module manages the state of what is happening in the call and thus conducts a real live conversation with the caller. For more details, refer the architecture of call flows. 

## Velocity Templates Primer 

Velocity Templates are used in both user and system nodes, while designing Call Flows. 

[Velocity guide on the Apache site.](https://velocity.apache.org/engine/2.0/user-guide.html) 

## Underscore JS Templates Primer 

Underscore JS Templates is a very simple Javascript template engine that is used in the call flow renderers to generate the desired output format 

It allows just three kinds of delimiters: 

	    <%= ... %> for Javascript expression interpolation 
	    <% ... %> for arbitrary Javascript code 
	    <%- ... %> for interpolation and HTML escaping the output 

Since arbitrary Javascript code can be included in the template, one can define functions for advanced use. 

To print the following string, Hello, WORLD where WORLD is available inside of a variable aptly named world, the following templates can be used: 

	Hello, <%= world %> 
	<% print('Hello, ' + world); %> 

[Underscore JS Templates guide.](http://underscorejs.org/#template) 
