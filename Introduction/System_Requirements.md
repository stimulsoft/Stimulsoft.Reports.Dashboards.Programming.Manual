# System requirements and packages

Choose the package for the framework targeted by your application. The list below shows the target frameworks in the 2026.4.5 packages. For a new .NET project, use .NET 10. A package target does not extend the support lifecycle of the runtime.

### Windows desktop applications

Reports.NET and Reports.WPF target .NET Framework 4.6.2 and 4.7.2, and .NET 6, 8 and 10 for Windows. Starting with Reports.NET 2026.4.1, the minimum .NET Framework version is 4.6.2. Select net10.0-windows for a new WinForms or WPF project.

[Stimulsoft.Reports.Net](../Reports_Net/index.md)

[Stimulsoft.Reports.Wpf](../Reports_Wpf/index.md)

[Avalonia report viewer](../Reports_Avalonia/index.md)

### Web applications

Stimulsoft.Reports.Web, Stimulsoft.Reports.Angular and Stimulsoft.Reports.React include targets for .NET Framework 4.6.2 and 4.7.2 and .NET 6, 8 and 10. Use .NET Framework for ASP.NET Web Forms or classic ASP.NET MVC. For ASP.NET Core, select a modern .NET target. Install the NuGet package on the server and the matching npm package in the client project.

[ASP.NET Core](../Reports_Web/ASP_NET_Core/index.md)

[Angular](../Reports_Web/Angular/Get_Started.md)

[React](../Reports_Web/React.md)

Stimulsoft.Reports.Blazor targets .NET 6, 8 and 10. Choose Blazor Server for server-side processing or Blazor WebAssembly for execution in the browser.

[Blazor](../Reports_Web/Blazor/index.md)

### Reports.AVALONIA

Stimulsoft.Reports.Avalonia 2026.4.5 requires Avalonia 12.1.3 or later on .NET 8 and 10, or Avalonia 11.3.22 or later on .NET 6. Keep the Avalonia packages in your application on the same release. The following project file shows the dependencies for .NET 10.

**Reports.csproj**

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Stimulsoft.Reports.Avalonia" Version="2026.4.5" />
    <PackageReference Include="Avalonia" Version="12.1.3" />
  </ItemGroup>
</Project>
```

### Python and Java

Use Python 3.10 or later for stimulsoft-reports and stimulsoft-dashboards. For Java SE, use Java 8 or later. Check your web container separately. The Jakarta EE viewer sample targets Java 11 and the Spring Boot sample uses Java 17.

[Python](../Reports_and_Dashboards_for_Python/Engine/Usage.md)

[Java / Maven](../Reports_Java/index.md)

[Display a report in Swing](../Showing_Reports_in_Java/Showing_Reports.md)
