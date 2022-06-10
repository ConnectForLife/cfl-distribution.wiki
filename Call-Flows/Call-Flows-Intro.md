# Introduction

The call flows module is used to configure callflows for your application on the OpenMRS implementation.

This manual is organized in the following sections.

* [[Pre-requisites|Call-Flows-Prerequisites]] 
	* Understanding of HTTP request response cycle 
	* Velocity Templates Primer 
	* Underscore JS Templates Primer 
* [[Architecture|Call-Flows-Architecture]] 
	* VoiceXML Interaction Sequence 
	* CCXML Interaction Sequence 
* [[Call Flows Interface|Call-Flows-Interface]] 
	* Main Interface 
	* Side Bar 
	* Using Search 
* [[Providers|Call-Flows-Providers]]
	* Minimal configuration required 
	* Outbound call configuration 
	* Call Queueing
	* Deleting Providers 
* [[Designing Call Flows|Call-Flows-Designing-Callflows]] 
	* Modelling the Call Flow 
		* The Requirement 
		* The Solution 
	* Using the inbuilt Test Runner 
	* A Fun Experiment 
	* Handling Conditionals 
	* Call Flows Mastery 
* [[Renderers|Call-Flows-Renderers]]
	* Adding a Renderer 
	* Building the Renderer Template 
	* Flow Object Structure 
	* Node Object Structure 
		* TextElement Object structure 
		* FieldElement Object Structure 
	* Turning off Renderer
* [[Troubleshooting|Call-Flows-Troubleshooting]] 
* [[FAQ|Call-Flows-FAQ]] 
* [[Reference|Call-Flows-Reference]] 
	* Jump Syntax 
	* List of variables available in Velocity Templates 
	* List of static classes available in Velocity Templates 
	* Class Types that are persisted in the Call Flow State 
	* List of Call Status 
	* Events In the Call Flow system 
		* callflows-call-initiate 
		* callflows-outbound 
		* callflows-call-status 