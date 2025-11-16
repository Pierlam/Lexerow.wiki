There are many cases which are possible to check in an if instruction.

If-Then instruction is used in OnExcel-ForEachRow instruction. It is applied on each row on the scanned Excel datatable.

An Excel datatable take place in a sheet. It has header which is the first row, just below are data rows.

# If comparison

It's possible to check the value of a cell for type: isNull, int, double, dateTime, DateOnly and TimeOnly.

Several comparison operator are available:

```
Greater Than: >
Less Than:    <
Greater Or Equal Than:  >=
Less Or Equal Than:     <=
Different Than:         <>  
```

-If cell value of column B is null:

```
// If B.Cell=Null
InstrCompColCellValIsNull instrCompIf = core.Builder.CreateInstrCompCellValIsNull(1);
```

-If cell value of column B is not null:

```
// If B.Cell != Null
InstrCompColCellValIsNull instrCompIf = core.Builder.CreateInstrCompCellValIsNotNull(1);
```

-If cell value of column D is greater than 50:

```
// If D.Cell>50
InstrCompColCellVal instrCompIf = core.Builder.CreateInstrCompCellVal(3, ValCompOperator.GreaterThan, 50);
```

-If cell date only of column D is less than 01/02/2020:

```
// If D.Cell < 01/02/2020
InstrCompColCellVal instrCompIf = core.Builder.CreateInstrCompCellVal(3, ValCompOperator.LessThan, new DateOnly(2020, 02, 01));
```

-If cell time Only of column C is less than 10h 20min 30sec:

```
// If C.Cell < 10:20:30
InstrCompColCellVal instrCompIf = core.Builder.CreateInstrCompCellVal(2, ValCompOperator.LessThan, new TimeOnly(10,20,30));
```

-If cell value is in the list of items:

```
// If A.Cell In [ "y", "yes", "ok" ] Then A.Cell= "X"
List<string> listVal = ["y", "yes", "ok"];
core.Builder.CreateInstrCompCellInItems(0, listVal, true, out InstrCompColCellInStringItems instrCompIf);
```


-If <condition1> And <Condition2> And ... 

It's possible to have several And condition.

```
// If A.Cell > 10 And A.Cell < 20 And B.Cell > 30

//-- A.Cell>10 
InstrCompColCellVal instrCompIf = core.Builder.CreateInstrCompCellVal(0, ValCompOperator.GreaterThan, 10);

//-- A.Cell<50 
InstrCompColCellVal instrCompIf2 = core.Builder.CreateInstrCompCellVal(0, ValCompOperator.LessThan, 50);

//--B.Cell= 12
InstrSetCellVal instrSetValThen = core.Builder.CreateInstrSetCellVal(1, 12);

// If A.Cell>10 And A.Cell<50 Then B.Cell= 12
InstrIfColThen instrIfColThen;
List<InstrRetBoolBase> listInstrCompIf = [instrCompIf, instrCompIf2];
execResult = core.Builder.CreateInstrIfColAndThen(listInstrCompIf, instrSetValThen, out instrIfColThen);
Assert.IsTrue(execResult.Result);
```


# Then instruction

The general use of the then instruction is to set a value to a cell if the if comparison instruction is true.

You can put one or more Set Cell Value instruction in the Then part. 

Many type to set are available: Null, Int, Double, DateTime, DateOnly and also TimeOnly.

-Set a null value to an Excel cell, will remove the cell:

```
//--Create: B.Cell= null
InstrSetCellNull instrSetValThen = core.Builder.CreateInstrSetCellNull(1);
```

-Put a blank into an Excel cell, will clean the value but not the style (border, color,...):

```
//--Create: B.Cell= blank
InstrSetCellValueBlank instrSetValThen = core.Builder.CreateInstrSetCellValueBlank(1);
```

-Set an integer value to an Excel Cell:

```
//--B.Cell= 12
InstrSetCellVal instrSetValThen = core.Builder.CreateInstrSetCellVal(1, 12);
```

-Set a string value to an Excel Cell:

```
//--B.Cell= "Hello"
InstrSetCellVal instrSetValThen = core.Builder.CreateInstrSetCellVal(1, "Hello");
```

-Set a double value to an Excel Cell:

```
//--B.Cell= 12.34
InstrSetCellVal instrSetValThen = core.Builder.CreateInstrSetCellVal(1, 12.34);
```

-Set a DateTime value to an Excel Cell:

```
//--Create: D.Cell= 01/02/2020 09:27:59
InstrSetCellVal instrSetValThen = core.Builder.CreateInstrSetCellVal(3, new DateTime(2020, 02, 01,9,27,59));
```

-Set a TimeOnly value to an Excel Cell:

```
//--Set: C.Cell= 10:20:30
InstrSetCellVal instrSetValThen = core.Builder.CreateInstrSetCellVal(2, new TimeOnly(10,20,30));
```

-Set a DateOnly value to an Excel Cell:

```
//--Set: D.Cell= 01/02/2020
InstrSetCellVal instrSetValThen = core.Builder.CreateInstrSetCellVal(3, new DateOnly(2020, 02, 01));
```

# One If-Then code sample

```
LexerowCore core = new LexerowCore();

//--Create: file=OpenExcel(fileName)
string fileName = @"Input\BasicDataTable.xlsx";
ExecResult execRes = core.Builder.CreateInstrOpenExcel("file", fileName);
if(!execRes.Result)
{
    Console.WriteLine("=>Error occured!");
    return;
}

//--Comp: D.Cell > 50 
InstrCompColCellVal instrCompIf = core.Builder.CreateInstrCompCellVal(3, ValCompOperator.GreaterThan, 50);

//--Set: D.Cell= 12
InstrSetCellVal instrSetValThen = core.Builder.CreateInstrSetCellVal(3, 12);

//--If D.Cell > 50 Then D.Cell= 12
 InstrIfColThen instrIfColThen;
execRes = core.Builder.CreateInstrIfColThen(instrCompIf, instrSetValThen, out instrIfColThen);

//--Create: OnExcel ForEach Row
execRes = core.Builder.CreateInstrOnExcelForEachRowIfThen("file", 0, 1, instrIfColThen);
if(!execRes.Result)
{
     Console.WriteLine("ERR, Unable to create the instrForIfThen!");
      return;
}

//--Execute all saved instruction
execRes = core.Exec.Execute();

if (execRes.Result)
    Console.WriteLine("Finished with success.");
else Console.WriteLine("Finished with error!");
```


