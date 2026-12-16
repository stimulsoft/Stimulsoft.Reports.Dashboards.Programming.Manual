# Reports.JS with React

This client-only example runs Reports.JS in the browser. Install Node.js 22.16 or a compatible version. To process reports on the server instead, use the ASP.NET Core integration.


[React + ASP.NET Core](../../Reports_with_React_and_ASP_NET_Core/Get_Started.md)


**Terminal**

```
...
mkdir client
cd client
npm init -y
npm install react react-dom vite stimulsoft-dashboards-js
...
```

Create `public/scripts` and copy the four files listed below from `node_modules/stimulsoft-dashboards-js/Scripts`. Preserve their order. Put a report with embedded data in `public/reports/SimpleList.mrt`. Only use templates and data that may be downloaded by the client.


Create `index.html` and `main.jsx` in the `client` directory.


**index.html**

```html
...
<!doctype html>
<html><head><meta charset="utf-8">
        <script src="/scripts/stimulsoft.reports.js"></script>
        <script src="/scripts/stimulsoft.dashboards.js"></script>
        <script src="/scripts/stimulsoft.viewer.js"></script>
        <script src="/scripts/stimulsoft.designer.js"></script>
    </head><body>
        <div id="root"></div>
        <script type="module" src="/main.jsx"></script>
    </body></html>
...
```


**main.jsx**

```
...
import React, { useEffect } from 'react';
import { createRoot } from 'react-dom/client';

function App() {
    useEffect(() => {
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
    }, []);

    return <div id="content" />;
}

createRoot(document.getElementById('root')).render(<App />);
...
```


**Terminal**

```
...
npx vite
...
```

Open the address printed in the terminal to view `SimpleList`. To open a blank designer, append `#design` to the URL and reload the page. The server must serve .mrt files as static assets.
