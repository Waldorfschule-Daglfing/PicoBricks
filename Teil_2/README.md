# Programmieren mit MicroBlocks

## Was wir in diesem Teil lernen werden

Die Schüler lernen in diesem Teil:

- die MicroBlocks-Blockstruktur kennen,
- die PicoBricks-Bibliothek auf der MicroBlocks-Projektseite zu laden,
- Code auf der Projektseite hochzuladen,
- Code von der Projektseite zu löschen,
- Mithilfe der PicoBricks-Bibliothek die PicoBricks-Module anzusteuern.

## Welche MicroBlocks gibt es?

![MicroBlocks Übersicht](../Bilder/MicroBlocksUebersicht.png)

## Grundlegende Operationen mit MicroBlocks

Im Online-Editor verbinden (![Verbinden](../Bilder/Verbinden.png)) wir uns zu PicoBricks (stelle sicher, dass das Icon grün hinterlegt ist). Nun laden wir die vorhandenen Module für PicoBricks.

1. Klicke auf das *Plus-Zeichen* neben dem Wort *Module*:

   ![Modul hinzufügen](../Bilder/Moduleladen.png)

1. Klicke im nächsten Fenster auf *Kits and Boards* (wenn Du das nicht siehst, klicke erst links auf *Module*):

   ![Kits and Boards](../Bilder/KitsandBoards.png)

1. Klicke dann im nächsten Fenster auf *PicoBricks* und dann auf *Öffnen*:

   ![Wähle PicoBricks aus](../Bilder/ModulPicoBricks.png)

### Lassen wir die rote LED leuchten

Ziehe den Block `PicoBricks set red LED` zweimal auf die graue Fläche rechts von den Blöcken. Im zweiten Block, klicke auf den Schalter, um die rote LED wieder auszuschalten. Schiebe dann die beiden Blöcke so nahe aneinander, dass sie zusammenkleben:

![Lasse die rote LED leuchten](../Bilder/SetRedLED.png)

Führe den Code aus, indem Du auf diesen kombinierten Block doppelt klickst.

Kannst Du die rote LED leuchten sehen? Wahrscheinlich nicht. Sie leuchtet so schnell auf (und wird dann wieder ausgeschaltet), dass Du es gar nicht sehen kannst. Wir müssen also ein wenig Zeit vergehen lassen, bis sie sich wieder ausschaltet. Dazu ziehen wir den Block `Warte 500 Millisekunden` (Du findest ihn unter **Steuerung**) in das Programm und platzieren ihn zwischen den beiden anderen Blöcken:

![Warten wir ein Weilchen](../Bilder/SetRedLEDWait.png)

Klicke dann auf den *Play-Knopf* in der rechten oberen Ecke. Funktioniert Dein Programm?

Nein, es geht wieder nicht. Das liegt daran, dass wir erst noch einen `Wenn gestartet` Block einfügen müssen, damit das Programm weiß, wann es losgeht. Füge den Block über der ersten LED-Anweisung ein (Du findest ihn wieder unter **Steuerung**):

![Das Programm muss gestartet werden](../Bilder/SetRedLEDWenngestartet.png)

Drücke nun den *Play-Knopf*. Siehst Du, wie die LED aufleuchtet und dann (nach einer halben Sekunde) wieder ausgeht?

### Löschen wir die Blöcke wieder

Markiere die Blöcke, die wir eben auf die graue Fläche gezogen haben, indem Du mit der gedrückten linken Maustaste ein Rechteck um sie ziehst:

![Blöcke markieren](../Bilder/Bloecke_markieren.png)

Die markierten Blöcke werden hellgrün hinterlegt:

![Blöcke löschen](../Bilder/Bloecke_löschen.png)

Klicke dann mit der rechten Maustaste auf den Blöcken und wähle *delete selection*:

![Auswahl löschen](../Bilder/Auswahl_loeschen.png)

Die graue Fläche sollte wieder leer sein.

### Benutzen wir die RGB LED

Ziehe den *Wenn gestartet* Block (aus *Steuerung*) und den *PicoBricks set RGB LED color* Block (aus der *PicoBricks*-Bibliothek) auf die graue Fläche. Lass das Programm laufen (benutze den *Play*-Knopf):

