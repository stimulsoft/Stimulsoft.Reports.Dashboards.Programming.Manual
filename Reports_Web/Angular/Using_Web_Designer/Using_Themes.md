# Using Themes

Use the controller in Editing Reports. Set options in Get before DesignerDataResult. Add action checks inside Post before ProcessRequestResult. Replace matching handlers instead of duplicating them.

[Editing reports in Angular](Add_Designer.md)

In the **Angular Designer** component you can change the appearance of visual controls. To change the theme, you should use the **Theme** property.


**DesignerController.Get**

```
var options = new StiAngularDesignerOptions
{
    Theme = StiDesignerTheme.Office2022WhiteTeal
};
```

Currently, several **2** themes - **Office2013** and **Office2022** with various color accents are available. This allows you to customize the appearance of the designer for almost any design of the Web project.


![](../../../images/topics/Reports_Web.Angular.Using_Web_Designer.Using_Themes_1.png)
