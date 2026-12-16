# Step by Step for Browser

Create `index.html` and place a report with embedded data in `reports/SimpleList.mrt`. Serve both files from the same HTTP origin. Use only data that the visitor may download.


**index.html**

```html
...
<!doctype html>
<html><head>
        <meta charset="utf-8">
        <script src="https://cdn.jsdelivr.net/npm/stimulsoft-dashboards-js/Scripts/stimulsoft.reports.js"></script>
        <script src="https://cdn.jsdelivr.net/npm/stimulsoft-dashboards-js/Scripts/stimulsoft.dashboards.js"></script>
        <script src="https://cdn.jsdelivr.net/npm/stimulsoft-dashboards-js/Scripts/stimulsoft.viewer.js"></script>
        <script src="https://cdn.jsdelivr.net/npm/stimulsoft-dashboards-js/Scripts/stimulsoft.designer.js"></script>
    </head><body>
        <div id="content"></div>
        <script>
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
        </script>
    </body></html>
...
```

Open the root URL to view the report. To start the designer with a blank report, append `#design` to the URL and reload the page.
