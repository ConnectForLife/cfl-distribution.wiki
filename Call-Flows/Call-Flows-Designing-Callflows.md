# Designing Call Flows

Designing a call flow in the system involves the following steps:

* Modeling the call flow
* Using the built-in test runner
* Audio Setup 
* Visualization 

Details are described below.

## Modeling the call flow

A call flow is modeled as a series of interactions that represent the HTTP request-response cycle.

Modeling call flows is best demonstrated with a real example.

To open call flows designer, click the “Designer” button on the module panel:

[[/uploads/cf6.1.png]]

### Requirements

Model a calculator call flow, the requirements of which are that the user chooses an operation to perform, say one of addition or multiplication and then we allow the caller to enter operands, and the call flow will compute the result out. This requirement, even though it sounds simple, is detailed enough for us to explore various aspects of the call flow like velocity templates, string parsing, sub flows, test runner, audio support.

### The solution

Explore the call flow interface to get familiar with the elements of the interface.

On the call flow "Designer" page, click the “Create” button.

[[/uploads/cf6.2.png]]

In the name field, enter the name of the flow, for example “CalculatorFlow”, and click the “Add Interaction” button to add an interaction.

[[/uploads/cf6.3.png]]

**Tip:** It’s a best practice to title case flow names to distinguish them from variables which typically start with a lowercase character.

**Danger:** Flow names cannot have any . (dots) or special characters in them. Names need to be strictly alphanumeric only.

The “Add Interaction” button added a pair of nodes. The first node is the user experience node, otherwise referred to as the user node. The second node is the server system node, where control flow and the logic of the call flow is scripted.

Enter the name of the node, for example, “entry” and click “+ Form”, followed by “+TTS”. TTS refers to text to speech that allows to greet the caller with a message. Enter the message as shown in the screenshot below.

[[/uploads/cf6.4.png]]

You will notice that the vxml renderer section immediately started generating Voice XML based on what we typed. A renderer takes input from the call flow model and generates the content of the user node. Check out renderers for more information.

Since we want the caller to enter their preference for addition or multiplication, we need to add a field element. In the entry node, click the “+ Field” button. Enter field as operator and text as in the figure and watch the vxml interface as you type.

[[/uploads/cf6.5.png]]

The field interface is a lot more involved than the TTS interface. A designer can configure the field name, whether the input should be asked in the form of voice or DTMF.

A barge in property indicates whether the caller needs to listen to the whole text before he can provide the input or can barge in at any time. This is a very useful property for regular callers who can’t be bothered to listen to the complete messages when they already know what to press.

The DTMF Grammar and the Voice Grammar fields accept a comma-separated list of numbers or strings, and if the caller does not provide any of these inputs for the field in question, the “No Match” section will get triggered.

You can also leave the grammar fields blank if desired.

The "No Input" field can be used to speak out some text to the caller if the caller has not entered any input within some pre-configured period of time.

The "No Match" field can be used to speak out some text to the caller if the caller has entered input that does not match what we want. For instance, we are expecting digits, and if the user presses a button that is not a digit, the No Match content will be activated.

The "Exit" field can be used to terminate the call if the number of times we re-prompted the caller for the correct input exceeded 3.

In the second node, the server node, enter the name of the step as entry-handler and the content as
	
	|debug|

[[/uploads/cf6.6.png]]

**Tip:** It’s a good practice to name the server nodes with a “-handler” suffix to the respective user node’s name. For example: “entry” and “entry-handler”, “addition” and “addition-handler”.

Click the “Add Interaction” button again to add another pair of nodes. In the first node, enter the name “debug”. Click “+ Form” followed by “+ TTS” and enter the following content as on the screenshot.

[[/uploads/cf6.7.png]]

Leave the corresponding server node blank and click the “Save" button.

## Using the built-in test call flow

With the opened call flow, click the “Test Call Flow” tab, below created interactions. The test runner immediately starts executing the currently loaded call flow’s instructions.

The test call flow interface is inspired by chat applications as a call flow can be considered as a chat between the caller and the application.

The input box at the bottom is where we provide input to the test call flow. Enter "1" and press “Send”. The input is immediately sent to the server node, which doesn’t do much other than jump to the debug node, and that in turn prints out all the incoming parameters available as part of the $params variable.

[[/uploads/cf6.8.png]]

Once control reached the debug node, the call flow is terminated. It is indicated by the fact that the input box is disabled.

## A Fun Experiment

We had provided “|debug|” in the entry-handler. The | sign indicates a pipeline connecting the call flow from one point to another. The label within the pipe is the name of another node, either a user or a system node. If we provide a system node, then the call flow continues execution until we reach a user node so that we can communicate back to the user.

**Caution:** If you aren’t careful, you can easily invent cyclic loops and crash the server. The call flow prevents this by allowing a maximum of 20 jumps.

As a fun experiment, try making the content of entry-handler as |entry-handler| to indicate that it should jump back to itself repeatedly and save the call flow and test it. The "Test Call Flow" should clearly indicate the error.

[[/uploads/cf6.9.png]]

[[/uploads/cf6.10.png]]

## Handling conditionals 

Now that at entry-handler we are aware of the operator, let’s store the operator in the Call Flow state and ask for operands. Enter the following content in the entry-handler. Here we are attempting to ask for operands if the caller had chosen a correct operator, otherwise we ask the caller to re-enter a correct operator. 

[[/uploads/cf6.11.png]]

Click the “Add Interaction” button a couple of times and create the “reenter-operator” node with a field that asks for the operator again: 

[[/uploads/cf6.12.png]]

The renter-operator-handler node simply redirects back to entry-handler, which checks whether the operator is a valid operator all over again. 

[[/uploads/cf6.13.png]]

The “ask-operands” node with two fields that asks for the first operand.
Note that the type of the field is listed as number here: 

[[/uploads/cf6.14.png]]

And the second operand: 

[[/uploads/cf6.15.png]]

The "ask-operands-handler" is where we perform our actual logic. 

[[/uploads/cf6.16.png]]

We redirected to an |answer| node from our |ask-operands-handler|. Click on “Add Interaction” again and click on “+ Form” and “+ TTS” to speak out the result to the user. 

[[/uploads/cf6.17.png]]

Click the “Save” to save the call flow.

[[/uploads/cf6.18.png]]

## Call flows mastery 

To design more complex call flows, you need to use the available Spring services in your application. These are set in the "Providers" section and once set, they can be accessed in velocity as $myService.
