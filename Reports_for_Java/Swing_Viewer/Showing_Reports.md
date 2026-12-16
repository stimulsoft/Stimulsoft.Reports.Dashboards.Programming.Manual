# Display a report in Swing

Install JDK 8 and Maven. Open PowerShell in an empty folder on Windows. The commands below use the Windows classpath separator. Make sure java, `javac` and `mvn` are on `PATH` and `JAVA_HOME` points to the JDK.


Download the raw `Shapes.mrt` template and put it in the project folder. This one-page sample uses built-in shapes and does not require a database.


[Shapes.mrt — GitHub](https://github.com/stimulsoft/Samples-Reports.JAVA-for-Java-SE-and-Jakarta-EE/blob/master/samples/Reports/Shapes.mrt)


Replace `${stimulsoft.version}` with the library version used by your Maven project.


**pom.xml**

```xml
...
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>local.docs</groupId>
    <artifactId>example</artifactId>
    <version>1</version>
    <dependencies>
        <dependency>
            <groupId>com.stimulsoft</groupId>
            <artifactId>stimulsoft-reports-libs</artifactId>
            <version>${stimulsoft.version}</version>
        </dependency>
    </dependencies>
</project>
...
```


**Viewer.java**

```java
...
import com.stimulsoft.viewer.StiViewerFx;
import java.io.File;
import javax.swing.JFrame;
import javax.swing.SwingUtilities;

public class Viewer {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Shapes");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            StiViewerFx viewer = new StiViewerFx(frame);
            frame.setContentPane(viewer);
            frame.setSize(900, 700);
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
            viewer.getStiViewModel().loadDocumentFile(new File("Shapes.mrt"), true);
        });
    }
}
...
```

Save the files side by side. Ask Maven to write the classpath, then compile and run `Viewer.java` in the same folder.


**PowerShell**

```
...
mvn dependency:build-classpath "-Dmdep.outputFile=cp.txt"
$cp = (Get-Content -Raw cp.txt).Trim()
javac -cp $cp Viewer.java
java -cp ".;$cp" Viewer
...
```

The Swing window shows a single page with colored shapes. `loadDocumentFile` renders an MRT template or opens an already rendered MDC document. For MDC files the second argument controls the progress dialog.


For a modal viewer inside an existing Swing application, create a separate `StiViewerFx` instance with the parent frame and call `createPopup` on the event dispatch thread.


**Java**

```java
...
StiViewerFx popupViewer = new StiViewerFx(frame);
javax.swing.JDialog dialog = popupViewer.createPopup(frame, true);
popupViewer.getStiViewModel().loadDocumentFile(new File("Shapes.mrt"), true);
dialog.setVisible(true);
...
```
