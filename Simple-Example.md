Dapper.QX revolves around the [Query\<TResult\>](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs) class. Use this to encapsulate a SQL statement along with its available parameters. Here's a very simple case.
```
public class EmployeesResult
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime HireDate { get; set; }
}

public class Employees : Query<EmployeesResult>
{
    public Employees() : base("SELECT * FROM [dbo].[Employee] {where} ORDER BY [LastName], [FirstName]")

    [Where("[HireDate]>=@minHireDate")]
    public DateTime? MinHireDate { get; set; }

    [Where("[HireDate]<=@maxHireDate")]
    public DateTime? MaxHireDate { get; set; }
}
```
Use a query like this:
```
using (var cn = GetConnection())
{
    var results = await new Employees() { MinHireDate = new DateTime(2019, 1, 1) }.ExecuteAsync(cn);
}
```