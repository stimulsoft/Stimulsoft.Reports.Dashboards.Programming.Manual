# System requirements and packages

Choose the package for the framework targeted by your application. The list below shows the target frameworks in the packages. For a new .NET project, use .NET 10. A package target does not extend the support lifecycle of the runtime.


### Windows desktop applications


Reports.NET and Reports.WPF target .NET Framework 4.6.2 and 4.7.2, and .NET 6, 8 and 10 for Windows. Select `net10.0-windows` for a new WinForms or WPF project.


[Stimulsoft.Reports.Net](../Reports_Net/index.md)


[Stimulsoft.Reports.WPF](../Reports_for_WPF/index.md)


[Avalonia report viewer](../Reports_for_Avalonia/Viewer.md)


### Web applications


`Stimulsoft.Reports.Web`, `Stimulsoft.Reports.Angular` and `Stimulsoft.Reports.React` include targets for .NET Framework 4.6.2 and 4.7.2 and .NET 6, 8 and 10. Use .NET Framework for ASP.NET Web Forms or classic ASP.NET MVC. For ASP.NET Core, select a modern .NET target. Install the NuGet package on the server and the matching `npm` package in the client project.


[ASP.NET Core](../Reports_Web/ASP_NET_Core/index.md)


[Angular](../Reports_and_Dashboards_with_Angular_and_ASP_NET_Core/Get_Started.md)


[React](../Reports_with_React_and_ASP_NET_Core/Get_Started.md)


`Stimulsoft.Reports.Blazor` targets .NET 6, 8 and 10. Choose Blazor Server for server-side processing or Blazor WebAssembly for execution in the browser.


[Blazor](../Reports_Web/Blazor/index.md)


### Reports.AVALONIA


Choose an Avalonia release compatible with `Stimulsoft.Reports.Avalonia` and your target framework. Keep the Avalonia packages in your application on the same release. The following project file shows the `dependencies` for .NET 10.


**Reports.csproj**

```
...
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
    </PropertyGroup>
    <ItemGroup>
        <PackageReference Include="Stimulsoft.Reports.Avalonia" Version="*" />
        <PackageReference Include="Avalonia" Version="*" />
    </ItemGroup>
</Project>
...
```

### Python and Java


Use Python 3.10 or later for `stimulsoft-reports` and `stimulsoft-dashboards`. For Java SE, use Java 8 or later. Check your web container separately. The Jakarta EE viewer sample targets Java 11 and the Spring Boot sample uses Java 17.


[Python](../Reports_and_Dashboards_for_Python/Engine/Usage.md)


[Java / Maven](../Reports_for_Java/index.md)


[Display a report in Swing](../Reports_for_Java/Swing_Viewer/Showing_Reports.md)
