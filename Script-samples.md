## Here some samples of scripts


```
OnExcel "data.xlsx"
  ForEachRow
   If A.Cell>10 Then A.Cell=10
  Next
End OnExcel
```

```
files= SelectFiles("*.xlsx")
OnExcel files
  ForEachRow
    If A.Cell>10 Then A.Cell=10
  Next
End OnExcel
```

```
# By default string comparison is case insensitive
OnExcel "data.xlsx"
  ForEachRow
    If A.Cell="Hello" Then A.Cell="Bonjour"
  Next
End OnExcel
```

```
# to force string comparison to be case sensitive
$StrCompareCaseSensitive=true

OnExcel "data.xlsx"
  ForEachRow
    If A.Cell="Hello" Then A.Cell="Bonjour"
  Next
End OnExcel
```
