# Reports.JS with Angular

This client-only example runs Reports.JS in the browser. Install Node.js 22.16 or a compatible version. To process reports on the server instead, use the ASP.NET Core integration.


[Angular + ASP.NET Core](../../Reports_and_Dashboards_with_Angular_and_ASP_NET_Core/Get_Started.md)


**Terminal**

```
...
npx @angular/cli new client --standalone --routing=false --style=css --ssr=false --skip-git --defaults
cd client
npm install stimulsoft-dashboards-js
...
```

Create `public/scripts` and copy the four files listed below from `node_modules/stimulsoft-dashboards-js/Scripts`. Preserve their order. Put a report with embedded data in `public/reports/SimpleList.mrt`. Only use templates and data that may be downloaded by the client.


Insert the scripts before the closing head tag in `src/index.html`. Replace `src/main.ts`. Keep the default application builder.


**src/index.html**

```html
...
<script src="/scripts/stimulsoft.reports.js"></script>
<script src="/scripts/stimulsoft.dashboards.js"></script>
<script src="/scripts/stimulsoft.viewer.js"></script>
<script src="/scripts/stimulsoft.designer.js"></script>
...
```


**src/main.ts**

```typescript
...
import { AfterViewInit, Component } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';

declare const Stimulsoft: any;

@Component({
    selector: 'app-root',
    standalone: true,
    template: '<div id="content"></div>'
})
class App implements AfterViewInit {
    ngAfterViewInit() {
        const report = new Stimulsoft.Report.StiReport();
        if (location.hash === '#design') {
            const designer = new Stimulsoft.Designer.StiDesigner(null, 'Designer', false);
            designer.report = report;
            designer.renderHtml('content');
        } else {
            report.loadFile('/reports/SimpleList.mrt');
            const viewer = new Stimulsoft.Viewer.StiViewer(null, 'Viewer', false);
            viewer.report = report;
            viewer.renderHtml('content');
        }
    }
}

bootstrapApplication(App);
...
```


**Terminal**

```
...
npx ng serve
...
```

Open the address printed in the terminal to view `SimpleList`. To open a blank designer, append `#design` to the URL and reload the page. The server must serve .mrt files as static assets.
