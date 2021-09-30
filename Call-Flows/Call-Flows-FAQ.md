# FAQ

## Designer

**What should be the output of a server node?**

A single jump point. If you have conditionals, ensure that there is exactly 1 path to a jump point. Generating multiple jump points will lead to a run time error in the system. See Jump Syntax in Reference.

## Velocity

**How do I quickly convert my string param to a number in my velocity template?**

Depending on which type you require:

	$Integer.parseInt($params.myVar)
	$Long.parseLong($params.myVar)

**How do I load a Java class that’s not injected by default in my Velocity Template?**

 This might work as long as the class is accessible from the CLASSPATH:
 
 	#set($myClass = $Long.getClass().forName("fully.qualified.class.name"))
 	
**How do I create an instance of a Java class that’s not injected by default in my Velocity Template?** 

This might work with a default constructor for a class in the CLASSPATH:

	#set($myInstance = $Long.getClass().forName("fully.qualified.class.name").newInstance()
