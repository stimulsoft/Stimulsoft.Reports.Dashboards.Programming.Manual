# Reports for Avalonia

The Avalonia viewer displays reports in desktop applications. The .NET 10 example opens `Shapes.mrt` without a database connection.


### Installing the package


Run the following command in your project directory.


**Terminal**

```
...
dotnet add package Stimulsoft.Reports.Avalonia
...
```

Use the same release of Avalonia, `Avalonia.Desktop` and `Avalonia.Themes.Fluent`.


### Running the sample


Save `Viewer.csproj` and `Program.cs` from the viewer example in the same directory as `Shapes.mrt`. Run the application from that directory.


**Terminal**

```
...
dotnet run --project Viewer.csproj
...
```

[Display a report in Avalonia](Viewer.md)


[System requirements and packages](../Introduction/System_Requirements.md)
