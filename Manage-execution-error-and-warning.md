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
