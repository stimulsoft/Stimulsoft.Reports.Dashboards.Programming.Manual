# Creating New Reports

Use the controller in Editing Reports. Set options in `Get` before `DesignerDataResult`. Add action checks inside `Post` before `ProcessRequestResult`. Replace matching handlers instead of duplicating them.


[Editing reports in Angular](Editing_Reports.md)


> **Information**
>
> Since dashboards and reports use the same unified template format - MRT, methods for loading the template and working with data, the word “report” will be used in the documentation text.

To run the report designer with a new (empty) report, it is enough to create a new report in the `GetReport` action and return it to the designer. If necessary, you can load data for the report, or perform any other necessary actions.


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

    return StiAngularDesigner.GetReportResult(this, report);
}
...
```

You can also create a new report using the main menu of the designer. The `CreateReport` action is used to load data for a new report or perform any other necessary actions. This action will be called when creating a new empty report or when creating a report using the wizard.


**DesignerController.Post**

```
...
if (request.Action == StiAction.CreateReport)
return CreateReport();
...
```


**DesignerController.cs**

```csharp
...
private IActionResult CreateReport()
{
    StiReport report = new StiReport();
    //var newDashboard = StiReport.CreateNewDashboard();

    // Register data for the new report, if necessary
    DataSet data = new DataSet("Demo");
    data.ReadXml(StiAngularHelper.MapPath(this, "Data/Demo.xml"));
    report.RegData(data);
    //newDashboard.RegData(data);
    report.Dictionary.Synchronize();
    //newDashboard.Dictionary.Synchronize();

    return StiAngularDesigner.GetReportResult(this, report);
    //return StiAngularDesigner.GetReportResult(this, newDashboard);
}
...
```
