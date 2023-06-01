# Lerne PicoBricks kennen

In diesem Kapitel lernen die Kinder:
- die Module auf PicoBricks kennen.
- wie die Module arbeiten.
- Eingabe-Ausgabe-Module zu unterscheiden.
- den Unterschied zwischen Computern und Mikroprozessoren.

## Einführung

Heutzutage soll das Programmieren Schülern aller Stufen, von der Grundschule bis zum Abitur, näher gebracht werden. PicoBricks ist ein flexibles und modulares Roboter-Codierungstool, das problemlos in verschiedenen Umgebungen eingesetzt werden kann.

### Probleme, die PicoBricks löst

1. Schluss mit dem Kabelchaos

   Mit PicoBricks können Sie Ihre Schaltkreise ohne Kabelsalat bauen, da die Module bereits fest verdrahtet sind. Der modulare Aufbau von PicoBricks hilft, einzelne Aspekte separat zu beleuchten.
   
   Wenn man weiter gehen möchte, kann man die Module abtrennen und mit den mitgelieferten Kabeln einzelnen mit dem Raspberry Pi Pico verbinden.

1. Einfacher Programmiereinstieg

   Man muss auch keine Programmiersprache lernen, da man mit MicroBlocks (einer grafischen Oberfläche) programmieren kann. Dies ist gerade für jüngere Kinder intuitiv und leicht zu verstehen. Fortgeschrittene Schüler können das gleiche Ziel mit Micropython erreichen, einer modernen Programmiersprache, die in vielen Anwendungen benutzt wird.

### Materialien, die im Kurs benutzt werden können

- PicoBricks
- Papier
- Eine Schere
- Klebeband
- Buntstifte

## Was ist ein Computer?

Diese vier Komponenten machen einen Computer aus:

1. Prozessor

   Der *Prozessor* ist ein kleiner Chip auf der Platine des Computers. Wir können ihn uns als das Gehirn der Rechners vorstellen. Je schneller der Prozessor, desto schneller "denkt" der Computer.

1. Speicher

   Computer sichern Informationen im *Speicher*. Es gibt verschiedene Speicherarten:

   - Kurzzeitiger Speicher: das Random Access Memory (RAM) ist der Ort, in dem kurzfristige Informationen flüchtig gespeichert werden.
   - Langzeitspeicher: auf SSDs oder Festplatten werden Informationen gespeichert, die länger aufbewahrt werden sollen.

1. Eingabegeräte (Maus, Tastatur)

    *Eingabegeräte* ermöglichen es dem Computer, Informationen von außen zu empfangen. Unsere Ohren sind beispielsweise eines der Eingabeorgane des Körpers und sie senden die Geräusche, die wir hören, an unser Gehirn. Die Eingabeelemente des Computers sind Tastatur, Maus, Mikrofon, Touchscreen usw. Sie ermöglichen es uns, die von außen empfangenen Informationen an den Prozessor des Computers zu senden.

1. Ausgabegeräte (Monitor, Drucker, Lautsprecher)

   Ein Computer nutzt *Ausgabegeräte*, um Informationen zu übertragen. Wir benutzen unseren Mund als "Ausgabegerät"; durch das Sprechen übertragen wir mit Hilfe von Schall Informationen nach außen. Computer-Ausgabegeräte sind zum Beispiel Monitor, Lautsprecher usw. Der Monitor erzeugt eine visuelle Ausgabe (Bild) und der Lautsprecher erzeugt die Audioausgaben (Töne).

### Was ist ein Mikrocontroller?

Als *Mikrocontroller* (auch µC oder MCU) werden Halbleiterchips bezeichnet, die einen Prozessor und zugleich auch Peripheriefunktionen enthalten. Meistens befindet sich auch der Speicher teilweise oder komplett auf demselben Chip. Ein Mikrocontroller ist ein Ein-Chip-Computersystem.

Oftmals sind Mikrocontroller auf kleinen Platinen aufgelötet, die über viele Ein- und Ausgabepins verfügen. Solche Platinen werden auch als *Modul* oder *Board* bezeichnet. Allerdings werden bei PicoBricks auch die Sensoren als *Modul* bezeichnet. Der Name ist also nicht eindeutig und hängt vom Kontext ab.

### Was ist der Raspberry Pi Pico?

Das ist das Modul, das auf PicoBricks benutzt wird.

![Raspberry Pi Pico](../Bilder/RaspberryPiPico.png)

