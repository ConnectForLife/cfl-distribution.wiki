# Renderers

The renderers section is used to generate one of the various formats required at an IVR provider’s end.

The call flows module ships with two sample renderers for Voice XML and CCXML and both are completely customizable using Underscore JS Template Syntax.

To access the "Renderers" page, the admin user should click the “Renderers” button on the "Call flows" page:

[[/uploads/cf7.1.png]]

## Adding a renderer

Enter the file extension for the renderer, for example: vxml or ccxml and click the “+ Add Renderer” button.

* Provide a Underscore JS template
* Enter the MIME type of the relevant file extension, which the Call Flows module will use to generate the appropriate HTTP response header
* For vxml, the MIME type is application/voicexml+xml
* For ccxml, the MIME type is application/ccxml+xml
* Click on the "Save" button

A new tab with the renderer will be created.

[[/uploads/cf7.2.png]]

### Building the renderer template

The renderer template can be thought of as a Javascript function that is supplied with two arguments:

* node - representing the current node to render,
* flow - representing the current flow the node resides in.

The output of the renderer template is executed on the server side for the current node that is being executed and then the string output is sent to the IVR provider’s end.

The flow object besides other things, also provides access to audio mappings.

The structure of both these objects is very important in order to understand how to use the renderer template.

#### Flow Object Structure

The flow object structure is built in this manner:

	{
	 raw : {
	  audio : {
	   "<phrase>" : [{"mapping" : "<mapped_to_text>", "target" : "<target_node>"}]
	     },nodes : [
	    <Node>
	  ]
	 }
	}
	
#### Node object structure

The node object structure is as follows:

	{
	 blocks: [
	  type: "form",
	  elements: [
	   <TextElement | FieldElement*>
	  ]
	 ]
	}
	
#### TextElement object structure

TextElement object structure is as follow:

	{
	 type: "txt",
	 name: "<name>"
	}
	
#### FieldElement object structure

The FieldElement object structure is as follows:

	{
	 type        : "field",
	 name        : "<name>",
	 fieldType   : "digits|date|boolean|currency|number|phone|time",
	 fieldMeta   : "<range>",
	 dtmf        : "<boolean>",
	 voice       : "<boolean>",
	 noInput     : "<text>",
	 noMatch     : "<text>",
	 exit        : "<text>",
	 bargeIn     : "<boolean>",
	 reprompt    : <number>
	}
	
With this knowledge, to generate a prompt in Voice XML:

	<prompt bargeIn="false">Hello, Welcome<prompt>
	
We could use the following renderer template to iterate over all the blocks first, then each block’s elements and filter elements based on their types:

	<%
	for (var i=0; i < node.blocks; i++) {
	 var block = node.blocks[i];
	 if (block.type === 'form') {
	  for (var j = 0; j < block.elements; j++) {
	   if (element.type === 'txt') {
	    print('<prompt bargeIn="' + element.bargeIn + '">' + element.txt + '</prompt>');
	   }
	  }
	 }
	}
	%>
	
A renderer for a FieldElement could be more involved. Refer the sample renderer template provided for vxml for examples on how to do the same. The idea is to use the information in the flow and node models to generate the content that we require.

**Tip:** The Underscore JS templates can also generate Velocity Script which will then be executed on the server, when that node is executed! Renderer Templates are therefore very flexible.

## Turning off renderer

The renderer is by default ON for all nodes of a call flow. This means that manual edits in the template section of a call flow will be lost, the moment the modeling information is changed.

[[/uploads/cf7.3.png]]

For specific nodes, an individual renderer needs to be turned off, the same can be done in the "Designer" by clicking the * icon. Click again to toggle. 

[[/uploads/cf7.4.png]]

If the renderer is OFF, automation generation will not happen and the Underscore JS template will not be used. The content can then be manually edited to include features that you are not able to build with the call flows module. 

**Tip:** Always use the renderer initially, as the modeling information is what enables the Test Call Flow to work. Once the fields are modeled, then the renderer can be safely turned OFF and the content changed as desired. 

**Attention:** Once the renderer is saved, all the call flows should be saved individually 
