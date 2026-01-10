# If Then condition in script

In OnExcel, ForEachRow, you have to add If-Then condition, one or many.

## Basic If Then instruction

For each row, Read the value of the column A, if the value is an int and is greater than 10, then set the new int value:  10.

```
If A.Cell>10 Then A.Cell=10
```

## If condition 

It's possible to use these value types: string, int, double, date.
If a cell contains a dateTime, the If condition will works fine.

```
If A.Cell="hello" 
If A.Cell=12.34
If A.Cell>Date(2025,12,25) 
```


For string, by default the comparison is case insensitive.

In this sample below, if a cell contains "HELLO" or "Hello", the If condition will be true.

```
If A.Cell="hello" 
```

To force string comparison to be case sensitive you have to set true to the system variable $StrCompareCaseSensitive at the start of the script.

```
# then string comparison will be case sensitive
$StrCompareCaseSensitive=true
```


For date, the function is defined like this:

```
Date(year, month, day)
```

## If blank or null cell 

In excel you can check special cases which are null and blank

A null cell does not exists, the cell has no value and no formatting (color, border,...).

If a cell does not exists, you can check it with null:
If the cell is blank, the if condition will return false.

```
If A.Cell=null 
```

A blank cell is a cell which have no value but can have formatting like color, border,...
If the cell is blank or null, the if condition will return true.

```
If A.Cell=blank
```

## Then 

By default, you have one instruction in then to execute if the if condition is true.

You can add many instructions in the then part if as needed.

```
If A.Cell>10 Then
  A.Cell=10
  B.Cell=blank
  C.Cell="y"
End If
```

If a cell value is set to blank, the value will be cleared, but the formatting will stay: color, border,...

If a cell value is to null, the value will be cleared and also the formatting.

```
  # value cleared, not the formatting
  B.Cell=blank

  # value adn formmating cleared
  C.Cell=null
```

# Complex If-Then instruction

One if, many instruction in then part.

```
OnExcel "data.xlsx"
  ForEachRow
    If A.Cell <= 10 Then 
      A.Cell=12.3
      B.Cell=Blank
      C.Cell="Y"
    End If
  Next
End OnExcel
```

Many if-Then.

```
OnExcel "data.xlsx"
  ForEachRow
    If A.Cell <= 8 Then A.Cell=12
    If B.Cell="X" Then B.Cell=Blank
    If C.Cell=9.55 Then C.Cell=10
  Next
End OnExcel
```

## Then set a date

By default, when a date value is set in a cell, the data format used to display the date is defined in this system var: $DateFormat and contains this format: "yyyy-mm-dd".

But you can change this format by setting a new value in this variable at the start of the script.

```
# for example, set a specific display date format
$DateFormat="dd/mm/yyyy"
```










