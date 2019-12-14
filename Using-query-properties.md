Make `Query<TResult>` classes useful by adding properties to define a mix of required and optional parameters. (Hereafter shortened to `Query`.) In a typical application, you may have one result class that is queried many different ways. This is what Dapper.QX is meant for.

To define **required** parameters in a query, include the parameter name somewhere in the SQL. For example:
```
public class MyQuery : Query<T>
{
    public MyQuery() : base("SELECT * FROM [Customer] WHERE [Id]=@customerId") { }

    public int CustomerId { get; set; }
}
```
Because `@customerId` appears in the SQL, it's a required parameter. It has a corresponding property `CustomerId` that is not nullable, indicating that it always has a value. Accordingly, we might infer in this case that this query always returns a single row. This is probably not useful in practice, so let's address with optional parameters.

To define **optional** parameters in a query, don't include them in the SQL, and instead attach a `[Where]` or `[Case]` attribute to parameter's corresponding property. Also, make sure you include a **{where}** or **{andWhere}** token somewhere in your SQL. For example:
```
public class MyQuery : Query<T>
{
    public MyQuery() : base("SELECT * FROM [Customer] {where}") { }

    [Where("[Id]=@customerId")]
    public int? CustomerId { get; set; }
}
```
Now, we can call `MyQuery` with or without a `CustomerId`. In examples below, I'm assuming there's a connection variable in scope named `cn`.
```
var results = await new MyQuery() { CustomerId = 2294 }.ExecuteAsync(cn);
```
Now without a `CustomerId`:
```
var results = await new MyQuery().ExecuteAsync(cn);
```