## Lernen wir PicoBricks kennen

![PicoBricks](../Bilder/PicoBricks.png)

*Anmerkungen für die Lehrkraft*

Führen Sie PicoBricks ein, indem Sie gemeinsam mit den Schülern die folgenden Fragen beantworten:

- Wie viele Sensoren sind auf PicoBricks?
- Welche der Sensoren auf PicoBricks sind Eingangssensoren?
- Von welchen Sensoren wird die visuelle Ausgabe auf PicoBricks erhalten?
- Wo ist die Mikrocontrollerplatine auf den PicoBricks?
- Was macht das Protoboard auf PicoBricks?

Die Lerninhalte in diesem Abschnitt werden im Folgenden vertieft.

### Aktivität 1 - Lernen wir die PicoBricks-Module kennen

Vor Beginn der Aktivität stellt der Lehrer die Sensoren auf den PicoBricks vor. Der Lehrer spricht auch über die Eingabe-Ausgabe-Geräte.

- *OLED-Display*: Ein Modul, mit dem wir textliche, visuelle oder animierte Ausgaben
  erhalten können.
- *RGB-LED* (Rot-Grün-Blau): Ein Schaltungselement, mit dem wir viele Farben ausgeben
  können, indem wir Rot-Grün-Blau in bestimmten Verhältnissen mischen.
- *LED & Taster*: Das rote LED-Modul ermöglicht es uns, ein rotes Licht auszugeben.
  Der Taster ist ein Eingabeelement.
- *DHT-Temperatur- und Luftfeuchtigkeitssensor*: Ein Modul, das die Temperatur und
  Luftfeuchtigkeit der Umgebung misst.
- *Relaismodul*: Ein Schaltkreiselement, das funktioniert, wenn Strom hindurch fließt. Sie
  können es sich wie einen Schalter vorstellen, der Ihre Lampe einschaltet.
- *Raspberry Pi Pico*: Das Mikrocontroller-Board, das in den Projekten, die wir mit unserem
  PicoBricks-Board entwickelt haben, mit den Sensoren kommuniziert. Es ermöglicht uns auch, andere Sensoren über die dort vorhandenen Pins an einen Stromkreis anzuschließen.
- *Protoboard*: Das Modul, das wir benutzen können, um die Schaltungen auf PicoBricks zu
  erweitern.
- *Motortreiber*: Ein Schaltungselement, mit dem man einen Motor steuern kann.
- *IoT Extension Board*: Ein Modul, das einen Zugang zum Internet ermöglicht, indem es eine
  Verbindung zum WLAN-Netzwerk in der Umgebung herstellt. Dank dieses Moduls können wir aus der Ferne mit unseren Projekten kommunizieren.
- *Summer*: Ein Modul, das Töne erzeugen kann.
- *Lichtsensor*: Ein Modul, das den Widerstandswert entsprechend der auf
  es einfallenden Lichtmenge ändert und so die Lichtmenge in der Umgebung erkennt.
- *Potentiometer*: Es handelt sich um einen Widerstand, dessen Wert sich ändert, wenn
  man daran dreht.

*Anmerkungen für die Lehrkraft*

Nachdem diese Informationen mit den Schülern geteilt wurden, wird ihnen nun die Aktivität vorgestellt.

Der oben angegebene [Aktivitätsentwurf](../Bilder/PicoBricks.pdf) kann auf die Tafel im Klassenzimmer gezeichnet, mit einem Projektor reflektiert, ausgedruckt und an jeden Schüler verteilt oder an einer Stelle platziert werden, an der jeder Schüler ihn gut sehen kann. Anschließend bittet der Lehrer die Schüler, das Modul, das die Antwort auf die Frage darstellt, in das richtige Feld zu schreiben, indem sie die folgenden Fragen zu den Modulen stellen. Diese Fragen werden während des Unterrichts einzeln vorgelesen und von den Schülern wird erwartet, dass sie die Antwort in das richtige Feld eintragen.

