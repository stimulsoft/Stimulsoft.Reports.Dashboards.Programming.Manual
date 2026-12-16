# Reports and Dashboards for Blazor

**Blazor** is a cross-platform technology for creating Web applications for Windows, Linux, and macOS. We offer tools for creating, displaying, converting reports using this technology. Two options of this technology are supported - **Blazor Server**, a distributed system, where all logic is executed on the server-side, and the visual part is displayed on the client; **Blazor WebAssembly**, where all product modules are loaded and run directly in the Web browser window.


**Terminal**

```
...
dotnet add package Stimulsoft.Reports.Blazor
dotnet list package --include-transitive
...
```

For a .NET 10 project using `Stimulsoft.Reports.Blazor`, check the resolved version of `Microsoft.AspNetCore.WebUtilities`. If NuGet reports `NU1903` (`GHSA-x33c-w48q-qrgc`), reference a patched release compatible with your target framework. Keep a newer patched version if already installed.


**Terminal**

```
...
dotnet add package Microsoft.AspNetCore.WebUtilities
...
```


| Tools for creating and editing reports: | Tools for viewing and converting reports: |
| --- | --- |
| [Blazor Designer](Using_Web_Designer/index.md) | [Blazor Viewer](Using_Web_Viewer/index.md) |

[System requirements and packages](../../Introduction/System_Requirements.md)
