# Additional Features of Preview

Use the controller in Editing Reports. Set options in `Get` before `DesignerDataResult`. Add action checks inside `Post` before `ProcessRequestResult`. Replace matching handlers instead of duplicating them.


[Editing reports in Angular](Editing_Reports.md)


> **Information**
>
> Since dashboards and reports use the same unified template format - MRT, methods for loading the template and working with data, the word “report” will be used in the documentation text.

The preview window of the **Angular Designer** component has a fully functional interactive **Angular Viewer** that can print and export reports, supports working with report parameters, dynamic sorting, interactive reports, collapsing and etc. To use these features, you do not need any additional settings for the report designer.


In any of the above actions, you can work with the report template, for example, change its properties and parameters, connect new data for rendering.


**DesignerController.Post**

```
...
if (request.Action == StiAction.ExportReport)
return ExportReport();
...
```


**DesignerController.cs**

```csharp
...
private IActionResult ExportReport()
{
    StiReport report = StiAngularDesigner.GetActionReportObject(this);
    // ...

    return StiAngularDesigner.ExportReportResult(this, report);
}
...
```


> **Information**
>
> If you do not need any of these additional options to preview the report (for example, exporting or printing a report), you can disable them using the appropriate properties of the **Angular Designer** component.
