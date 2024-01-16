In multi-tenant applications, a major concern is ensuring that queries are isolated to the correct customer or tenant -- with minimal and fail-safe effort. This feature is not built into Dapper.QX. Since there are so many ways to do it, and my approach is not complicated, I thought it better to offer a suggested approach rather than trying to make it a supported feature. In a nutshell you:

1. Have an interface that you apply to your own `TestableQuery` instances, such as `ITenantIsolated`. This defines a query parameter that a tenant-isolated query in your application should have:
<details>
    <summary>Example</summary>

```csharp
public interface ITenantIsolatedQuery
{
    int CustomerId { get; set; }
}
```

In this example I have a `CustomerId` property, but it could be any such property appropriate to your application. It should have both a getter and setter. The interface name doesn't matter, either -- all we need to do is convey that the query is expected always to run for a single tenant only.
</details>

2. Apply this interface on your `TestableQuery` classes.
<details>
    <summary>Example</summary>

```csharp
public class MySampleQuery : TestableQuery<MySampleResult>, ITenantIsolatedQuery
{
    MySampleQuery() : base("SELECT * FROM [dbo].[Something] WHERE [CustomerId] = @customerId ORDER BY [Whatever]")

    public int CustomerId { get; set; }

    public override IEnumerable<ITestableQuery> GetTestCasesInner()
    {
        yield return new MySampleQuery() { CustomerId = 1 };
    }
}
```

By using `ITenantIsolatedQuery`, we're forced to have a `CustomerId` property/parameter. You're not forced to apply it in the SQL, so you have to take some care there.
</details>