### Beispielfragen

 1. Welches Schaltungselement ermöglicht die Messung der Wärme- und Feuchtigkeitsmenge in
    der Umgebung? (DHT-Sensor)
 2. Was ist das Schaltkreiselement, das den auf den Schaltkreis angewendeten Widerstandswert
    durch äußere physikalische Eingriffe verändert? (Potentiometer)
 3. Was ist das Schaltkreiselement, das die Lichtmenge in der Umgebung erkennt und in einen
    digitalen Wert umwandelt? (Lichtsensor)
 4. Was ist das Schaltkreiselement, das den durch den Schaltkreis fließenden Strom
    unterbricht oder den Strom durchlässt? (Relaismodul)
 5. Was ist das Ausgabeelement, das die Farbbasis bereitstellt, indem es die Farben Rot,
    Grün und Blau bei bestimmten Werten mischt? (RGB-LED)
 6. Was ist das Schaltkreiselement, das durch Druckausübung den Beginn und das Ende eines
    Prozesses bewirkt? (Taste)
 7. Was ist das Schaltungselement, das die Audioausgabe auf PicoBricks erzeugt? (Summer)
 8. Was ist das Schaltungselement, das es uns ermöglicht, nur rotes Licht auszugeben? (Rote
    LED)
 9. Was ist das Schaltungselement, das es uns ermöglicht, ein Bild, einen Text usw. auf
    PicoBricks auszugeben? (OLED-Bildschirm)
10. Was ist das Schaltkreiselement, das die drahtlose Steuerung eines mit PicoBricks
    vorbereiteten Projekts ermöglicht? (IoT Extension Board)
11. Welches Schaltkreiselement steuert die Geschwindigkeit und Frequenz der an den
    Schaltkreis angeschlossenen Gleichstrommotoren? (Motortreiber)
12. Was ist das Modul, das die Codierung der Module auf den PicoBricks mit den darauf
    befindlichen Pins ermöglicht, und das den Anschluss verschiedener Module ermöglicht, die sich nicht auf den PicoBricks befinden? (Mikroprozessormodul)
13. Was ist das Modul, das dank der leitfähigen Punkte auf den PicoBricks den Anschluss
    verschiedener Sensoren oder leitfähiger Materialien an die PicoBricks ermöglicht? (Protoboard)

Unmittelbar nach dieser Aktivität werden die mit den Modulen verbundenen Kästchen mit dem gleichen [Aktivitätsdesign nummeriert](../Bilder/PicoBricksModuleNummeriert.pdf), um ein besseres Verständnis der Eingabe- und Ausgabemodule zu ermöglichen, und das Aktivitätsdesign wird an einer Stelle positioniert, an der jeder Schüler es sehen kann.

![Nummeriertes Bild](../Bilder/PicoBricksModuleNummeriert.png)

## Lernen wir die Ein- und Ausgabemodule kennen

Anschließend wird das neue Aktivitätsdesign an einer Stelle positioniert, an der es jeder Schüler sehen kann:

![Ein- und Ausgabemodule](../Bilder/IOModule.png)

Dieser [Aktivitätsentwurf](../Bilder/IOModule.pdf) kann ausgedruckt und an die Schüler verteilt werden, die Schüler können in ihre Notizbücher zeichnen oder der Lehrer kann an die Tafel zeichnen, wo jeder Schüler es sehen kann.

Der Lehrer bittet die Schüler, die Modulnummern aus dem 1. Aktivitätsentwurf korrekt in die dafür vorgesehenen Kästchen im 2. Aktivitätsentwurf einzutragen. Diese Aktivität kann an der Tafel mit der Frage-Antwort-Technik durchgeführt werden, und gleichzeitig kann von den Schülern erwartet werden, dass sie sie in ihren eigenen Notizbüchern durchführen.

### Rätsel

Welche Zahl ergibt sich aus folgenden Modulen?

- Modul mit roter LED
- Ein Modul, das Texte, Bilder oder einfache Animationen ausgibt
- Modul, das Ton ausgibt
- Modul, das durch Mischen der Farben Rot, Grün und Blau farbiges Licht erzeugt.

  `---- ---- ---- ----`

Der Lehrer kann hier den Schülern die notwendigen Hinweise geben, um die richtigen Zahlen in der richtigen Reihenfolge in die 4 Felder des 2. Aktivitätsentwurfs zu schreiben; Identifizieren Sie die Zahlen anhand der 4 Hinweise unter den Lücken und der Modulnummern im Entwurf für die erste Aktivität. Wenn man die von Ihnen ermittelten Zahlen zusammenführt, erhält man die größte ungerade Zahl mit unterschiedlichen Ziffern.

## Lernen wir die Ein- und Ausgabemodule kennen - Sprechblasenaktivität