![RGB LED ansteuern](../Bilder/Setze_RGBLED.png)

Wir haben gerade das RGB-LED-Modul grün aufleuchten lassen. Diese Farbe ist die Standardeinstellung, wenn wir den RGB-LED-Block aus der PicoBricks-Bibliothek ziehen. Um eine andere Farbe auszuwählen, klicke auf den grünen Punkt und wähle die gewünschte Farbe aus und schließe die Auswahl mit dem kleinen *X*:

![RGB LED blau ansteuern](../Bilder/Setze_RGBLED_blau.png)

Führe das Programm aus.

Wir haben die Arbeitslogik der RGB-LED schon vorher kennengelernt und wiederholen sie jetzt kurz. RGB-LEDs sorgen für unterschiedliche Farben durch das Mischen von rot, grün und blau in einem bestimmten Verhältnis. Wir können die Farbwerte auch direkt anpassen durch die Verwendung des *PicoBricks color r g b* Blocks in der PicoBricks-Bibliothek. Der Farbwert für jede Farbe kann maximal 255 betragen.

![PicoBricks Color Block](../Bilder/PB_Color.png)

**Quizfrage**

Wie viele verschiedene Farben kannst Du mit einer RGB-LED anzeigen?

*Antwort*

Mit einer RGB-LED können wir 256 x 256 x 256 = 16.777.216 verschiedene Farben darstellen.

Probieren wir das manuelle Setzen der Farbe aus! Ziehe den *PicoBricks color r g b* Block in den *PicoBricks set RGB LED color* Block anstelle der Farbe und setze Werte für rot/grün/blau:

![PicoBricks Color Block](../Bilder/PB_Color_250_90_158.png)

**Aufgabe**

Lass die RGB-LED in 500 ms Intervallen in rot, grün und blau aufleuchten!

### Töne mit dem Summer

Einen einfachen Warnton kann man mit dem Summer machen. Ziehe dazu den *PicoBricks beep* Block in die graue Fläche (lösche vorher alle Blöcke, bis auf *Wenn gestartet*):

![PicoBricks Beep Block](../Bilder/PB_beep.png)

Mit der MicroBlocks Klang-Bibliothek kann man verschiedene Töne ausgeben lassen. Damit können wir dann ein Warnprojekt machen, dass die rote LED und verschiedene Töne benutzt.

Lade die Klang-Bibliothek in den Editor:

1. Klicke auf das *Plus*-Zeichen neben *Module*.
1. Klicke nochmal auf *Module*.
1. Klicke auf *Klang*.
1. Klicke auf *Öffnen*.

![Klang-Bibliothek öffnen](../Bilder/Klang_Bibliothek_oeffnen.png)

Ziehe jetzt den *Spiele note* Block auf die graue Fläche und verbinde ihn mit *Wenn gestartet*. Lass das Program laufen. Welche Note wird abgespielt?

Jetzt erstelle eine Tonfolge mit 500 ms Abständen und verschiedenen Tönen:

![Spiele eine Notenfolge ab](../Bilder/Spiele_Notenfolge.png)

Du kannst die Töne ganz nach Deinem Geschmack abändern.

In der Klang-Bibliothek gibt es noch zwei andere Möglichkeiten, Töne zu erzeugen. Probiere sie aus und überlege, wie die Töne hierbei erzeugt werden.

![Blöcke in der Klang-Bibliothek](../Bilder/Klang-Bibliothek-Bloecke.png)

### Ausgaben auf dem OLED-Display

In diesem Abschnitt erfährst Du, wie Du das OLED-Display verwenden kannst, um Text auszugeben. Zur Verwendung des OLED-Displays in MicroBlocks, wir müssen die OLED-Grafikbibliothek in den Editor laden.

![Module - Graphics and Displays](../Bilder/Module_Graphics_and_Displays.png)

Zunächst klicken wir auf die `Module` in der linken Seitenleiste. Es erscheint ein neues Fenster.

1. Nochmal auf `Module` klicken.
1. Dann auf `Graphics and Displays` klicken.

