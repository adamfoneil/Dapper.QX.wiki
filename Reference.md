# Attributes
Dapper.QX defines several [attributes](https://github.com/adamosoftware/Dapper.QX/tree/master/Dapper.QX/Attributes) you can apply to properties of your query classes to control what criteria is injected at runtime.

- [Case](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Case.cs) acts like a switch statement for including one of several criteria options in a query.
- [Join](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Join.cs) lets you include optional join clauses in a query. Requires a **{join}** token in the query to indicate where optional joins are inserted.
- [Offset](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Offset.cs) makes your query results pageable. Requires an **{offset}** token, and your query must have an `ORDER BY` clause.
- [OrderBy](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/OrderBy.cs) enables strong-typed order by clauses. Requires an **{orderBy}** token.
- [Parameter](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Parameter.cs) is used to set a parameter without injecting any corresponding SQL. Used in some less common cases.
- [Phrase](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Phrase.cs) is used to generate full text queries against a set of columns.
- [Where](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Where.cs) injects the specified criteria into a query when the corresponding property is set. Use with nullable properties only.

# Query\<TResult\> members
[string ResolveSql](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L24)`()`

[string ResolveSql](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L32)`(out DynamicParameters queryParams)`

[Task\<IEnumerable\<TResult\>\> ExecuteAsync](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L39)`(IDbConnection connection, IDbTransaction transaction = null, int? commandTimeout = null, CommandType? commandType = null, List<QueryTrace> traces = null)`

[Task\<TResult\> ExecuteSingleAsync](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L53)`(IDbConnection connection, IDbTransaction transaction = null, int? commandTimeout = null, CommandType? commandType = null, List<QueryTrace> traces = null)`

[Task\<TResult\> ExecuteSingleOrDefaultAsync](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L67)`(IDbConnection connection, IDbTransaction transaction = null, int? commandTimeout = null, CommandType? commandType = null, List<QueryTrace> traces = null)`

[IEnumerable\<dynamic\> TestExecuteHelper](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L116)`(IDbConnection connection)`

## Protected
[void OnQueryExecuted](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L109)`(QueryTrace queryTrace)` see also [QueryTrace](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Models/QueryTrace.cs)

[Task OnQueryExecutedAsync](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Query_virtuals.cs#L11)`(QueryTrace queryTrace)`