The use I've documented most for `Query<T>` is for SELECT queries, but there's actually nothing stopping you from using it with INSERT and UPDATE statements. This can be an alternative to writing stored procedures. If you need to wrap several insert or update actions in a transaction to assure consistent state, this works well also. I'll detail an example from my [SqlChartify](https://sqlchartify.azurewebsites.net/) project that demonstrates this. I have a "report copy" feature for promoting reports from Test to Production that looks like this.

![img](https://adamosoftware.blob.core.windows.net:443/images/sqlchartify-copy-reports.png)

A "report" in this context refers to the SQL behind it, the database connection it's related to, its defined parameters and chart configuration -- for example, the column-series mappings, as well as legends, colors, axis titles, and so on. "Copying" a report means transferring a report from one database connection to another, preserving its parameters and configuration. At the database level, this requires a series of INSERT statements that map new identity values to preserve foreign key relationships on newly-created rows. That may sound like a mouthful, so let's pause to understand the problem. Imagine a report with the `Id` 438. It has parameters and configuration with `ReportId` 438. When "copying" the report, it gets a new `Id` value that isn't known until the new report row is inserted. To complete the copy, the parameters and configuration rows must be inserted as well, but what's the new `ReportId`? Furthermore, what happens if one of the inserts fails? We don't want partial success -- the multi-step copy operation must succeed or fail as a unit.

Dapper.QX is a good fit for this problem because it gives us a way to run parameter-driven SQL statements with concise, testable C# -- while imposing very little abstraction. If you can write the SQL, you can wrap it in a `Query<T>` class and call your class instead. Furthermore, we can leverage Dapper's existing support for transactions to make it easy to assure consistent state -- that is, no partial success over multi-step operations.

Let's look at the actual UI components of this report copy feature -- the Post handler and Razor markup. Then we'll dive into the specific `Query<T>` classes.

This is what the Razor Pages submit button handler looks like. The outermost block opens the database connection. The next block within contains the `transaction` using block. Note how a `try` block is directly within it. You should follow this pattern with transactions: the last statement in the `try` should `Commit` the transaction, and the `catch` block should `Rollback`. The empty `throw` is up to you. I have a generic error handler at the application level [AzureTableLogger](https://github.com/adamosoftware/AzureTableLogger), so using `throw` here will trigger it if something goes wrong here, and take advantage of my logging and error UI. (Error handling and logging is a separate discussion.)

Next, we'll take a look at the query classes in use here: `CopyReports`, `GetCopiedReportIds`, `CopyConfig` and `CopyParams`:

```csharp
public async Task<RedirectResult> OnPostCopyReportsAsync(int sourceConnectionId, int destConnectionId, int[] reportIds)
{
    using (var cn = Data.GetConnection())
    {
        cn.Open();
        using (var txn = cn.BeginTransaction())
        {                    
            try
            {
                await new CopyReports()
                {
                    WorkspaceId = Data.WorkspaceId,
                    SourceConnectionId = sourceConnectionId,
                    DestConnectionId = destConnectionId,
                    LocalTime = DateTime.UtcNow,
                    UserName = User.Identity.Name,
                    ReportIds = reportIds
                }.ExecuteAsync(cn, txn);

                var copiedReports = await new GetCopiedReportIds()
                {
                    SourceConnectionId = sourceConnectionId,
                    DestConnectionId = destConnectionId,
                    ReportIds = reportIds
                }.ExecuteAsync(cn, txn);

                foreach (var copiedRpt in copiedReports)
                {
                    await new CopyConfig() { SourceReportId = copiedRpt.SourceId, DestReportId = copiedRpt.DestId, UserName = User.Identity.Name, LocalTime = DateTime.UtcNow }.ExecuteAsync(cn, txn);
                    await new CopyParams() { SourceReportId = copiedRpt.SourceId, DestReportId = copiedRpt.DestId, UserName = User.Identity.Name, LocalTime = DateTime.UtcNow }.ExecuteAsync(cn, txn);
                }
                txn.Commit();
            }
            catch
            {
                txn.Rollback();
                throw;
            }
        }                
    }

    return Redirect($"/Manage/Copy?SourceConnectionId={sourceConnectionId}&DestConnectionId={destConnectionId}");
}
```
For completeness' sake, here's what the relevant razor syntax looks like:
```html
<form method="post" asp-page-handler="CopyReports">
    <input type="hidden" name="SourceConnectionId" value="@Model.SourceConnectionId"/>
    <input type="hidden" name="DestConnectionId" value="@Model.DestConnectionId"/>
    <ul class="multi-column">
        @foreach (var rpt in Model.Reports)
        {
            <li class="no-bullet">
                <label>
                    <input type="checkbox" name="ReportIds" value="@rpt.Id" class="chk-@Model.TargetDivId"/>
                    <img src="~/images/ReportTypes/@(rpt.Type.ToString()).svg" style="width:20px;height:20px;display:inline-block"/>                                
                    <span>@rpt.Name</span>
                </label>                    
            </li>
        }
    </ul>
    <button class="btn btn-link chk-invert-selection" data-target="chk-@Model.TargetDivId" type="button">Invert Selection</button>    
    <button class="btn btn-primary" type="submit">Copy Reports</button>
</form>
```