# Using Themes

Use the controller in Editing Reports. Set options in `Get` before `DesignerDataResult`. Add action checks inside `Post` before `ProcessRequestResult`. Replace matching handlers instead of duplicating them.


[Editing reports in Angular](Editing_Reports.md)


In the **Angular Designer** component you can change the appearance of visual controls. To change the theme, you should use the `Theme` property.


**DesignerController.Get**

```
...
var options = new StiAngularDesignerOptions
{
    Theme = StiDesignerTheme.Office2022WhiteTeal
};
...
```

Currently, several `2` themes - `Office2013` and `Office2022` with various color accents are available. This allows you to customize the appearance of the designer for almost any design of the Web project.


![](../images/topics/Reports_and_Dashboards_with_Angular_and_ASP_NET_Core.Angular_Designer_Using_Themes_1.png)
