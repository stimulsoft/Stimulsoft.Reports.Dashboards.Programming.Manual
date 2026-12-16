# Editing Reports

[Set up the application](Get_Started.md)


In the sample application, install the designer package from the client directory. Add the controller, replace `client/src/main.ts`, rebuild the client and start the server.


**client**

```
...
npm install stimulsoft-designer-angular
...
```


**client/src/main.ts**

```typescript
...
import { Component } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient } from '@angular/common/http';
import { StimulsoftDesignerModule } from 'stimulsoft-designer-angular';

@Component({
    selector: 'app-root',
    standalone: true,
    imports: [StimulsoftDesignerModule],
    template: `
    <stimulsoft-designer-angular
    [requestUrl]="'/api/designer'"
    [height]="'100vh'">
</stimulsoft-designer-angular>
    `
})
class App {}

bootstrapApplication(App, { providers: [provideHttpClient()] });
...
```


**Controllers/DesignerController.cs**

```csharp
...
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Angular;
using Stimulsoft.Report.Web;

[Route("api/designer")]
public class DesignerController : Controller
{
    [HttpGet]
    public IActionResult Get()
    {
        var request = StiAngularDesigner.GetRequestParams(this);
        if (request.Action != StiAction.Undefined)
        return StiAngularDesigner.ProcessRequestResult(this);

        var options = new StiAngularDesignerOptions();
        return StiAngularDesigner.DesignerDataResult(request, options);
    }

    [HttpPost]
    public IActionResult Post()
    {
        var request = StiAngularDesigner.GetRequestParams(this);
        if (request.ComponentType == StiComponentType.Designer)
        {
            if (request.Action == StiAction.GetReport)
            return GetReport();
            if (request.Action == StiAction.SaveReport)
            return SaveReport();
        }
        return StiAngularDesigner.ProcessRequestResult(this);
    }

    private IActionResult GetReport()
    {
        var report = StiReport.CreateNewReport();
        report.Load(StiAngularHelper.MapPath(this, "Reports/SimpleList.mrt"));
        return StiAngularDesigner.GetReportResult(this, report);
    }

    private IActionResult SaveReport()
    {
        var report = StiAngularDesigner.GetReportObject(this);
        var path = StiAngularHelper.MapPath(this, "Reports/Edited.mrt");
        report.Save(path);
        return StiAngularDesigner.SaveReportResult(this);
    }
}
...
```

The designer loads `Reports/SimpleList.mrt`. Change the title and save. The server overwrites `Reports/Edited.mrt`, so grant the application write access to Reports. For multiple users, isolate templates by access rights.
