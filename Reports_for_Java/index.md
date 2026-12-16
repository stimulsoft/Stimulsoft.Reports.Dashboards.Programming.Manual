# Reports for Java

Use the Swing viewer in a desktop Java application or the HTML5 viewer and designer in a web application.


> **YouTube**
>
> Watch the video tutorials for working with the components of the [Stimulsoft Reports.JAVA](https://www.youtube.com/watch?v=ZIeo3ff3IwM&index=3&list=PL-72PPAq-3SWNJ3Va97rU_IO2LuFNFTP7) product. Subscribe to the [Stimulsoft channel](https://www.youtube.com/user/StimulsoftVideos) and be the first to watch new video lessons. Questions and suggestions is recommended be left in the comments to the video.


> **Samples**
>
> See [on our website](https://www.stimulsoft.com/en/samples/java) examples for working with the Reports.JAVA components. Also, you can view and download specific examples on [GitHub](https://github.com/stimulsoft/Samples-Reports.JAVA-for-Java-SE-and-Jakarta-EE).

For a Maven project, add this dependency to the `dependencies` section of `pom.xml`. Maven resolves the reporting libraries. Do not copy a second set of JAR files into `WEB-INF/lib`. Select a servlet API compatible with the target container.


Replace `${stimulsoft.version}` with the library version used by your Maven project.


**pom.xml**

```xml
...
<dependency>
    <groupId>com.stimulsoft</groupId>
    <artifactId>stimulsoft-reports-libs</artifactId>
    <version>${stimulsoft.version}</version>
</dependency>
...
```

[Java Swing viewer](Swing_Viewer/index.md)


| Tools for creating and editing reports: | Tools for viewing and converting reports: |
| --- | --- |
| [HTML5 designer](HTML5_Designer/index.md) | [HTML5 Viewer](HTML5_Viewer.md) |

[System requirements and packages](../Introduction/System_Requirements.md)
