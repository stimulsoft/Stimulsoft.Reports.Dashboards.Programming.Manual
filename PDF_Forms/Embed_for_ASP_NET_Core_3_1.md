# Integrate PDF Forms with ASP.NET Core and Angular

The client imports `resize-observer-polyfill` and `@angular/animations`. Run `npm list @angular/core` in client and match the exact animations version to Angular Core.


Create an ASP.NET Core application with the .NET 10 SDK. This example serves Angular and the API from the same origin. Install a version of Node.js supported by Angular.


**Terminal**

```
...
dotnet new web -n Server -f net10.0
cd Server
dotnet add package Stimulsoft.PDF.Forms
npx @angular/cli new client --standalone --routing=false --style=css --ssr=false --skip-git --defaults
cd client
npm install stimulsoft-forms @angular/animations resize-observer-polyfill
cd ..
...
```

Use matching NuGet and `npm` releases. Replace `Program.cs` with the following code. ASP.NET Core serves the client from `wwwroot-build/browser`, so no CORS policy is needed.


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

Create a controller to initialize the form and process requests. PDF exports return a file response.


**Controllers/FormsController.cs**

```csharp
...
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Base.Json.Linq;
using Stimulsoft.Form.Web;

[Route("Forms/Action")]
public class FormsController : Controller
{
    [HttpPost]
    public async Task<IActionResult> Handle()
    {
        if (!Request.HasFormContentType) return BadRequest();
        var fields = await Request.ReadFormAsync();
        var raw = fields["data"].ToString();
        if (string.IsNullOrWhiteSpace(raw)) return BadRequest();

        var data = JObject.Parse(raw);
        if (data["action"]?.ToString() == "Initialize")
        return Json(StiWebForm.Initialize(data, null).Content);

        var result = StiWebForm.ProcessRequest(data);
        if (result.ContentType == "application/pdf" && result.Content is byte[] pdf)
        return File(pdf, "application/pdf");
        return Json(result.Content);
    }
}
...
```

In `client/angular.json`, add "`node_modules/stimulsoft-forms/theme.css`" after "`src/styles.css`" in `build.options.styles`. Replace `client/src/main.ts`. The `Loaded` `handler` creates a blank form. Add a save `handler` if you need to persist form data.


**client/src/main.ts**

```typescript
...
import { provideAnimations } from '@angular/platform-browser/animations';
import { Component } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient } from '@angular/common/http';
import { StimulsoftFormsModule, StimulsoftFormsService, StiInterfaceEvent, StiForm } from 'stimulsoft-forms';

@Component({
    selector: 'app-root',
    standalone: true,
    imports: [StimulsoftFormsModule],
    template: `
    <stimulsoft-forms
    [requestUrl]="'/Forms/Action'"
    [form]="form"
    [properties]="properties"
    (interfaceEvent)="onEvent($event)">
</stimulsoft-forms>
    `
})
class App {
    properties = { localization: 'en' };
    form!: StiForm;

    constructor(private service: StimulsoftFormsService) {}

    onEvent(event: StiInterfaceEvent) {
        if (event.name === 'Loaded' || event.name === 'FormNew') {
            this.form = this.service.createElement('Form');
        }
    }
}

bootstrapApplication(App, { providers: [provideHttpClient(), provideAnimations()] });
...
```

Run these commands from `Server`. Open the root URL printed by `dotnet run`. Rebuild Angular after changing the client.


**Terminal**

```
...
cd client
npx ng build --configuration development --output-path ../wwwroot-build
cd ..
dotnet run --no-launch-profile -- --webroot wwwroot-build/browser
...
```

If you host the client separately, restrict CORS to trusted origins and required methods. Protect the controller endpoints with authorization before deployment.
