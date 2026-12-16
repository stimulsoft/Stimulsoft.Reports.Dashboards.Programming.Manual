# Getting Started

This example serves the React client and the ASP.NET Core API from the same origin. Install the .NET 10 SDK and Node.js 22.16 or a compatible version. Use matching releases of the server and client packages.


**Terminal**

```
...
dotnet new web -n Server -f net10.0
cd Server
dotnet add package Stimulsoft.Reports.React
mkdir client
cd client
npm init -y
npm install react react-dom stimulsoft-viewer-react vite
...
```

Replace `Program.cs` and create `Controllers/ViewerController.cs` in `Server`. Place a self-contained template in `Reports/SimpleList.mrt`. The server selects a fixed file outside the web root. For multiple reports, map authorized report IDs to server paths. Never concatenate a request value with the directory `name`.


**Program.cs**

```csharp
...
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddMemoryCache();

var app = builder.Build();
app.UseDefaultFiles();
app.UseStaticFiles();
app.MapControllers();
app.Run();
...
```


**Controllers/ViewerController.cs**

```csharp
...
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.React;
using Stimulsoft.Report.Web;

[Route("Viewer/[action]")]
public class ViewerController : Controller
{
    [HttpPost]
    public IActionResult InitViewer()
    {
        var request = StiReactViewer.GetRequestParams(this);
        var options = new StiReactViewerOptions();
        options.Actions.GetReport = nameof(GetReport);
        options.Actions.ViewerEvent = nameof(ViewerEvent);
        return StiReactViewer.ViewerDataResult(request, options);
    }

    [HttpPost]
    public IActionResult GetReport()
    {
        var report = StiReport.CreateNewReport();
        report.Load(StiReactHelper.MapPath(this, "Reports/SimpleList.mrt"));
        return StiReactViewer.GetReportResult(this, report);
    }

    [HttpPost]
    public IActionResult ViewerEvent() =>
    StiReactViewer.ViewerEventResult(this);
}
...
```

Create these two files in client. The component replaces `{action}` with the action name returned by the server.


**client/index.html**

```html
...
<!doctype html><html><body><div id="root"></div><script type="module" src="/main.jsx"></script></body></html>
...
```


**client/main.jsx**

```
...
import React from 'react';
import { createRoot } from 'react-dom/client';
import { StimulsoftViewer } from 'stimulsoft-viewer-react';

createRoot(document.getElementById('root')).render(
<StimulsoftViewer
requestUrl="/Viewer/{action}"
action="InitViewer"
height="100vh"
/>
);
...
```

Run from client and open the URL printed by ASP.NET Core. The first page of `SimpleList` appears. This configuration needs no CORS middleware. For separate origins, allow only the trusted client origin and required methods. Protect the endpoints with authorization before deployment.


**Terminal**

```
...
npx vite build
cd ..
dotnet run --no-launch-profile -- --webroot client/dist
...
```
