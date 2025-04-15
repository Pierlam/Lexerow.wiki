There are many cases which is possible to chekc in an if instruction.

If-Then instruction is used in ForEachRow instruction. It is applied on each row on the scanned Excel datatable.

An Excel datatable take place in a sheet. It has header which is the first row, just below are data rows.

# If comparison cases

It's possible to check the value of a cell for type: isNull, int, double, dateTime, DateOnly and TimeOnly.

Several comparison operator are available:

```
Greater Than: >
Less Than:    <
Greater Or Equal Than:  >=
Less Or Equal Than:     <=
Different Than:         !=  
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

-If <condition1> And <Condition2> And ... 

It's possible to have several And condition.

```
// If A.Cell > 10 And A.Cell < 20 And B.Cell > 30
TODO:
```


# Then instructions cases

The general use of the then instruction is to set a value to a cell if the if comparison instruction is true.

You can put one or more Set Cell Value instruction in the Then part. 

Many type to set are available: Null, Int, Double, DateTime, DateOnly and also TimeOnly.


