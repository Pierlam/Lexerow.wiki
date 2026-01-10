# The powerful OnExcel instruction

The instruction OnExcel let you process a datatable in an Excel sheet very easily.

# Data table structure

A data table is organized in two part: a header line and below are data rows.

      A       B
   +------+-------+
1  |  Id  | Value |
2  |   1  |   12  |
3  |   2  |       | 
4  |   3  |  234  |
5  |   4  |       | 
6  |   5  |  631  |

In main cases, the header take place in one row: the first one.

# How it works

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
