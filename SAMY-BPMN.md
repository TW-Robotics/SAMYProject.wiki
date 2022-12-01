
# Installation Windows
Für die Installation des SAMY-BPMN Editors ist lediglich die Installation von OpenJDK 14 notwendig.
Alle erforderlichen Komponenten des Editors selbst sind im Verzeichnis samy_bpmn_editor-1.1.0 enthalten
und bedürfen keine weitere Installation oder Konfiguration.
## Installieren und Einrichten von Java
Die bereits kompilierte Java-Version (openjdk-14 ) ist im Verzeichnis jdk-14.0.2 bereitgestellt. Für die Installation in Windows sind folgende Punkte durchzuführen.
 1. Löschen der ggf. bereits bestehenden Java-14 Version von Oracle
    1. Ist bereits openjdk in einer Version älter als 14.0.2 installiert, kann dieser Installationsschritt komplett entfallen, da der Editor bis zur Java-Version 1.8 hinunter kompatibel sein sollte.
 1. Kopieren des gesamten Verzeichnisses jdk-14.0.2 aus dem bereitgestellten Verzeichnis in das Standard-Java-Verzeichnis auf der Festplatte (typischerweise C:\Programme\Java)
 1. Anschließend muss eine Umgebungsvariable des Rechners erweitert werden, damit die Ausführungsdateien von Java vom SAMY-BPMN Editor gefunden werden können. Das Übersichtsfenster der Umgebungsvariablen ist entweder über die Systemeinstellungen oder über den Befehl `Umgebungsvariablen für dieses Konto bearbeiten` im Windows-Menü zu erreichen. Die Path-Variable ist diejenige, die um den Speicherpfad zu Java erweitert werden muss. Dazu muss die Variable markiert sein und anschließend kann diese mit Klick auf `Bearbeiten...` angepasst werden. Nun kann mit einem Klick auf `Neu` die Variable um eine Zeile erweitert werden. In die Zeile wird der Speicherpfad zur Java-Installation angegeben. Sehr wichtig zu beachten ist, dass nicht der übergeordnete Ordner der Java-Installation angegeben wird, sondern der bin-Ordner (siehe Bilder unten).
 1. Kontrollieren der korrekten Installation der openjdk-Version.
    1. Öffnen eines Terminal-Programmes
    1. Kommandoeingabe: java --version
    1. Ausgabe sollte sein: openjdk 14.0.2 2020-07-14 (zum Vergleich, die Oracle-Version liefert die
Ausgabe: java 14.02.02 2020-07-14

Sollte es hier zu problemen kommen ist warscheinlich noch eine andere Version von Java installiert. Hierfür in den Ordnern `C:\ProgrammData` oder `C:\Program Files` nach einem Ordner `Oracle` suchen und diesen wenn vorhanden umbenennen. 

![image](https://user-images.githubusercontent.com/77610858/180411472-a25d6e9f-31c2-40cc-bc2f-ea1d4fa6e4ee.png)

![image](https://user-images.githubusercontent.com/77610858/180411486-652ceeb0-4359-4926-9b09-6c735946fff6.png)

# Installation Linux (Ubuntu)
- Download the program here: [FHTW cloud](https://cloud.technikum-wien.at/s/QPRzfDX7dsoTJZd)
- Extract the zip
- Change permissions of executable 
- Check if you have java installed with `java --version`
- If not install java with `sudo apt install default-jre`
- Launch the program by double clicking the `SAMYBpmnEditor` executable
- On first start you have to set a new Workspace. This will be the folder where all your diagrams will be stored.


# Erste Schritte
In diesem Kapitel werden die grundlegenden Schritte für die Bedienung des Editors erklärt und bildlich dargestellt. Dies umfasst das Starten der Anwenung inklusive einmaligem Einstellen eines Arbeitsverzeichnisses, dem Erstellen von Projekten und dem Erstellen von Diagrammen.

## Starten des Editors
Nach der Installation und Einrichtung von Java kann der SAMY-BPMN Editor mittels der Anwendung
SamyBpmnEditor.exe im Verzeichnis samy_bpmn_editor-1.1.0 gestartet werden.

![image](https://user-images.githubusercontent.com/77610858/180412120-8baa2cb7-a998-40ca-abc1-44c5221c5ac2.png)

Zunächst wird ein Fenster geöffnet indem ein Arbeitsverzeichnis (workspace) definiert wird. Die-
ses Verzeichnis dient als Standardspeicherpfad für alle später erstellten Projekte, sofern beim Erstellen eines Projektes kein anderer Pfad angegeben wird. Außerdem beinhaltet das Arbeistverzeichnis einige Konfigurationsdateien für die Entwicklungsumgebung. Der Standardpfad für das Arbeitsverzeichnis ist derselbe unter dem sich die Anwendung befindet. Sollte allerdings ein anderer Speicherort für das Arbeitsverzeichnis erforderlich oder gewünscht sein, so kann dieser an dieser Stelle konfiguriert werden. Mit Klick auf Launch wird der Editor anschließend gestartet.

![image](https://user-images.githubusercontent.com/77610858/180412185-ba11bba4-ab51-486d-ae6c-9e5fcd275d74.png)

## Erstellen eines Projekts
Nach dem Starten der Entwicklungsumgebung kann ein neues Projekt zum Erstellen von Diagrammen mittels der Schaltfläche `Create a project...` oder mit Klick auf `File → New → Project` erstellt werden. Im
Auswahlfenster, das anschließend geöffnet wird, wird unter der Kategorie `General` der Projekttyp `Project` ausgewählt und mit Klick auf `Next` bestätigt.

![image](https://user-images.githubusercontent.com/77610858/180412702-981430d5-6976-4c3f-8fe3-98d9ddd7e582.png)

Im nächsten Schritt wird ein Projektname vergeben. Zusätzlich kann man den Speicherpfad des Projekts
ändern, wenn man das Projekt beispielsweise in andere bereits bestehende Ordnerstrukturen einbetten möchte. Sollte dies nicht erforderlich sein, kann der Haken im Optionsfeld `Use default location` gesetzt bleiben und das Erstellen des Projekts mit Klick auf `Finish` abgeschlossen werden.

![image](https://user-images.githubusercontent.com/77610858/180412793-c7046605-0240-4678-8764-9013d1424f35.png)

## Erstellen eines Diagramms
Um dem Projekt ein neues SAMY-BPMN Diagramm hinzuzufügen, klickt man zunächst mit der rechten
Maustaste auf den erstellten Projektordner, danach auf `New → Other...`

![image](https://user-images.githubusercontent.com/77610858/180412865-4ed87816-c4b1-40a1-8058-161413e0ab41.png)

Anschließend wird unter der Kategorie `Other` ein `Graphiti Example Diagram` ausgewählt und mit Klick
auf `Next` bestätigt.

![image](https://user-images.githubusercontent.com/77610858/180412968-74e9bb53-d1bc-4f2d-9811-fb9676029a09.png)

Im nächsten Schritt wird der Diagrammtyp `SamyBpmn L1` ausgwählt und abermals mit Klick auf `Next`
bestätigt.

![image](https://user-images.githubusercontent.com/77610858/180413070-18d5c10d-de29-4284-bcc9-0a76d0cd89b7.png)

Abschließend wird dem Diagramm ein Name vergeben und der Vorgang mit Klick auf `Finish` beendet. Das
neue Diagramm wird erstellt und im Ordner `<ProjektName>/src/diagrams/` abgelegt.

![image](https://user-images.githubusercontent.com/77610858/180413168-d73157ac-76dd-46ce-9133-d36fc6c8f8a7.png)

# Funktionen des Editors
Im folgenden Kapitel werden die Funktionsumfänge der einzelnen Diagrammelemente aufgezeigt. Die Elemente `Start, End, Parallel Gateway` und `Loopback Gateway` bieten außer dem Platzieren im Diagramm und dem Verbinden mit anderen Elementen keine weiteren Funktionen und werden daher in diesem Kapitel nicht weiter behandelt.
In der Abbildung ist die Hauptansicht des Editors dargestellt.

![image](https://user-images.githubusercontent.com/77610858/180413497-09c3547a-ca75-4a67-8d03-5882589cee21.png)

Diese ist grundsätzlich in die drei Bereiche `Projekt-Verzeichnis, Diagramm-Ansicht` und `Element-Palette` gegliedert. Neben dem Erstellen von mehreren Diagrammen in einem Projekt ist natürlich auch das Erstellen von mehreren Projekten im Arbeitsverzeichnis (dieses wurde beim erstmaligen Start der Entwicklungsumgebung ausgewählt) möglich. Diese würden dann ebenfalls im Bereich Projekt-Verzeichnis aufscheinen.

## Platzieren und Ausrichten von Elementen
Alle Elemente der Kategorie `Place` sind in der Element-Palette unter dem Überbegriff `Objects` aufgelistet. Diese Elemente werden mit einem Klick auf den jeweiligen Namen in der Element-Palette aktiviert und können dann auf einem beliebigen freien Punkt im Diagramm platziert werden.
Soll ein platziertes Element verschoben werden, kann es per drag-and-drop an einem neuen Punkt platziert werden. Während des Verschiebens eines Elements werden Synchronisationslinien zu umliegenden Elementen angezeigt um ein genaues Ausrichten zu ermöglichen.

## Verbinden von Elementen
Um zwei Elemente der Kategorie `Place` miteinander zu verbinden, steht in SAMY-BPMN die Transition
zur Verfügung. Diese wird zunächst in der Element-Palette ausgwählt und anschließend können zwei Elemente im Diagramm verbunden werden. Die Pfeilrichtung der Verbindung hängt dabei von der Reihenfolge ab, in der die Elemente ausgewählt werden. Zu beachten ist beim Einfügen einer Transition außerdem, dass diese im Gegensatz zum Einfügen von Elementen des Typs Place aktiv bleibt, nachdem eine Verbindung erstellt wurde. D.h., das Auswählen oder Gruppieren von Elementen im Diagramm ist erst wieder möglich, wenn die Aktivierung der Transition mit Esc aufgehoben wurde. Jene Verbindungen, die gemäß der Definition von SAMY-BPMN nicht erlaubt sind, werden vom Editor gar nicht zugelassen.

Soll eine Verbindung einen Knick erhalten, so kann die entsprechende Verbindung nach dem Erstellen durch einen Klick ausgewählt werden, worauf der Mittelpunk der Verbindung durch einen orangen Punkt angedeutet wird. Durch das Verschieben dieses Mittelpunkts kann die Verbindung in die gewünschte Position und Form gebracht werden. Die so neu entstandenen Kanten enthalten wiederum einen verschiebbaren Punkt, wodurch eine Verbindung in nahezu jede beliebige Form gebracht werden kann.

![image](https://user-images.githubusercontent.com/77610858/180417023-340e303f-9d5e-46cb-9dc1-cd3a29df7a36.png)

## Löschen von Elementen
Für das Löschen von Elementen gibts es grundsätzlich drei Möglichkeiten. Zu beachten ist allerdings, dass nicht alle drei davon immer für alle Elemente möglich sind.
1. Beim Bewegen des Mauszeigers über ein Element erscheint in dessen rechten oberen Bereich ein Symbol
zum Löschen des Elements.
2. Per rechten Mausklick auf ein Element kann dieses mit Klick auf Delete gelöscht werden.
3. Ein ausgewähltes Element oder eine ausgewählte Gruppe von Elementen kann mit der Entf Taste
gelöscht werden.

![image](https://user-images.githubusercontent.com/77610858/180417852-7dfc0c29-48d3-4bff-b960-e5d63b8799c0.png)

## Element: Process
Ein Prozess bietet die Möglichkeit den Namen und die Verzögerungszeit T zu editieren. Diese Attribute können wie in Abbildung 14 dargestellt per rechten Mausklick auf einen Prozess bearbeitet werden.

![image](https://user-images.githubusercontent.com/77610858/180417925-73e7a692-5e9e-43f8-85ff-369f88531620.png)

## Element: Variable Container
Per rechtem Mausklick auf den Variable Container steht im Kontextmenü die Option Append Variable
to Container zur Verfügung. Damit wird dem Container eine neue Variable zugeordnet. Der Variable
Container hat keine Beschränkung bezüglich der Anzahl an Variablen, daher kann dieser Vorgang beliebig
oft wiederholt werden. Um mehrere Variablen richtig anzeigen zu können, kann die Größe des Variable
Container manuell verändert werden.

![image](https://user-images.githubusercontent.com/77610858/180418021-4897f675-ae28-4ab9-bef7-2932f880711d.png)

Beim Zuordnen eines Wertebereichs für eine Variable ist darauf zu achten, dass die einzelnen Elemente mit einem Komma und ohne Leerzeichen getrennt angegeben werden.

![image](https://user-images.githubusercontent.com/77610858/180418169-30abb397-1b9d-423d-990e-8e35380dd4e4.png)

Nach Erstellen einer oder mehrerer Variablen werden diese im `Variable Container` angezeigt. Die vorliegende Version des SAMY-BPMN Editors bietet noch nicht die Möglichkeit, Variablen einzeln zu löschen. Es ist jedoch möglich, den gesamten `Variable Container` zu löschen und anschließend mit anderen Variablen neu zu erstellen.

![image](https://user-images.githubusercontent.com/77610858/180428248-a8654971-585f-458a-9515-4fcb00694616.png)

## Element: Variable Manipulation Table
Im Kontextmenü der `Variable Manipulation Table (VMT)` hat man neben dem Umbenennen der VMT
auch die Möglichkeit ein neues Mapping von Variablen hinzuzufügen. Dies kann mit der Option Add VMT
Mapping gestartet werden. Zu beachten hierbei ist, dass diese Option erst zur Verfügung steht, wenn sich mindestens eine Variable im Variable Container befindet. Nach dem Mapping von Variablen kann dieses mit dem Befehl View VMT Mapping jederzeit angezeigt werden.

![image](https://user-images.githubusercontent.com/77610858/180428345-a14bb9a5-141d-476e-bb6c-2aafd6520204.png)

Beim Starten des Befehls Add VMT Mapping wird zunächst ein Fenster geöffnet, indem die Eingangs- und
Ausgangsvariablen ausgewählt werden. Befindet sich nur eine Variable im Variable Container, lässt dieser Befehl auch nur die Auswahl dieser Variable als Eingangs- und Ausgangsvariable zu. Im nächsten Schritt werden die Werte der Ausgangsvariable durch Auswahl aus einem Dropdown-Menü dem gesamten Wertebereich der Eingangsvariable zugeordnet. Nach Beenden dieses Vorgangs mit Klick auf Finish wird das Mapping in der VMT gespeichert.

![image](https://user-images.githubusercontent.com/77610858/180428520-883bfc19-fc21-4601-b0f2-9b704a72b15b.png)

![image](https://user-images.githubusercontent.com/77610858/180428546-498d34d2-6e92-4245-a933-d2c6ad6d39d7.png)


## Element: Exclusive Gateway
Das Exclusive Gateway bietet die Option eine Variable für bedingte Verzweigungen festzulegen. Befindet
sich im Variable Container mindestens eine Variable, steht zu diesem Zweck der Befehl Specify Varia-
ble for Exclusive Gateway zur Verfügung. Aus einem Dropdown-Menü wird die Variable ausgewählt und
nach Beenden dieses Vorgangs wird die Variable im Exclusive Gateway gespeichert und auch visuell im
Piktogramm angezeigt.

![image](https://user-images.githubusercontent.com/77610858/180428584-d3acb7e1-008a-4e6a-ab4e-948ecddf45e5.png)

![image](https://user-images.githubusercontent.com/77610858/180428604-59bbb1e8-0830-4cc2-baad-6797e56fc0af.png)


## Element: Transition
Eine Transition bietet neben dem Verbinden von Elementen eine weitere spezielle Funktion an. Ist eine
Transition eine ausgehende Verbindung eines Exclusive Gateway, so kann dieser Transition eine Bedingung
zugewiesen werden. Dies kann mit dem Befehl Specify a Condition for this Transition im Kontextmenü
umgesetzt werden.

![image](https://user-images.githubusercontent.com/77610858/180429557-57efe034-1328-40c8-80ec-6f73661f0c22.png)

Beim Ausführen des Befehls öffnet sich ein Dialogfenster, in dessen linken Fenster die für die Bedingung zur
Verfügung stehenden Variablenwerte aufgelistet sind. Die angebotenen Variablenwerte entsprechen dem Wertebereich der Variable, die für das der Transition vorgeschaltete Exclusive Gateway als Bedingungsvariable definiert ist. Folglich steht die Funktion Specify a Condition for this Transition nur zur Verfügung, wenn dem der Transition vorgeschaltetem Exclusive Gateway eine Variable zugeordnet wurde. Die für die Bedingung gewünschten Variablenwerte können markiert und mittels der Buttons in der Mitte in das rechte Fenster oder auch wieder zurück verschoben werden. Mit Klick auf OK werden alle Variablenwerte im rechten Fenster als Bedingung für die Transition übernommen.

![image](https://user-images.githubusercontent.com/77610858/180429592-7d82c020-d694-4845-a6ba-9630afe34b9d.png)

Visuell werden bedingte Transitions so dargestellt, als dass die spezifizierten Variablenwerte als Text über der entsprechenden Transition platziert werden.

![image](https://user-images.githubusercontent.com/77610858/180429645-515cbce9-2266-41b5-a623-343927dfbde6.png)

## Exportieren von Diagrammen
Im SAYM-BPMN Editor stehen zwei Möglichkeiten zur Verfügung, Diagramme zu exportieren. Zum einen
gibt es die Möglichkeit einer XML-Datei. Dies wird auch im weiteren Verlauf des SAMY-Projekts das be-
vorzugte Dateiformat von Diagrammen sein, da die weiteren Software-Komponenten auf diesem Format als
Eingangsformat aufbauen werden. Für das Exportieren eines Diagramms als XML-Datei ist kein separater
Schritt notwendig, da das Standard-Speicherformat von Diagrammen bereits eine Version von XML ist.

![image](https://user-images.githubusercontent.com/77610858/180429671-9962fbfa-835d-487b-bae9-fe3e838ea52f.png)

Die zweite Möglichkeit Diagramme zu exportieren besteht darin, Bilder zu generieren. Mit einem Rechtsklick auf einen beliebigen Punkt im Diagramm gelangt man im Kontextmenü zum Befehl Export Diagram... Es wird ein Fenster geöffnet, in dem man das Bildformat sowie die Größenverhältnisse und den Skalierungsfaktor des zu erstellenden Bildes auswählen kann. Mit Klick auf OK gelangt man zur Auswahl des Speicherorts und schlussendlich zum Exportieren des Diagramms als Bild.

![image](https://user-images.githubusercontent.com/77610858/180429713-8fe79034-a0cb-4e7b-a464-3c4219755f1c.png)

