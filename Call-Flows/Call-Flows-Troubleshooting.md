# Troubleshooting

1. **My Conditionals are not working!**

	Did you forget to convert the params to an appropriate type?

2. **Outbound calls are not working!**

	Is the Outgoing call URI template in Providers set correctly?

3. **I manually edited a vxml output template and marked the renderer OFF, but the Test Call Flow is not picking the changes.**

	The Test Call Flow uses information from the Call Flow model for its execution engine and specifically does not parse or work with the generated content. We recommend that you always use the renderer initially, test with the Test Call Flow and then perform manual edits as desired.

4. **Using a debug node**

	One best practice to debug a specific call flow is to create a new interaction in that specific callflow with a user node marked as debug. The server handler node can be left empty.

	In the debug user node, print out all variables that you want to inspectSet the relevant server nodes to jump to the debug node, so that you can inspect what the current state is.

	Inspecting the Call Flow state at different points using a debug node will help in understanding the state of the specific call flow at a point in time. The debug node also works very well with the test runner for quick debugging.

	Once debugged completely and the call flow adjusted, the jump nodes can be reverted. We recommend leaving the debug node as is for future use

**Note:** In debug nodes, print out the class of variables using $var.class to make sure you are dealing with the right methods!****