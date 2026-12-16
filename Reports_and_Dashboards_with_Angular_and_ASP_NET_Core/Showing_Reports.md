# Showing Reports

> **Notice**
>
> When a report is assigned to a viewer component, it is automatically generated. You only need to call the `report.Render()` method if you want to perform specific actions with the rendered report before it is displayed in the viewer.

To show the report, you need to add the `stimulsoft-viewer-angular` component to the template and set it to the minimum required properties: request URL template & action name.


**Angular template**

```
...
<stimulsoft-viewer-angular
[requestUrl]="'/Viewer/{action}'"
[action]="'InitViewer'"
[height]="'100vh'">
</stimulsoft-viewer-angular>
...
```

And in the view controller, specify the necessary actions.


**ViewerController.cs**

```csharp
...
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Angular;
using Stimulsoft.Report.Web;

[Route("Viewer/[action]")]
public class ViewerController : Controller
{
    [HttpPost]
    public IActionResult InitViewer()
    {
        var request = StiAngularViewer.GetRequestParams(this);
        var options = new StiAngularViewerOptions();
        options.Actions.GetReport = nameof(GetReport);
        options.Actions.ViewerEvent = nameof(ViewerEvent);
        return StiAngularViewer.ViewerDataResult(request, options);
    }

    [HttpPost]
    public IActionResult GetReport()
    {
        var report = StiReport.CreateNewReport();
        report.Load(StiAngularHelper.MapPath(this, "Reports/SimpleList.mrt"));
        return StiAngularViewer.GetReportResult(this, report);
    }

    [HttpPost]
    public IActionResult ViewerEvent() =>
    StiAngularViewer.ViewerEventResult(this);
}
...
```

`InitViewer` returns the URL actions. The viewer calls `GetReport` to load the template and `ViewerEvent` to process subsequent requests.


> **Information**
>
> The `ViewerEvent` action is mandatory. Without it, the correct operation of the viewer is not possible.

![](../images/topics/Reports_and_Dashboards_with_Angular_and_ASP_NET_Core.Showing_Reports_1.png)


If the report was not rendered before showing, the **Angular Viewer** component will automatically render it. So you can use report templates and rendered reports to display reports.


**ViewerController.cs**

```csharp
...
public IActionResult GetReport()
{
    StiReport report = new StiReport();
    report.LoadDocument(StiAngularHelper.MapPath(this, "Reports/SimpleList.mdc"));

    return StiAngularViewer.GetReportResult(this, report);
}
...
```
