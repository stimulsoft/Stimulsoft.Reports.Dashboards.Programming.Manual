# Report Viewer

Install the .NET 10 SDK and create an empty folder. Save these two files in it. The desktop host and the Fluent theme use the same Avalonia version.


Download the raw `Shapes.mrt` template and put it in the project folder. This one-page sample uses built-in shapes and does not require a database.


[Shapes.mrt — GitHub](https://github.com/stimulsoft/Samples-Reports.JAVA-for-Java-SE-and-Jakarta-EE/blob/master/samples/Reports/Shapes.mrt)


**Viewer.csproj**

```
...
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <OutputType>WinExe</OutputType>
        <TargetFramework>net10.0</TargetFramework>
    </PropertyGroup>
    <ItemGroup>
        <PackageReference Include="Stimulsoft.Reports.Avalonia" Version="*" />
        <PackageReference Include="Avalonia.Desktop" Version="*" />
        <PackageReference Include="Avalonia.Themes.Fluent" Version="*" />
        <None Update="Shapes.mrt" CopyToOutputDirectory="PreserveNewest" />
    </ItemGroup>
</Project>
...
```


**Program.cs**

```csharp
...
using System;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Themes.Fluent;
using Stimulsoft.Report;
using Stimulsoft.Report.Viewer.Avalonia.Viewer;

public class App : Application
{
    [STAThread]
    public static void Main(string[] args) =>
    AppBuilder.Configure<App>().UsePlatformDetect()
    .StartWithClassicDesktopLifetime(args);

    public override void Initialize() => Styles.Add(new FluentTheme());

    public override void OnFrameworkInitializationCompleted()
    {
        if (ApplicationLifetime is IClassicDesktopStyleApplicationLifetime desktop)
        {
            StiOptions.Configuration.IsAvalonia = true;
            var report = new StiReport();
            report.Load(Path.Combine(AppContext.BaseDirectory, "Shapes.mrt"));
            report.CalculationMode = StiCalculationMode.Interpretation;
            desktop.MainWindow = new Window
            {
                Title = "Shapes",
                Width = 900,
                Height = 700,
                Content = new StiViewerControl { Report = report }
            };
        }
        base.OnFrameworkInitializationCompleted();
    }
}
...
```

Run the following command in the project folder. The project copies `Shapes.mrt` to the output directory so the viewer can find it through `AppContext.BaseDirectory`.


**Terminal**

```
...
dotnet run --project Viewer.csproj
...
```

Set `IsAvalonia` before creating the report. `StiViewerControl` is in the `Stimulsoft.Report.Viewer.Avalonia.Viewer` namespace. Assigning the report to the control opens it in the main window.


The viewer shows page 1 of 1 with the Shapes heading and rows of colored shapes. Reduce the zoom to see the entire page.
