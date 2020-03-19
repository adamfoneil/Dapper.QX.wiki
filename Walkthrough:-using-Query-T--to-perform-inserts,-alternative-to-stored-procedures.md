The use I've documented most for `Query<T>` is for SELECT queries, but there's actually nothing stopping you from using it with INSERT and UPDATE statements. This can be an alternative to writing stored procedures. If you need to wrap several insert or update actions in a transaction to assure consistent state, this works well also. I'll detail an example from my [SqlChartify](https://sqlchartify.azurewebsites.net/) project that demonstrates this. I have a "report copy" feature for promoting reports from Test to Production that looks like this:

![img](https://adamosoftware.blob.core.windows.net:443/images/sqlchartify-copy-reports.png)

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