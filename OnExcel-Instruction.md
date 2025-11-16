# The powerful OnExcel instruction

The instruction OnExcel let you process a datatable in an Excel sheet very easily.

First you define the Excel file you want to process.

Then the ForEachRow/Next will scan automatically each datarow of the datatable, one by one.
The first sheet of the Excel file is used by default.
The first row is considered to be the header of the datatable, so the first datarow to process is the second one, just below the header row.

In the instruction ForEachRow you can add If-Then instruction to check and modify values as expected.

```
# basic script to replace all datatable A.Cell value which are over 10 by the value 10
OnExcel "mydata.xlsx"
  ForEachRow
    If A.Cell > 10 Then A.Cell= 10
  Next
End OnExcel
```
