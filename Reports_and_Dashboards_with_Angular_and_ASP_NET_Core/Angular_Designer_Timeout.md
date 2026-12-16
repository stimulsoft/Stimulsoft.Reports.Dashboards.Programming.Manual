# Timeout

Use the controller in Editing Reports. Set options in `Get` before `DesignerDataResult`. Add action checks inside `Post` before `ProcessRequestResult`. Replace matching handlers instead of duplicating them.


[Editing reports in Angular](Editing_Reports.md)


When working with the `StiAngularDesigner` component, you can set the timeout for various operations — [storing the report in the cache](#cachetimeout), [server response](#requesttimeout), and [query execution](#commandtimeout). The timeout setting is done using the component properties and report options.


### CacheTimeout Property


Sets the time in minutes that the server will store the rendered report since the last action of the viewer. The default setting is 10 minutes.


**DesignerController.Get**

```
...
var options = new StiAngularDesignerOptions
{
    Server =
    {
        CacheTimeout = 10
    }
};
...
```

Using cache will increase the speed of the report designer. See the chapter [Caching](Angular_Designer_Caching.md) for more information


### RequestTimeout Property


Sets the time to wait for a response from the server in seconds, after which an error will be generated. The default value is 30 seconds. For big reports, it is recommended to increase this value.


**DesignerController.Get**

```
...
var options = new StiAngularDesignerOptions
{
    Server =
    {
        RequestTimeout = 30
    }
};
...
```

### CommandTimeout Option


Also, for SQL data sources used in the report, you can specify the **Query Timeout** in seconds. The value of this property is stored in the report template for each SQL connection separately.


Below is an example of code that you may use to set the query timeout for the already created connection, and data sources in the report.


**DesignerController.Post**

```
...
if (request.Action == StiAction.GetReport)
return GetReport();
...
```


**DesignerController.cs**

```csharp
...
private IActionResult GetReport()
{
    StiReport report = new StiReport();
    report.Load(StiAngularHelper.MapPath(this, "Report.mrt"));
    ((StiSqlSource)report.Dictionary.DataSources["DataSourceName"]).CommandTimeout = 1000;

    return StiAngularDesigner.GetReportResult(this, report);
}
...
```
