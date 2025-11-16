# The powerful OnExcel instruction

The instruction OnExcel let you process a datatable in an Excel sheet very easily.

First you define the Excel file you want to process.

Then the ForEachRow/Next will scan each datarow of the datatable, one by one.
The first sheet of the Excel fiel is used by default.

In the instruction ForEachRow you can add If-Then instruction to modify values as expected.

```
OnExcel "mydata.xlsx"
  ForEachRow
    If A.Cell > 10 Then A.Cell= 10
  Next
End OnExcel
```
