The best way to access generated SQL from a `Query<T>` is to make a small change to how you normally execute a query, then set a breakpoint on any of the `Execute*` methods. Right after the method executes, inspect the `ResolvedSql` or `DebugSql` properties. The `DebugSql` property is meant to be copied and pasted into SSMS and run as it contains parameter declarations to make it immediately executable. The `ResolvedSql` property is the same thing minus the parameter declarations. Let's say you're starting with this line to execute a query called `Labels`:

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

Note that the implementation for this is [here](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/QueryHelper_params.cs#L10).