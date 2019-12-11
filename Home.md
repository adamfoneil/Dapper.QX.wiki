I know that inline SQL is a divisive topic. I love and use Linq to objects often, but have never enjoyed Linq to Entities because I don't like how it handles dynamic criteria, its strange outer join syntax, and the complications around debugging and working with generated SQL. At the same time, it's true that thoughtless use of inline SQL brings significant liabilities to a code base. With this in mind, I created Dapper.QX as both a productivity layer and testing framework for inline SQL. I based it on [Dapper](https://github.com/StackExchange/Dapper) since it handles low-level query execution and mapping of results to CLR types really well.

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
