# Reports and Dashboards for Blazor

**Terminal**

```
dotnet add package Stimulsoft.Reports.Blazor --version 2026.4.5
dotnet list package --include-transitive
```

For a .NET 10 project using Stimulsoft.Reports.Blazor 2026.4.5, check the resolved version of Microsoft.AspNetCore.WebUtilities. If NuGet reports NU1903 for 10.0.12 (GHSA-x33c-w48q-qrgc), reference a patched 10.0 release directly. The example uses 10.0.16. Keep a newer patched version if already installed.

**Terminal**

```
dotnet add package Microsoft.AspNetCore.WebUtilities --version 10.0.16
```

[System requirements and packages](../../Introduction/System_Requirements.md)

**Blazor** is a cross-platform technology for creating Web applications for Windows, Linux, and macOS. We offer tools for creating, displaying, converting reports using this technology. Two options of this technology are supported - **Blazor Server**, a distributed system, where all logic is executed on the server-side, and the visual part is displayed on the client; **Blazor WebAssembly**, where all product modules are loaded and run directly in the Web browser window.


| Tools for creating and editing reports: | Tools for viewing and converting reports: |
| --- | --- |
| [Blazor Designer](Using_Web_Designer/index.md) | [Blazor Viewer](Using_Web_Viewer/index.md) |