Der Lehrer beginnt diese Aktivität, indem er für jedes Modul eine Sprechblase auf der PicoBricks-Karte zeichnet, wie im Bild unten. Ziel der Aktivität ist es, die richtigen Sätze auf die Sprechblasen zu schreiben, die die Module betreffen. Beispielsätze sollten wie folgt lauten:

![Summer](../Bilder/Summer.png)

![OLED](../Bilder/OLED.png)

![LED und Taster](../Bilder/LEDTaster.png)

![RGB LED](../Bilder/RGBLED.png)

![DHT Sensor](../Bilder/DHT.png)

![Relais](../Bilder/Relais.png)

![Potentiometer](../Bilder/Poti.png)

![Lichtsensor](../Bilder/LDR.png)

![Raspberry Pi Pico](../Bilder/RaspberryPiPicoBrain.png)

![Protoboard](../Bilder/Protoboard.png)

![Motortreiber](../Bilder/MotorDriver.png)

![Wireless Modul](../Bilder/WirelessModul.png)

Die Aktivität kann vom Lehrer auf unterschiedliche Weise im Klassenzimmer durchgeführt werden:

- Die vorbereiteten Beispielsätze werden der Reihe nach vorgelesen und die Schüler werden gebeten, den Satz in die richtige Sprechblase zu schreiben.
- Jeder Schüler zeichnet den Beispielentwurf für eine Aktivität in sein Notizbuch oder der Musterentwurf wird ausgedruckt und an jeden Schüler verteilt. Anschließend liest der Lehrer die Beispielsätze vor und wartet darauf, dass die Schüler die vorgelesenen Sätze den Modulen zuordnen.

Das Hauptziel dieser Aktivität besteht darin, dass die Schüler die PicoBricks kennenlernen. Sie sollen die Module auf den PicoBricks und die Kommunikation zwischen den PicoBricks und diesen Modulen verstehen, um Ideen für Projekte zu entwickeln.

Resultate:

- Die Schüler erkennen PicoBricks.
- Die Schüler verstehen die Arbeitslogik der Module auf PicoBricks.
- Die Schüler verstehen die Sensortechnologien.

*Anmerkungen für die Lehrkraft*

Um die Nachhaltigkeit der erlernten Informationen am Ende der Aktivität zu erhöhen, sollte die Aktivität durch Beispielfragen unterstützt werden.

- Wenn Du ein Projekt mit den Modulen von PicoBricks erstellen möchtest, welche Art von Projekt wäre das und welche Module würdest Du verwenden? Erkläre Deine Wahl.
- Was sind die Eingabeelemente auf PicoBricks?
- Mit welchen Modulen kann man bei PicoBricks Lichtsignale geben?

## Laden wir den Testcode mit MicroBlocks

Laden wir nun den mit MicroBlocks geschriebenen Testcode in PicoBricks und führen ihn aus, um zu testen, ob die PicoBricks-Module funktionieren, und um zu beobachten, wie sie funktionieren.

### Warum gibt es einen Testcode?

In Projekten kann es erforderlich sein, Testcode zu schreiben, um einzelne Phasen des Projektes zu testen. Wenn in einer Phase ein Problem auftritt und es nicht getestet wird, kann diese später die Fehlersuche verlängern und das Projekt unnötig verzögern.

### Arbeiten mit MicroBlocks