![OLED Graphics](../Bilder/OLED_Graphics.png)

Zu guter Letzt auf `OLED Graphics` und dann `Öffnen` klicken.

**Initialisierung**

> Eine Aktion, durch die ein Computer oder ein Programm betriebsbereit gemacht wird.

Um das OLED-Display benutzen zu können, muss man es mit dem folgenden Block *initialisieren*. Man muss ihn immer einmal benutzen, bevor man auf das Display zugreifen kann.

![Initialisierungsblock](../Bilder/Initialize_Display.png)

Lass uns nun den Text "PicoBricks" auf dem Display erscheinen:

![Schreibe PicoBricks](../Bilder/Write_PicoBricks.png)

Das OLED hat eine Größe von 128 x 64 Pixeln (Bildpunkten). Wenn Du `X` und `Y` änderst, kannst Du den Text an anderer Stelle erscheinen lassen.

**Probier's aus**

Lass danach Deinen Namen ausgeben!

### Den Taster benutzen

Bei allen Aktivitäten, die wir bisher durchgeführt haben, haben wir unsere Projekte mit Start-Button auf der MicroBlocks IDE-Plattform gestartet. Wir können das aber auch tun, indem wir den Taster benutzen.
Um ein Projekt so zu starten, verwenden wir zunächst diese Schaltfläche (unter *Steuerung*):

![Wenn Taster](../Bilder/Wenn_Taster.png)

Danach müssen wir noch den *PicoBricks Button* Block (zu finden im *PicoBricks* Modul) in die grüne Fläche ziehen:

![Wenn PicoBricks Button](../Bilder/Wenn_PicoBricks_Button.png)

Wenn wir jetzt den Play-Knopf im Editor oben rechts klicken, können wir alle Blöcke unter dem `Wenn`-Block laufen lassen, sobald wir den Taster gedrückt haben. Probiere es zum Beispiel mit diesen Blöcken aus:

![Wenn PicoBricks Button](../Bilder/Wenn_PicoBricks_Button_Beep_LED.png)

**Probier's aus**

Erstelle folgendes Programm. Nachdem der Taster gedrückt wurde:

- Leuchtet die RGB LED rot, grün und blau (in halbsekündigem Abstand),
- ertönt der Summer,
- und es erscheint "PicoBricks" auf dem Display.

### Einen Code-Block löschen

Wenn Du einen Code-Block aus Deinem Projekt löschen willst, klicke rechts auf den Block und wähle *Block löschen*:

![Block löschen](../Bilder/Block_löschen.png)

Du kannst auch einen oder mehrere Code-Blöcke löschen, indem Du sie wieder in den Blockbereich nach links verschiebst:

![Blöcke löschen](../Bilder/Blöcke_löschen.png)

### Den Temperatur- und Feuchtigkeitssensor benutzen

Jetzt benutzen wir Blöcke, um die Temperatur anzeigen zu lassen. Dazu benutzen wir Blöcke des Temperatur- und Feuchtigkeitssensors.

Ziehe folgendes auf das Projekt:

![OLED Initialisierung](../Bilder/Wenn_gestartet_OLED_Init.png)

Jetzt ziehst Du den Block, mit dem Du Text auf dem OLED ausgeben lassen kannst, darunter. Danach ziehst Du den Block *PicoBricks temperature (°C)* (aus dem PicoBricks-Modul) an die Stelle des Textes. Das Projekt sollte danach so aussehen:

![Die Temperatur ausgeben](../Bilder/Write_PicoBricks_Temperature.png)

Jetzt gib die Feuchtigkeit mit derselben Methode aus. Das Programm sollte so aussehen:

![Die Temperatur ausgeben](../Bilder/Write_Humidity.png)

**Probier's aus**

Erstelle ein Programm, das sowohl die Temperatur, als auch die Feuchtigkeit gleichzeitig ausgibt. Tipp: benutze die Koordinaten, um die Ausgabe des zweiten Wertes zu verschieben.

### Lass den Propeller laufen mit dem Motor-Treiber-Modul

Jetzt lassen wir den DC-Motor, der PicBricks beiliegt laufen, indem wir den richtigen Code-Block benutzen. Damit können wir einen simplen Propeller bauen und mit dem Taster steuern!

