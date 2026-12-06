# Engine

> **Information**
>
> A report can contain sub reports. By default, if the calculation mode of the main (calling) report is set to **Interpretation**, all nested reports will also be processed in this mode. However, if the calculation mode of the main report is set to **Compilation**, the nested reports will be processed according to their own calculation mode.
>
>
> However, it is possible to allow sub reports to be executed in **Compilation** mode regardless of the calculation mode of the main report. To do this, set the `AllowOpenSubReportWithCompilation` option to `true`. For example: `StiOptions.Engine.AllowOpenSubReportWithCompilation = true;`


> **Information**
>
> By default, a report can load files of the server and resources of its local network, for example, a data file by its path or an image from an internal address. If reports are uploaded or edited by users of your application, for example, in the web designer, this access can be restricted. To do this, set the `AllowLoadingServerResources` option to `false` before working with reports. For example: `StiBaseOptions.AllowLoadingServerResources = false;`
>
>
> In this case, only public **http** and **https** addresses are available to reports. Files of the server and addresses of its local network (`localhost`, `10.x.x.x`, `192.168.x.x` and others) are not loaded in:
>
> - file data sources (CSV, dBase, JSON, XML, Excel, GIS) and the OData connection;
> - the Image component (a file path, `file://` or a local network address), the Rich Text component and sub-reports;
> - images in Markdown and the Image element of dashboards;
> - external resources inside SVG images.
>
>
> The default value is `true`, so the behavior of existing applications does not change. In Stimulsoft Cloud the option is always disabled.

In this chapter you can read questions related to the capabilities of the report engine.


* [Data](Data/index.md)
* [Exports](Exports/index.md)
* [Report Inheritance](Report_Inheritance/index.md)
* [Scripts](Scripts/index.md)
* [Right to Left](Right_to_Left/index.md)
