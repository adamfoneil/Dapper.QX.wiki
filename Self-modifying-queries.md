Sometimes, the SQL of your query is more dynamic than you can represent with just [properties](https://github.com/adamfoneil/Dapper.QX/wiki/Using-query-properties). To get around this limitation, you can add **macro** placeholders within your query, then override the [ResolveMacrosAsync](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L122) method provide the dynamic SQL to your query along with a `DynamicParameters` object. Macros are any text surrounded by double brackets. For example, this query has a macro called **huzzah**:

```csharp
public class WhateverQuery() : Query<WhateverType>
{
    public WhateverQuery() : base(
        @"SELECT *
        FROM [MagnificentTable]
        WHERE [Something]=@something <<huzzah>>")

    protected override async Task<(Dictionary<string, string> inserts, DynamicParameters parameters)> ResolveMacrosAsync(
        IDbConnection connection, IEnumerable<string> macros)
    {
        var insert = new Dictionary<string, string>()
        {
            ["<<huzzah>>"] = " AND [Field1] LIKE CONCAT('%', @field1, '%')"
        }

        var dp = new DynamicParameters();
        dp.Add("field1", "adventure awaits");
        return await Task.FromResult((insert, dp));
    }
}
```

This is a silly example that you wouldn't need a macro for in practice. This merely demonstrates the syntax. A more realistic case is when your dynamic SQL is itself the result of another query.