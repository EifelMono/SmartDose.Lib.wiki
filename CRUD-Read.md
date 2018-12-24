# Read

## Filter
###  Where, OrderBy, Paging
```csharp
serviceClient. ... .Where(where function)
serviceClient. ... .OrderBy(orderby function)
serviceClient. ... .OrderByDescending(orderbydescending function)
serviceClient. ... .Paging(page: 2, pageSize: 10)
```

###  Select 
```csharp
serviceClient. ... .Where(select function)
```
select manipluates the result of the request<br>
see later in this document

## Execute 

### Execute with Model as result
```csharp
serviceClient. ... .ExecFirstOrDefault()
serviceClient. ... .ExecFirstOrDefaultAsync()
```
### Execute with List&lt;Model&gt; as result
```csharp
serviceClient. ... .ExecuteToList()
serviceClient. ... .ExecuteToListAsync()
```
### Execute with Count as result
```csharp
serviceClient. ... .ExecCountDefault()
serviceClient. ... .ExecCountAsync()
```