Hier nun die Anleitung, um den Testcode auf PicoBricks zu laden. Öffne einen Browser und gehe zu [MicroBlocks](https://microblocks.fun/run/microblocks.html):

1. Wenn die Oberfläche geladen ist, klicke auf die Weltkugel und wähle als Sprache *Deutsch* aus:

   ![Sprachauswahl](../Bilder/Weltkugel.png)

1. Klicke auf das Zahnradsymbol und wähle *Firmware auf dem Board updaten* aus:

   ![Firmware Updaten](../Bilder/ZahnradFWUpdate.png)

   Ein neues Fenster öffnet sich. Wähle *RP2040 (Pico or Pico W)* aus:

   ![Board-Typ](../Bilder/BoardTyp.png)

   Ein weiteres Fenster öffnet sich:

   ![Firmware Install](../Bilder/FirmwareInstall.png)
   
   *Achtung: Tue nichts! Befolge die nächsten Anweisungen*

1. Verbinde den Raspberry Pi Pico mit Hilfe des USB-Kabels mit Deinem Rechner und der Anwendung, während Du den *BOOTSEL* Knopf auf dem Board drückst.

   ![Stelle die Verbindung mit dem Computer her](../Bilder/FWUpdateBOOTSEL.png)

1. Die Oberfläche fragt danach, die Firmware zu speichern. Wähle *RPI-RP2* als Ziel aus und klicke auf *Sichern*:

   ![Speichere die Firmware](../Bilder/vm_pico_w.png)

1. Es kommt ein Bestätigungsfenster, das anzeigt, dass die Firmware installiert ist:

   ![Firmware installiert](../Bilder/FirmwareInstalled.png)

1. Um das Board mit dem Browser zu verbinden, klicke auf den *Connect* Knopf:

   ![Verbindung herstellen](../Bilder/ConnectKnopf.png)

1. Es erfolgt eine Abfrage, ob Du die Verbindung zulassen möchtest. Klick auf *PicoArduino* und dann *Verbinden*:

   ![Verbinden](../Bilder/Verbindungherstellen.png)

   Wenn die Verbindung erfolgreich war, dann ist der Connect Knopf grün hinterlegt.

### Laden des Testcodes

Wenn die Verbindung hergestellt ist, kannst Du den Testcode auf PicoBricks laden. Dazu machst Du folgendes:

1. Klicke auf das Datei-Symbol und dann auf *Öffnen*:

   ![Datei öffnen](../Bilder/DateiOeffnen.png)

1. In dem neuen Fenster, klicke auf *Sonstige*:

   ![Sonstige](../Bilder/DateiOeffnenDialog.png)

1. Im nächsten Fenster, klicke erst auf *PicoBricks Test* und dann auf *Öffnen*:

   ![PicoBricks Test](../Bilder/PicoBricksTest.png)

1. Das Programm wird geladen. Im Editor sieht es so aus:

   ![PicoBricks Test MicroBlocks Programm](../Bilder/PicoBricksTestMicroBlocks.png)

1. Um es auf PicoBricks zu übertragen und zu starten, klicke oben rechts auf den grünen *Play-Knopf*:

   ![PicoBricks Test MicroBlocks Programm](../Bilder/PlayStop.png)

   Es dauert eine kleine Weile, dann wird der Code auf PicoBricks ausgeführt.

### Der Testcode

Der Testcode macht folgendes:

- Zu Beginn schaltet das Relais-Modul einmal (erkennbar an einem lauten Klacken).
- Der Summer gibt einen Laut von sich.
- Auf dem OLED-Display wird der Wert des Potentiometers, des Lichtsensors, die aktuelle Temperatur und die Feuchtigkeit ausgegeben. Damit kann die Funktionalität des OLED-Displays, des Lichtsensors, des DHT-Sensors und des Potentiometers überprüft werden.
- Wenn man den Taster drückt, leuchtet die rote LED und die RGB-LED ändert ihre Farbe.

Der IR-Sensor, das Wireless-Modul und der Motortreiber werden hier nicht getestet.

*Anmerkungen für die Lehrkraft*

1. Führen Sie die Schüler anhand der obigen Erläuterungen in die Abfolge der Funktionsweise des Testcodes ein.
3. Erklären Sie die Module auf PicoBricks, während der Code ausgeführt wird, und wiederholen Sie die in der ersten Lektion gelernten Informationen über ihre Arbeitslogik.
1. Erklären Sie, wie der Wert des Potentiometers sich ändert, wenn man dran dreht.
1. Zeigen Sie, wie die rote LED aufleuchtet und die RGB-LED ihre Farbe ändert, wenn man den Taster drückt.

### Ziel der Übung

- Ziel ist es, dass die Schüler PicoBricks kennenlernen.
- Ziel ist es, den Schülern Kenntnisse über die Projektentwicklung mit PicoBricks zu vermitteln.
- Ziel ist es, dass die Schüler die Beziehung zwischen Computer und Mikroprozessor verstehen.
- Die Schüler sollen folgende Fertigkeiten in der Arbeitsweise des Rechners erlangen:
  - Fähigkeiten zum Mustervergleich,
  - Algorithmisches Denkvermögen,
  - Probleme in Einzelschritte zerlegen zu können,
  - Die Fähigkeit zur Abstraktion soll erworben werden.
- Mit Hilfe dieser Fertigkeiten sollen die Schüler Probleme in ihrer realen Umwelt auf Lösungen im Rechner übertragen lernen können.