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

## Laden wir den Python-Testcode mit Thonny

Laden wir nun den in Python geschriebenen Testcode in PicoBricks und führen ihn aus, um zu testen, ob die PicoBricks-Module funktionieren, und um zu beobachten, wie sie funktionieren.

### Warum gibt es einen Testcode?

In Projekten kann es erforderlich sein, Testcode zu schreiben, um einzelne Phasen des Projektes zu testen. Wenn in einer Phase ein Problem auftritt und es nicht getestet wird, kann diese später die Fehlersuche verlängern und das Projekt unnötig verzögern.

### Arbeiten mit Microblocks

Hier nun die Anleitung, um den Microblocks-Testcode auf PicoBricks zu laden.

1. Öffne den Testcode in Microblocks, indem Du auf diesen Link klickst: [Testcode](https://microblocks.fun/run/microblocks.html#scripts=GP%20Scripts%0Adepends%20%27OLED%20Graphics%27%20%27PicoBricks%27%20%27Servo%27%20%27Temperature%20Humidity%20%28DHT11%2C%20DHT22%29%27%0A%0Ascript%20531%20-15%20%7B%0AwhenCondition%20%28pb_button%29%0AOLEDInit_I2C%20%27OLED_0.96in%27%20%273C%27%200%20false%0AOLEDwrite%20%27Hello%20Picobricks%27%200%200%20false%0AOLEDwrite%20%27Temperature%3A%27%200%2010%20false%0AOLEDwrite%20%28temperature_DHT11%2011%29%2095%2010%20false%0AOLEDwrite%20%27Humudity%3A%27%200%2020%20false%0AOLEDwrite%20%28humidity_DHT11%2011%29%2070%2020%20false%0Apb_set_red_LED%20true%0Apb_set_rgb_color%20%28colorSwatch%20200%2039%2014%20255%29%0AwaitMillis%20500%0Apb_set_rgb_color%20%28colorSwatch%202%20190%207%20255%29%0AwaitMillis%20500%0Apb_set_rgb_color%20%28colorSwatch%2012%2022%20190%20255%29%0AwaitMillis%20500%0Apb_set_rgb_color%20%28colorSwatch%20190%20179%205%20255%29%0Apb_beep%20500%0Apb_turn_off_RGB%0Apb_set_relay%20true%0AwaitMillis%201000%0Apb_set_relay%20false%0AsetServoAngle%2021%2090%0AsetServoAngle%2022%2045%0Apb_set_motor_speed%201%20100%0Apb_set_motor_speed%202%20100%0Aforever%20%7B%0A%20%20OLEDwrite%20%27Pot%3A%27%200%2030%20false%0A%20%20OLEDwrite%20%28%27%5Bdata%3AcopyFromTo%5D%27%20%28%27%5Bdata%3Ajoin%5D%27%20%28pb_potentiometer%29%20%27%20%20%27%29%201%204%29%2040%2030%20false%0A%7D%0A%7D%0A%0Ascript%201061%2015%20%7B%0AwhenCondition%20%28%28pb_light_sensor%29%20%3C%2090%29%0Apb_set_rgb_color%20%28colorSwatch%20200%2039%2014%20255%29%0AwaitMillis%20500%0Apb_set_rgb_color%20%28colorSwatch%202%20190%207%20255%29%0AwaitMillis%20500%0Apb_set_rgb_color%20%28colorSwatch%2012%2022%20190%20255%29%0AwaitMillis%20500%0A%7D%0A%0A)

1. Führe nun die folgenden Schritte aus, um PicoBricks mit dem Computer zu verbinden. Klicke als erstes auf **Microblocks** (Zahnradsymbol) und dann auf die Option „Firmware auf dem Bord updaten“.
Es öffnet sich ein neues Fenster. Wähle dort „RP2042 (Pico oder Pico W)“ aus. Dann erscheint wiederum ein neues Fenster:

   ![Firmware auf dem Board updated](../Bilder/FWupdate.png)

   ![RP2040](../Bilder/BoardRP2040.png)

   ![Firmware Install](../Bilder/FirmwareInstall.png)

1. Verbinde den Raspberry Pi Pico mit Hilfe des USB-Kabels mit Deinem Rechner und der Anwendung, während Du den *BOOTSEL* Knopf auf dem Board drückst. Klicke dann **OK** in dem Fenster:

   ![Stelle die Verbindung mit dem Computer her](../Bilder/FWUpdateBOOTSEL.png)

1. Es erschein ein neues Fenster, in dem Du die Frimware-Datei auf dem Pico speichern kannst ("RPI-RP2"):

   ![Firmware speichern](../Bilder/vm_pico_w.png)

1. Der Installationsprozess beginnt. Wenn alles geklappt hat, siehst Du **Done!**:

   ![Firmware Installed](../Bilder/FirmwareInstalled2.png)

1. Klicke auf *OK* und schließe das Board nochmal per USB an.

1. Um das Board mit dem Browser zu verbinden, klicke auf das USB-Symbol ![Verbinden](../Bilder/Verbinden.png), dann auf *Connect* und im neuen Fenster wählst Du *PicoArduino* aus:

   ![PicoArduino](../Bilder/Verbindungherstellen.png)

   Klicke auf *Verbinden*. Wenn es geklappt hat, wird das USB-Symbol grün hinterlegt.

1. Klicke dann auf das Play-Symbol ![Play/Run](../Bilder/PlayStop.png), um den Testcode laufen zu lassen. Drücke den *BUTTON* auf dem Board, um die Ausführung zu starten. Mit dem Stopp-Symbol hältst Du es wieder an. 

### Der Testcode

Der Testcode wird beim Firmware-Update automatisch mitgeladen. Er macht folgendes:

- Wenn man den Taster drückt, leuchtet die rote LED und die RGB-LED ändert ihre Farbe. Das Programm startet.
- Das Relais-Modul schaltet einmal (erkennbar an einem lauten Klacken).
- Der Summer gibt einen Laut von sich.
- Auf dem OLED-Display wird der Wert des Potentiometers, des Lichtsensors, die aktuelle Temperatur und die Feuchtigkeit ausgegeben. Damit kann die Funktionalität des OLED-Displays, des Lichtsensors, des DHT-Sensors und des Potentiometers überprüft werden.
- Wenn man den Lichtsensor bedeckt, ändert die RGB-LED die Farbe.

Der IR-Sensor, das Wireless-Modul und der Motortreiber werden hier nicht getestet.

*Anmerkungen für die Lehrkraft*

1. Erklären Sie den Schülern wie der Testcode funktioniert.
3. Erklären Sie die Module auf PicoBricks, während der Code ausgeführt wird, und wiederholen Sie die in der ersten Lektion gelernten Informationen.
7. Beobachten Sie die Änderung des Potentiometerwerts auf dem OLED-Bildschirm wenn man am Potentiometer dreht.
8. Zeigen Sie, dass die RGB-LED funktioniert, indem Sie den LDR-Sensor mit Ihrem Finger abdecken und erklären Sie die Arbeitsweise des LDR-Sensors.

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