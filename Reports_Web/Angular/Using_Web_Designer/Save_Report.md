# Saving Reports

[Designer controller](Add_Designer.md)

Handle StiAction.SaveReport in Post. Read the edited template and return the result after the write succeeds. This single-user example overwrites one file. For Save As, allocate a separate authorized location on the server. Never use a submitted file name as the path.

**DesignerController.Post**

```
if (request.Action == StiAction.SaveReport)
    return SaveReport();
```

**DesignerController.cs**

```csharp
    private IActionResult SaveReport()
    {
        var report = StiAngularDesigner.GetReportObject(this);
        var path = StiAngularHelper.MapPath(this, "Reports/Edited.mrt");
        report.Save(path);
        return StiAngularDesigner.SaveReportResult(this);
    }
```
