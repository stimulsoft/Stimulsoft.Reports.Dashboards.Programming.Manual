# Display a report in WPF

Create an empty folder on Windows with the .NET 10 SDK installed. Save the two files below in that folder.


Download the raw `Shapes.mrt` template and put it in the project folder. This one-page sample uses built-in shapes and does not require a database.


[Shapes.mrt — GitHub](https://github.com/stimulsoft/Samples-Reports.JAVA-for-Java-SE-and-Jakarta-EE/blob/master/samples/Reports/Shapes.mrt)


**Viewer.csproj**

```
...
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <OutputType>WinExe</OutputType>
        <TargetFramework>net10.0-windows</TargetFramework>
        <UseWPF>true</UseWPF>
    </PropertyGroup>
    <ItemGroup>
        <PackageReference Include="Stimulsoft.Reports.Wpf" Version="*" />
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
using Stimulsoft.Report;

class Program
{
    [STAThread]
    static void Main()
    {
        var report = new StiReport();
        report.Load(Path.Combine(AppContext.BaseDirectory, "Shapes.mrt"));
        report.CalculationMode = StiCalculationMode.Interpretation;
        report.ShowWithWpf(true);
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

`ShowWithWpf(true)` opens a modal viewer and keeps Main running until the window closes. In an existing WPF application with an active dispatcher, use `ShowWithWpf()` to open a nonmodal window. The viewer renders the template automatically. Call `RenderWithWpf()` first only if you need to change the rendered pages before displaying them.


### Visual Basic alternative


In a separate folder, save the same project XML as `Viewer.vbproj`. Add `Shapes.mrt` and `Program.vb`, then run the command below.


**Program.vb**

```vbnet
...
Imports System
Imports System.IO
Imports Stimulsoft.Report

Module Program
<STAThread>
Sub Main()
Dim report As New StiReport()
report.Load(Path.Combine(AppContext.BaseDirectory, "Shapes.mrt"))
report.CalculationMode = StiCalculationMode.Interpretation
report.ShowWithWpf(True)
End Sub
End Module
...
```


**Terminal**

```
...
dotnet run --project Viewer.vbproj
...
```

The viewer shows page 1 of 1 with the Shapes heading and rows of colored shapes. Reduce the zoom to see the entire page.
