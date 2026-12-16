# Activation

Place the license file in `Content/license.key` on the server. Add this call to `Program.cs` before `builder.Build()`. Keep the license out of the Angular bundle.


**Program.cs**

```csharp
...
Stimulsoft.Base.StiLicense.LoadFromFile(
Path.Combine(builder.Environment.ContentRootPath, "Content", "license.key"));
...
```
