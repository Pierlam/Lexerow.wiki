# Load and execute a script

Scripts have to saved in basic text file, for example: script.lxrw.

Now let's open your Visual Studio or VSCode. First import the nuget Lexerow package in your solution or project.

Create a program in C# and use it in this way:

```
using Lexerow.Core.System;

// create the core engine
LexerowCore core = new LexerowCore();

// load and execute the script   
core.LoadExecScript("MyScript", "script.lxrw"); 
```

This is the smallest C# program you have to write.

# How it works

It works in 3 stages:

1/ Load the script from the text file,

2/ Compile the script, parse the content, build a program with instructions to execute,

3/ Execute the program.


# Manage errors

If an error occurs, see the final result object like this:

```
// load and execute the script   
Result result= core.LoadExecScript("MyScript", "script.lxrw"); 

if(!Result.Res)
{
  Console.WriteLine("Error code one: "+ result.ListError[0].ErrorCode);
}
```

