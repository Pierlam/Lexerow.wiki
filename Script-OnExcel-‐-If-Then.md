# If Then condition in script

In OnExcel, ForEachRow, you have to add If-Then condition, one or many.

## Basic If Then instruction

For each row, Read the value of the column A, if the value is an int and is greater than 10, then set the new int value:  10.

```
If A.Cell>10 Then A.Cell=10
```

## If condition 

It's possible to use these value types: string, int, double, date.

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

For date, the function is defined like this:

```
Date(year, month, day)
```