#### Den Propeller anschließen

![Wir schließen den Propeller an](../Bilder/Propelleranschluss.jpg)

1. Weil wir einen DC-Motor verwenden, müssen wir den schwarzen Jumper (auf deutsch "Brücke") auf *DC MOTOR* stecken.
1. Dann schließen wir zwei Drahtstücke in der Schraubklemme "MOTOR 1" an und drehen sie mit einem kleinen Schraubenzieher fest.
1. Wir verbinden die beiden Drahtstücke mit dem Motor, auf den wir den Propeller gesteckt haben.

![Schraubklemmen - Detail](../Bilder/Schraubklemmendetail.jpg)

#### Den Propeller programmieren

Nun können wir den Motor programmieren.

1. Zuerst ziehen wir den Block "Wenn gestartet" und dann den Block, der es uns ermöglicht, den Motortreiber zu steuern auf unsere Projektseite:
![Motorkontrollblock](../Bilder/Motorkontrollblock_start.png)
1. Auf dem Motortreibermodul gibt es zwei DC-Motorbereiche, die man im Codeblock einzeln ansteuern kann. Da wir den Propeller an "MOTOR 1" angebracht haben, schreiben wir diesen Wert auch in das erste Feld (*set motor 1*).
1. Fangen wir mir einem langsam drehenden Motor an. Dazu spezifizieren wir die Geschwindigkeit ("Speed") mit *10*.
1. Damit wir den Propeller einfach stoppen können, benutzen wir den Taster. Dazu ziehen wir einen "Wenn *Bedingung*" Codeblock und nochmal den "PicoBricks Set motor" Codeblock auf die freie Fläche. Danach ziehen wir den Button-Codeblock auf die grüne Fläche im "Wenn *Bedingung*" Codeblock. Wir setzen den Motor wieder auf *1* und die Geschwindigkeit auf *0*:
![Motorsteuerung mit dem Taster](../Bilder/Motorsteuerung_komplett.png)
1. Jetzt können wir das Programm mit dem Startknopf in der Oberfläche starten. Der Propeller sollte sich langsam drehen. Wenn wir den Taster drücken, dann bleibt er stehen.

## Projekt: Farbige Noten

Jetzt wenden wir das Gelernte in einem größeren Projekt an. Wir werden das OLED Display, die RGB LED, den Taster und den Summer benutzen.

Wenn der Taster gedrückt wird, werden verschiedene Noten (Reihenfolge siehe unten) gespielt. Gleichzeitig wird die Note auf dem OLED Display ausgegeben und die RGB LED ändert dabei ihre Farbe.

Die Notenreihenfolge soll sein:
- A (500 ms)
- A (500 ms)
- A (500 ms)
- F (375 ms)
- C' (125 ms)
- A (500 ms)
- F (375 ms)
- C' (125 ms)
- A (1000 ms)

Der Codeblock, der eine Note spielt sieht so aus:

![Spielen einer einzelnen Note](../Bilder/Einzelne_Note.png)

Wenn Du den Codeblock "spiele Note" nicht siehst, muss Du die *Klangbibliothek* importieren.

Indem wir die oben gezeigten Codeblöcke aus der Klangbibliothek auf die Projektseite ziehen, können wir mit dem Summer die Melodie abspielen. Wir vervollständigen das Projekt, indem wir den RGB-Code in der gewünschten Farbe und den Codeblock hinzufügen, der es uns ermöglicht, zwischen diesen Tonblöcken auf das OLED zu schreiben.

![Marsch](../Bilder/March.png)

Der rot umrandete Block wartet auf das Drücken des Tasters und initialisiert das OLED Display.

Ein grün umrandeter Codeblock gibt die Note auf dem Display aus, bringt die LED zum Leuchten und spielt dann die Note.

Wenn alles funktioniert, können wir das Projekt auf unserem Computer speichern. Dazu klickst du auf das Datei-Symbol ![Datei](../Bilder/Datei_speichern.png) und wählst dann *Speichern*. Wenn Du einen Speicherort auf Deinem Computer ausgewählt hast, klicke auf *OK*.
