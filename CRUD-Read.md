# Read

## Where, OrderBy, Paging
```csharp
serviceClient. ... .Where(where function)
serviceClient. ... .OrderBy(orderby function)
serviceClient. ... .OrderByDescending(orderbydescending function)
serviceClient. ... .Paging(page: 2, pageSize: 10)
```

## Select 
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

### ServiceResult 

| Name |  |
|------|--|
| Data |  result value of the execution |
| Status | integer value of the execution |
| Debug  | Contains debug infos of the execution<br> ModelBuilder.DebugInfoAll(on: true) switch's this on for all |
| ....   | |

Exceptions, including connection errors, are handeld by the execution function.
On exception or connection error the Status will be change.

