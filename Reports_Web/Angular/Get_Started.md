# Get Started

Create an ASP.NET Core application with the .NET 10 SDK. This example serves Angular 20 and the API from the same origin. Install a version of Node.js supported by Angular 20.

**Terminal**

```
dotnet new web -n Server -f net10.0
cd Server
dotnet add package Stimulsoft.Reports.Angular --version 2026.4.5
npx @angular/cli@20 new client --standalone --routing=false --style=css --ssr=false --skip-git --defaults
cd client
npm install stimulsoft-viewer-angular@2026.4.5
cd ..
```

Use matching NuGet and npm releases. The example was compiled with 2026.4.5. Replace Program.cs with the following code. ASP.NET Core serves the client from wwwroot-build/browser, so no CORS policy is needed.

**Program.cs**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddMemoryCache();

var app = builder.Build();
app.UseDefaultFiles();
app.UseStaticFiles();
app.MapControllers();
app.Run();
```

Place a report template with accessible data in Server/Reports/SimpleList.mrt. Create the Controllers folder. The server selects the template without taking a file name from the client.

**Controllers/ViewerController.cs**

```csharp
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
```

Replace client/src/main.ts. The viewer substitutes the action name for {action}. InitViewer registers the handlers for loading the report and processing viewer events.

**client/src/main.ts**

```typescript
import { Component } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient } from '@angular/common/http';
import { StimulsoftViewerModule } from 'stimulsoft-viewer-angular';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [StimulsoftViewerModule],
  template: `
    <stimulsoft-viewer-angular
      [requestUrl]="'/Viewer/{action}'"
      [action]="'InitViewer'"
      [height]="'100vh'">
    </stimulsoft-viewer-angular>
  `
})
class App {}

bootstrapApplication(App, { providers: [provideHttpClient()] });
```

Run these commands from Server. Open the root URL printed by dotnet run. Rebuild Angular after changing the client.

**Terminal**

```
cd client
npx ng build --configuration development --output-path ../wwwroot-build
cd ..
dotnet run --no-launch-profile -- --webroot wwwroot-build/browser
```

If you host the client separately, restrict CORS to trusted origins and required methods. Protect the controller endpoints with authorization before deployment.

The first page of the report appears in the browser. Check page navigation and PDF export.

For the additional examples, include the required namespaces at the top of your controller. Adjust the paths and data source names to match your project.

**C#**

```csharp
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Angular;
using Stimulsoft.Report.Web;
using System.Data;
using System.Drawing;
using System.Collections.Specialized;
using Stimulsoft.Report.Dictionary;
using Stimulsoft.Report.Export;
using Stimulsoft.Report.Mvc;
using Stimulsoft.Base;
using Stimulsoft.Base.Helpers;
```
