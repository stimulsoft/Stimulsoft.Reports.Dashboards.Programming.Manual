# Localization

Use the controller in Editing Reports. Set options in `Get` before `DesignerDataResult`. Add action checks inside `Post` before `ProcessRequestResult`. Replace matching handlers instead of duplicating them.


[Editing reports in Angular](Editing_Reports.md)


> **Information**
>
> The `StiLocalization` class is also available for working with localization. A detailed description of its properties and methods can be found in the  chapter. "[Report Engine - Working with Localization](../Engine/Working_with_Localization.md)" chapter.

The **Angular Designer** component supports the complete localization of its interface. Use the special `Localization` property to localize the report designer interface. As a value of this property, you should specify the path to the localization XML file (relative or absolute).


**DesignerController.Get**

```
...
var options = new StiAngularDesignerOptions
{
    Localization = "Localization/en.xml"
};
...
```

The interface of the report designer allows you to select the necessary localization from an accessible list. To do this, set value for the `LocalizationDirectory` property as the folder in which the localization XML files are stored.


**DesignerController.Get**

```
...
var options = new StiAngularDesignerOptions
{
    Localization = "Localization/en.xml",
    LocalizationDirectory = "Localization"
};
...
```

![](../images/topics/Reports_and_Dashboards_with_Angular_and_ASP_NET_Core.Angular_Designer_Localization_1.png)


> **Information**
>
> If the value for the `Localization` property is set, then when you run the report designer, the localization specified in this property will always be applied. If the property value is not set, the localization selected from the list of available localizations in the report designer panel will be automatically loaded.
