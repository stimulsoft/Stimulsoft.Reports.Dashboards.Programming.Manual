# Additional Methods

Use the controller in Editing Reports. Set options in `Get` before `DesignerDataResult`. Add action checks inside `Post` before `ProcessRequestResult`. Replace matching handlers instead of duplicating them.


[Editing reports in Angular](Editing_Reports.md)


> **Information**
>
> Since dashboards and reports use the same unified template format - MRT, methods for loading the template and working with data, the word “report” will be used in the documentation text.

For **Angular Designer**, there are several additional methods that are used to get the object of the currently edited report, parameters of the current state of the designer and other useful data. These methods can be used in any actions of the designer.


### The GetReportObject() Method

Returns the report object with which the designer is currently working. It is possible to perform the necessary actions with it - register new data sets, change report properties, assign parameters or load another report to the object. Then, the report can be returned to the designer, specifying it as a parameter in the resulting action method.


**DesignerController.cs**

```csharp
...
private IActionResult ExportReport()
{
    StiReport report = StiAngularDesigner.GetReportObject(this);
    report.ReportName = "MyReportName";

    return StiAngularDesigner.ExportReportResult(this, report);
}
...
```

### The GetActionReportObject() method

Returns the report object that will be used for the particular action. For example, for the `OpenReport` action, this method returns a report loaded from the local disk of the computer. For the `PreviewReport` action, the method returns a prepared copy of the report for preview.


**DesignerController.cs**

```csharp
...
private IActionResult OpenReport()
{
    StiReport report = StiAngularDesigner.GetActionReportObject(this);

    // Register data for the opened report, if necessary
    DataSet data = new DataSet("Demo");
    data.ReadXml(StiAngularHelper.MapPath(this, "Data/Demo.xml"));
    report.RegData(data);
    report.Dictionary.Synchronize();

    return StiAngularDesigner.GetReportResult(this, report);
}
...
```

### The GetRouteValues() method

Returns values for URLs with which the designer page was opened. Thus, it is possible to get the initial collection of page parameters to run the designer and use these values for any checks and conditions.


**DesignerController.cs**

```csharp
...
private IActionResult ExportReport()
{
    RouteValueDictionary routeValues = StiAngularDesigner.GetRouteValues(this);

    return StiAngularDesigner.ExportReportResult(this);
}
...
```

You can also get values of URL parameters by parameter `name`, specifying it as the parameter of the called action of the designer.


**DesignerController.cs**

```csharp
...
private IActionResult ExportReport(string id)
{
    return StiAngularDesigner.ExportReportResult(this);
}
...
```

### The GetRequestParams() method

Returns all parameters of the current state of the designer passed to the server side. They can be useful for determining the type of action that the designer is currently executing - for example, to determine the type of export, as well as all action parameters.


**DesignerController.cs**

```csharp
...
private IActionResult ExportReport()
{
    StiRequestParams requestParams = StiAngularDesigner.GetRequestParams(this);
    if (requestParams.ExportFormat == StiExportFormat.Pdf)
    {
        StiReport report = StiAngularDesigner.GetReportObject(this);

        // Some action with report for the PDF export
        // ...

        return StiAngularDesigner.ExportReportResult(this, report);
    }

    return StiAngularDesigner.ExportReportResult(this);
}
...
```

### The GetExportSettings() method

Returns all parameters of the current report export. The type of the parameter object will correspond to the type of export selected in the report preview menu. Any export parameters can be changed and passed to the input of the resulting method. In this case, the report will be exported with the parameters transferred.


**DesignerController.cs**

```csharp
...
private IActionResult ExportReport()
{
    StiExportSettings settings = StiAngularDesigner.GetExportSettings(this);
    if (settings.GetExportFormat() == StiExportFormat.Pdf)
    {
        StiPdfExportSettings pdfSettings = (StiPdfExportSettings)settings;
        pdfSettings.EmbeddedFonts = true;
        pdfSettings.AllowEditable = StiPdfAllowEditable.No;
        return StiAngularDesigner.ExportReportResult(this, settings);
    }

    return StiAngularDesigner.ExportReportResult(this);
}
...
```

### The MapPath() and MapWebRootPath() methods

Returns the absolute path, respectively, to the application or wwwroot directory. You can use this to upload report templates files, data files, etc. These methods are located in the `StiAngularHelper` static class.


**DesignerController.cs**

```csharp
...
private IActionResult GetReport()
{
    StiReport report = new StiReport();
    report.Load(StiAngularHelper.MapPath(this, "Reports/SimpleList.mrt"));

    return StiAngularDesigner.GetReportResult(this, report);
}
...
```
