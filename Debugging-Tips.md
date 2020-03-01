# Access Resolved SQL
There are four ways to get the SQL resolved from a query. The simplest is to set a breakpoint on any of the `Execute*` methods, then step over it in break mode. Look in the Output window, and you'll see the resolved SQL and its related parameters. (Note on `IN`-style array parameters: As of version 1.0.9 `int[]` parameters [supported](https://github.com/adamosoftware/Dapper.QX/blob/master/Testing/SqlResolution_DebugArray.cs#L9), but not other types.)

![img](https://adamosoftware.blob.core.windows.net/images/debug-sql.png)

There are several other ways that I did initially that are all a bit more complicated.

## Breakpoint Method
In this approach, you declare and execute a query on two separate lines, setting a breakpoint on any of the `Execute*` methods. Right after the method executes, inspect the `ResolvedSql` or `DebugSql` properties. The `DebugSql` property is meant to be copied and pasted into SSMS and run as it contains parameter declarations to make it immediately executable. The `ResolvedSql` property is the same thing minus the parameter declarations. Let's say you're starting with this line to execute a query called `Labels`. This is the simplest and most typical use, btw:

```csharp
Labels = await new Labels() { OrgId = OrgId, IsActive = isActive }.ExecuteAsync(cn);
```
Change this line to this:

```csharp
var query = new Labels() { OrgId = OrgId, IsActive = isActive };
Labels = await query.ExecuteAsync(cn); // set breakpoint here
```

Now debug your application. When you hit your query breakpoint, inspect the `query.DebugSql` property. It will have the query and any parameters it uses. Copy and paste this into SSMS to see how it behaves.

![img](https://adamosoftware.blob.core.windows.net:443/images/debug-sql1.png)

Copy and paste the contents of `DebugSql` into SSMS and run from there. Note that the whitespace/indents may be messed up because of how the text of your SQL is saved in your C# source file. Also note that some parameter types don't currently translate to this generated SQL. For example array parameters are not currently supported in `DebugSql`.

![img](https://adamosoftware.blob.core.windows.net:443/images/debug-sql2.png)

**Note** If incorrect SQL is causing an exception, write a `try` block to catch `QueryException`. It has a [DebugSql](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Exceptions/QueryException.cs#L15) property that you can inspect or paste into SSMS to see better what the problem is. In this example below, you can see I've entered some garbage text to cause this query to fail.

![img](https://adamosoftware.blob.core.windows.net:443/images/query-exception.png)

## Tracing and Exceptions

The `Execute*` methods all accept an optional `List<QueryTrace>` argument you can use to [capture info](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L96) about queries you're running. See [QueryTrace](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Models/QueryTrace.cs) to see what's captured. In addition to the `DebugSql` described above, the query duration and parameters are also captured. You can log or present trace data in your application to make troubleshooting easier. Here's what it looks like to capture traces:

```csharp
var traces = new List<QueryTrace>();
Labels = await new Labels() { OrgId = OrgId, IsActive = isActive }.ExecuteAsync(cn, traces: traces);
```
In a real app, I suggest having a `List<QueryTrace>` instance property on your controller or page to log all queries together. Then, decide whether to present in your UI based on a developer account flag, for example.

If a Dapper method throws an exception, it's [wrapped and thrown](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L102) as a [QueryException](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Exceptions/QueryException.cs), which is mostly the same info as a `QueryTrace` minus the elapsed time.

## OnQueryExecuted(Async)
If you want to implement a global logging approach to all your queries in an application, subclass `Query<T>` and override [OnQueryExecuted](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L109) and/or [OnQueryExecutedAsync](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_virtuals.cs#L11). Then use your subclass for all queries in place of `Query<T>`.