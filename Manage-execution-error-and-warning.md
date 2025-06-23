# Manage execution return

Main instruction return a execution result object: ExecResult.

```
ExecResult execRes;

//--If D.Cell > 50 Then D.Cell= 12
InstrIfColThen instrIfColThen;
execRes = core.Builder.CreateInstrIfColThen(instrCompIf, instrSetValThen, out instrIfColThen);

//--Create: OnExcel ForEach Row
execRes = core.Builder.CreateInstrOnExcelForEachRowIfThen("file", 0, 1, instrIfColThen);


// Compile and execute the defined source code
execRes = core.Exec.Execute();
```

# Manage execution error

After the execution of a main instruction, it's possible to know if the execution finished with success or failed.
It can be return by the Builder (to create instruction) or when executing instructions.

```
if (execRes.Result)
    Console.WriteLine("Finished with success.");
else Console.WriteLine("Finished with error!");
```

You can scan errors if needed:

```
execResult.ListError[i]
return an ExecResultError object.

public class ExecResultError
{
    public DateTime DateTimeCreation 
    public ErrorCode ErrorCode
    public string Param
   public string Param2
}
```


# Manage execution Warning

Warning can appears when executing a If instruction, if the Excel cell type mismatch the type of the value if the If condition.

```
// each time the type of the value in the col A is not an integer, a warning will be created.
If A.Cell >12 Then
```

