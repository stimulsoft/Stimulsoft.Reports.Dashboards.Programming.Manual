# Calling Designer from Viewer

Enable the Design button in `InitViewer`. Import both Angular modules, add editing = `false` to the component and switch templates on the design event. Both controllers load the same server-side template.


**ViewerController.cs**

```csharp
...
public IActionResult InitViewer()
{
    var requestParams = StiAngularViewer.GetRequestParams(this);
    var options = new StiAngularViewerOptions();
    options.Actions.GetReport = "GetReport";
    options.Actions.ViewerEvent = "ViewerEvent";

    options.Toolbar.ShowDesignButton = true;

    return StiAngularViewer.ViewerDataResult(requestParams, options);
}
...
```


**Angular template**

```
...
@if (editing) {
    <stimulsoft-designer-angular
    [requestUrl]="'/api/designer'"
    [height]="'100vh'">
</stimulsoft-designer-angular>
} @else {
<stimulsoft-viewer-angular
[requestUrl]="'/Viewer/{action}'"
[action]="'InitViewer'"
(design)="editing = true"
[height]="'100vh'">
</stimulsoft-viewer-angular>
}
...
```
