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