# Variablen, Schleifen und bedingte Anweisungen

## Was wir in diesem Teil lernen werden

Wir lernen:

- Variablen zu erstellen,
- Variablen zu definieren,
- Schleifen zu definieren und ihre Funktion zu verstehen,
- die Wiederholungsschleife zu verwenden,
- und bedingte Anweisungen auszuführen.

## Definieren wir eine Variable und beginnen wir eine Schleife

**Was ist eine Variable?**

> Variablen sind Strukturen, die Informationen speichern, die im Computerprogramm geändert werden können. Wir können uns Variablen als Container vorstellen, die Informationen enthalten.

### Benutzen wir Variablen

1. Klicke auf *Variablen*:
   ![Variablen](../Bilder/Variablen.png)
1. Klicke auf *Variable hinzufügen*, um eine neue Variable zu erstellen und ihr einen Namen zu geben:
   ![Variable erstellen](../Bilder/Variable_erstellen.png)
1. Wenn Du der Variablen einen Namen gegeben hast (zum Beispiel "Zähler"), klicke auf *OK*. Du siehst, dass die Variable zwischen den anderen Variablen eingefügt wird. Dann kannst Du sie auf die Programmieroberfläche ziehen:
   ![Variable "Zähler""](../Bilder/Variable_Zähler.png)

**Übung**

Erstelle eine Variable mit dem Namen "Daglfing".

### Setzen wir einen Startwert für die Variable

Setzen wir den Startwert für "Daglfing" auf *0*. Um das zu tun, benutzen wir den Block ![Variablenstartwert](../Bilder/Variablenstartwert.png). Ziehe den Block auf die Oberfläche und benutze den Dropdown, um die Variable "Daglfing" auszuwählen:

![Variable "Daglfing"](../Bilder/Variable_Daglfing.png)

Jetzt ziehe einen "Wenn gestartet" Block auf die Oberfläche und verbinde beide Blöcke. Damit setzen wir den Startwert von "Daglfing" auf *0*, sobald das Programm startet.

![Variable "Daglfing" mit Startwert "0"](../Bilder/Daglfing_Startwert_Null.png)

### Erhöhen des Variablenwertes mit dem Taster

Wir wollen jetzt jedes Mal, wenn wir den Taster drücken den Wert der Variablen erhöhen und ihn auf dem OLED-Display ausgeben. Dafür müssen wir den "Wenn"-Block mit Bedingung auf die Oberfläche ziehen und dafür sorgen, dass bei jedem Druck des Tasters etwas passiert. Du erinnerst dich sicherlich, wir haben das schon mal gemacht.

Um die Variable "Daglfing" bei jeder Wiederholung der Schleife um eins zu erhöhen, ziehen wir den Block ![Variablenänderung](../Bilder/Ändere_Daglfing.png) auf die Oberfläche.

Um den Wert der Variable "Daglfing" auf dem OLED-Display anzuzeigen, initialisieren wir zunächst das OLED-Display und geben dann jedes Mal den Wert aus. Dazu benutzen wir den Variablenblock für "Daglfing" und den Block, um etwas auf dem Display auszugeben ("write"). Nach diesem Schritt ziehen wir noch den "warte xxx Millisekunden" Block in unser Projekt, um die Reaktionszeit zu verkürzen. Das gesamte Programm sollte in etwa so aussehen:

![Ausgabe der Variablen "Daglfing"](../Bilder/Inkrement_Daglfing.png)

Jetzt können wir unser Projekt ausführen. Jedes Mal, wenn wir den Taster drücken, wird zuerst die Daglfing-Variable um "1" erhöht und dann auf dem Display ausgegeben.

## Was ist eine Schleife?

Ein Prozess, der sich kontinuierlich wiederholt, bis eine bestimmte Bedingung erfüllt ist, wird als Schleife bezeichnet. Wenn man beispielsweise Tee aufbrühen möchte, muss man Wasser auf den Herd stellen und darauf warten, dass es kocht. Man muss dabei in bestimmten Abständen prüfen, ob das Wasser kocht. Das ist ein Zyklus.

In MicroBlocks verwenden wir den Block ![Wiederhole X mal](../Bilder/Wiederhole_x_mal.png), um die Codeblöcke, die wir hineinziehen, so oft zu wiederholen, wie angegeben.

Wir verändern nun unser aktuelles Programm. Wir werden die rote LED nun so oft ein- und wieder ausschalten, wie der aktuelle Wert der Variablen "Daglfing" ist.

Kümmern wir uns zunächst um das Ein- und Ausschalten. Wir wollen:

- Die rote LED einschalten.
- 500 ms warten.
- Die rote LED wieder ausschalten.
- Nochmal 500 ms warten.

Weißt Du noch, wie das geht (haben wir alles schon mal gemacht)? Nein? So funktioniert es:

![Rot blinkende LED](../Bilder/Rotblinkende_LED.png)

Diese Blöcke müssen wir nun in eine Schleife packen. Ziehe den Schleifen-Block auf die Oberfläche und passe die Blöcke ein:

![Rot blinkende LED in einer Schleife](../Bilder/Rotblinkende_LED_in_Schleife.png)

Nun wollen wir die Schleife ja nicht 10-mal durchlaufen, sondern "Daglfing"-mal. Also ziehen wir die Variable "Daglfing" in die Schleifenbedingung:

![Rot blinkende LED in einer Daglfing-Schleife](../Bilder/Rotblinkende_LED_in_Daglfing_Schleife.png)

Zu guter Letzt ersetzen wir den "warte 500 Millisekunden"-Block in unserem Programm mit dem Obigen:

![LED in Schleife](../Bilder/LED_Schleifen_Programm.png)

*Beachte*

Neben Schleifen, die nur eine bestimmte Anzahl an Durchläufen haben, gibt es auch Schleifen, die unendlich oft wiederholt werden. Diese Schleifen kannst Du mit dem ![Code-Block "fortlaufend"](../Bilder/fortlaufend.png) Code-Block erstellen. Diesen brauchst Du im nächsten großen Projekt.

## Was ist eine bedingte Anweisung?

Wenn/dann (oder auch falls/sonst) ist eine bedingte Anweisung.  Bedingte Anweisungen führen eine gewünschte Aktion aus, wenn eine bestimmte Bedingung erfüllt ist. Wir verwenden diese Ausdrücke oft in unserem täglichen Leben. Zum Beispiel kochen wir Wasser, um Tee zuzubereiten. Wir schalten den Herd nach dem Kochen des Wassers aus - das ist eine bedingte Anweisung. Wenn die Wassertemperatur 100 °C übersteigt, dann müssen wir den Herd ausschalten. Wir verwenden auch bedingte Anweisungen, um bedingte Operationen auf Programmierplattformen durchzuführen. In diesem Abschnitt werden wir ein Projekt entwickeln, das die wenn-dann-Anweisung verwendet. In MicroBlocks wird der Block für falls-sonst verwendet. Der Zweck und die Verwendung dieses Codeblocks werden im folgenden Diagramm erläutert.

![Falls-sonst-Block](../Bilder/falls-sonst-Block.png)

## Projekt: Smarte Kühlung

Klimaanlagen dienen im Sommer der Kühlung und im Winter der Erwärmung. Klimaanlagen passen den Heiz- und Kühlgrad an die Umgebungstemperatur an. Dazu nutzen sie Temperatursensoren zur Temperaturregelung. Darüber hinaus werden in Gewächshäusern Temperatur und Luftfeuchtigkeit gemeinsam gemessen. Um diese beiden Werte auf dem gewünschten Niveau im Gleichgewicht zu halten, wird versucht, mit dem Ventilator für einen Luftstrom zu sorgen. In PicoBricks kannst Du Temperatur und Luftfeuchtigkeit separat messen und mit diesen Messungen mit der Umgebung interagieren. In diesem Projekt bereiten wir mit PicoBricks ein Kühlsystem vor, das die Lüftergeschwindigkeit automatisch an die Temperatur anpasst.

In unserem Projekt werden wir zunächst die vom Temperatur- und Feuchtigkeitssensor DHT11 gemessenen Temperaturwerte auf PicoBricks anzeigen. Anschließend definieren wir einen Temperaturgrenzwert über dem der an PicoBricks angeschlossene Gleichstrommotor zu rotieren beginnt. Wenn die Temperatur wieder fällt, stoppt der Gleichstrommotor automatisch.

### Die Verdrahtung

Wie zuvor verbinden wir den Gleichstrommotor mit dem Motorsteuerungsblock. Der Temperatursensor ist ja bereits mit dem PicoBricks verbunden.

![Die Verdrahtung](../Bilder/Smarte_Kühlung_Verdrahtung.png)

### Die Aufgabe

Schreibe ein MicroBlocks-Programm, das folgendes tut:

1. Gib die aktuelle Temperatur auf dem OLED-Display aus. Schreibe "Temperatur: xx".
1. Benutze die Temperatur, um mit Hilfe einer falls/sonst-Abfrage den Motor ein- oder wieder auszuschalten.

*Tipps*

- Die Anzeige und die Abfrage müssen in einer Endlosschleife untergebracht sein.
- Die Ausgabe des Textes benötigt zwei Ausgabeblöcke.

### Lösung: Der Programmcode

Der folgende Programmcode stellt eine Lösung für die Aufgabe dar:

!["Smarte Kühlung" Code in MicroBlocks](../Bilder/Smart_Kühlung.png)

## Projekt: Zitterdraht

Bei Projekten muss es nicht immer darum gehen, Probleme zu lösen und Dinge einfacher zu machen. Es gibt auch spaßige Projekte, die einem helfen, sich weiterzuentwickeln. Aufmerksamkeit und Konzentration sind in vielen Bereichen gefragt. Es gibt ein Spiel, mit dem wir beides trainieren können. Wie wäre es daher mit einer Runde "Zitterdraht" mit PicoBricks?

Du hast sicher schon einmal gehört, dass Computer mit Nullen und Einsen arbeiten. 0 steht für das Fehlen von Elektrizität und 1 für das Vorhandensein von Elektrizität. In elektronischen Systemen können Nullen und Einsen verwendet werden, um eine Situation direkt zu steuern. Ist die Tür geschlossen oder nicht? Ist das Licht an oder aus? Ist das Bewässerungssystem eingeschaltet oder nicht? Um solche Informationen zu erhalten, wird eine Statusprüfung durchgeführt. In diesem Projekt werden wir das Aufmerksamkeits- und Konzentrationsspiel "Zitterdraht" mit Hilfe eines Leiterdrahtes, des Summers und des LED-Moduls aufbauen.

Zur Vorbereitung des Projekts benötigst Du zwei Stecker-Stecker-Überbrückungskabel und einen 15 cm langen biegsamen Leiter. Wenn der Spieler bereit ist, wird er aufgefordert, den Taster zu drücken, um das Spiel zu starten. Wenn das Überbrückungskabel beim Drücken der Taste den Leiterdraht in der Hand des Spielers berührt, erkennt PicoBricks dies und gibt eine akustische und schriftliche Warnung aus. Auch die Zeit vom Spielbeginn bis zum Ende wird auf dem OLED-Bildschirm angezeigt. Wir setzen den Timer zurück, nachdem der Benutzer den Taster gedrückt hat. Dann legen wir eine Spannung von 3,3 V an den Leiterdraht an, der mit dem GPIO1-Pin von PicoBricks verbunden ist. Ein Ende des vom Spieler gehaltenen Kabels wird mit einem Masse-Pin von PicoBricks verbunden. Wenn der Spieler mit dem Überbrückungskabel in seiner Hand den leitenden Draht berührt, fällt der GPIO1-Pin in die Position Passiv/Aus/0. Dann endet das Spiel und es gibt Licht-, Schrift- und Audio-Feedback und die verstrichene Zeit wird auf dem OLED-Bildschirm in Millisekunden angezeigt. Nach 5 Sekunden wird der Spieler aufgefordert, die Taste zum Neustarten zu drücken.

### Die Verdrahtung

![Die Verdrahtung](../Bilder/buzz_wiring_diagram.png)

### Wie man die Verdrahtung aufbaut

Zusammen mit dem PicoBricks-Kit, brauchst Du:

1. Zwei Stück von den "20 cm M-M Jumper Wires" aus der Schachtel. Ein Ende des an die Masse (GND) anzuschließenden Kabels wird 4-5 cm abisoliert und zu einem Ring gebogen.

2. Außerdem noch einen blanken Leiterdraht (Dein Lehrer gibt Dir einen). 

![Die Materialien](../Bilder/buzz_construction_stages.png)

3. Biege den Leiterdraht auf dem Protoboard nach Deinen Vorstellungen wie gewünscht (mit vielen Kurven wird das Spiel schwieriger) und stecke ihn in die äußersten Löcher des **Protoboards**. Bevor Du beide Enden einsteckst, musst Du die Schlinge von dem bearbeiteten Kabel durchführen (Das wird ja unser Detektor).

4. Verbinde das andere von dem Schlingenkabel mit einem GND-Pin des Raspberry Pi Picos:

![Zitterdraht und Schlingenkabel: Seitenansicht](../Bilder/buzz_construction_stages2.png)

![Zitterdraht und Schlingenkabel: Ansicht von oben](../Bilder/buzz_construction_stages3.png)

5. Stecke ein Ende des übrig gebliebenen Kabels, in das Loch direkt neben dem Ende des leitenden Drahts auf dem Protoboard.

![Jumper Wire](../Bilder/buzz_construction_stages5.png)

6. Verdrehe das Ende der beider Kabel unter dem Protoboard, so dass sie elektrisch verbunden sind.

![Kabelverbindung](../Bilder/buzz_construction_stages6.png)

7. Biege das andere Ende des auf dem Protoboard platzierten Leiterdrahts so, dass er nicht herauskommt.

![Sichern des Kabels](../Bilder/buzz_construction_stages7.png)

8. Verbinde das andere männliche Ende des Überbrückungskabels, das Du in Schritt 6 um das Ende des Leiterdrahts gewickelt haben, mit dem Pin **GP1** des Raspberry Pi Picos.

![Verdrahtung von GP1](../Bilder/buzz_construction_stages8.png)

### Lösung: Der Programmcode

Der folgende Programmcode sorgt für das Spiel.

![Zitterdraht-Code in MicroBlocks](../Bilder/buzz-wire-gane-microblocks.png)