# Preview

Use the controller in Editing Reports. Set options in `Get` before `DesignerDataResult`. Add action checks inside `Post` before `ProcessRequestResult`. Replace matching handlers instead of duplicating them.


[Editing reports in Angular](Editing_Reports.md)


> **Information**
>
> Since dashboards and reports use the same unified template format - MRT, methods for loading the template and working with data, the word “report” will be used in the documentation text.

The **Angular Designer** component provides the ability to preview reports. To preview the report, just go to the appropriate tab in the designer window. The report template will be transferred to the server side, rendered and displayed in the embedded viewer.


![](../images/topics/Reports_and_Dashboards_with_Angular_and_ASP_NET_Core.Preview_1.png)


Before previewing the report, it is possible to perform any necessary actions, for example, connect data for the report. To do this, you can use the special `PreviewReport` action that will be called before previewing the report.


**DesignerController.Post**

```
...
if (request.Action == StiAction.PreviewReport)
return PreviewReport();
...
```


**DesignerController.cs**

```csharp
...
private IActionResult PreviewReport()
{
    StiReport report = StiAngularDesigner.GetActionReportObject(this);

    DataSet data = new DataSet("Demo");
    data.ReadXml(StiAngularHelper.MapPath(this, "Data/Demo.xml"));
    report.RegData(data);

    return StiAngularDesigner.PreviewReportResult(this, report);
}
...
```
