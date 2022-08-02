# Attributes
Dapper.QX defines several [attributes](https://github.com/adamosoftware/Dapper.QX/tree/master/Dapper.QX/Attributes) you can apply to properties of your query classes to control what criteria is injected at runtime.

- [Case](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Case.cs) acts like a switch statement for including one of several criteria options in a query.
- [Join](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Join.cs) lets you include optional join clauses in a query. Requires a **{join}** token in the query to indicate where optional joins are inserted.
- [Offset](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Offset.cs) makes your query results pageable. Requires an **{offset}** token, and your query must have an `ORDER BY` clause. See [Paginated Queries](https://github.com/adamfoneil/Dapper.QX/wiki/Paginated-Queries)
- [OrderBy](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/OrderBy.cs) enables strong-typed order by clauses. Requires an **{orderBy}** token. See [Dynamic Sorting](https://github.com/adamfoneil/Dapper.QX/wiki/Dynamic-Sorting)
- [Parameter](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Parameter.cs) is used to set a parameter without injecting any corresponding SQL. Used in some less common cases.
- [Phrase](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Phrase.cs) is used to generate full text queries against a set of columns.
- [Where](https://github.com/adamosoftware/Dapper.QX/blob/master/Dapper.QX/Attributes/Where.cs) injects the specified criteria into a query when the corresponding property is set. Use with nullable properties only.
- [Top](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Attributes/Top.cs) inserts a dynamic `TOP` clause in your query. [Example](https://github.com/adamfoneil/Dapper.QX/blob/master/Testing/Queries/TypicalQuery.cs#L26). Requires a `{top}` token in your SQL.

# Dapper.QX.PageableQuery [PageableQuery.cs](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/PageableQuery.cs#L11)
## Properties
- int? [Page](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/PageableQuery.cs#L18)
## Methods
- Task\<int\> [GetPageCountAsync](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/PageableQuery.cs#L22)
 (IDbConnection connection, [ int newPageSize ])

# Dapper.QX.Query
## Properties
- string [Sql](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L22)
- string [ResolvedSql](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L23)
- string [DebugSql](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L24)
- DynamicParameters [Parameters](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L25)
## Methods
- string [ResolveSql](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L27)
 ([ int newPageSize ])
- string [ResolveSql](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L32)
 (DynamicParameters queryParams, [ Action<DynamicParameters> setParams ], [ int newPageSize ])
- Task\<IEnumerable\<TResult\>\> [ExecuteAsync](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L41)
 (IDbConnection connection, [ IDbTransaction transaction ], [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ], [ int newPageSize ])
- Task\<TResult\> [ExecuteSingleAsync](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L55)
 (IDbConnection connection, [ IDbTransaction transaction ], [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ])
- Task\<TResult\> [ExecuteSingleOrDefaultAsync](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L69)
 (IDbConnection connection, [ IDbTransaction transaction ], [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ])
- IEnumerable\<dynamic\> [TestExecuteHelper](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L150)
 (IDbConnection connection)
- Task\<IEnumerable\<TResult\>\> [ExecuteAsync](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_func.cs#L11)
 (Func<IDbConnection> getConnection, [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ], [ int newPageSize ])
- Task\<TResult\> [ExecuteSingleAsync](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_func.cs#L19)
 (Func<IDbConnection> getConnection, [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ])
- Task\<TResult\> [ExecuteSingleOrDefaultAsync](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_func.cs#L27)
 (Func<IDbConnection> getConnection, [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ])
- IEnumerable\<TResult\> [Execute](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_func.cs#L35)
 (Func<IDbConnection> getConnection, [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ], [ int newPageSize ])
- [TResult](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L15) [ExecuteSingle](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_func.cs#L43)
 (Func<IDbConnection> getConnection, [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ])
- [TResult](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L15) [ExecuteSingleOrDefault](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_func.cs#L51)
 (Func<IDbConnection> getConnection, [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ])
- IEnumerable\<TResult\> [Execute](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_sync.cs#L13)
 (IDbConnection connection, [ IDbTransaction transaction ], [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ], [ int newPageSize ])
- [TResult](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L15) [ExecuteSingle](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_sync.cs#L27)
 (IDbConnection connection, [ IDbTransaction transaction ], [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ])
- [TResult](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_base.cs#L15) [ExecuteSingleOrDefault](https://github.com/adamfoneil/Dapper.QX/blob/master/Dapper.QX/Query_sync.cs#L41)
 (IDbConnection connection, [ IDbTransaction transaction ], [ int? commandTimeout ], [ CommandType? commandType ], [ List<QueryTrace> traces ], [ Action<DynamicParameters> setParams ])
