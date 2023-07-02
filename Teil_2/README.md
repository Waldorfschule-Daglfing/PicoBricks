# Programmieren mit Python

## Lernziele

Die Schüler lernen in diesem Teil:

- die Programmiersprache Python kennen,
- die Entwicklungsumgebung Thonny kennen,
- Mithilfe der MicroPython-Bibliothek die PicoBricks-Module anzusteuern.

## Einführung in Python

Laut [Wikipedia](https://de.wikipedia.org/wiki/Python_(Programmiersprache)) ist "Python eine universelle ... höhere Programmiersprache. Sie hat den Anspruch, einen gut lesbaren, knappen Programmierstil zu fördern".

## Ein einfaches Beispiel

Um zu sehen, wie man mit wenigen Codezeilen etwas erreichen kann, kopiere folgendes Beispiel in den Code-Editor von Thonny:

```py
from machine import Pin
from utime import sleep

pin = Pin("LED", Pin.OUT)

while True:
    pin.toggle()
    sleep(1)
```

Thonny sollte dann ungefähr so aussehen:

![Blinky Code in Thonny](../Bilder/Blinky.png)

Um den Code auszuprobieren, tue folgendes:

1. Klickt auf den kleinen grün-weißen *Play*-Button.

   Was passiert auf der Hardware? Siehst Du, wie die kleine grüne LED auf dem Raspberry Pi Pico blinkt?

2. Zum Stoppen, klicke auf das *Stop*-Icon.

### Der Code erklärt

Was passiert hier? Lass uns den Code genauer anschauen.

```py
from machine import Pin
from utime import sleep
```

Hier sagen wir Python, dass wir zwei sogenannte **Bibliotheken** benutze wollen. Das sind kleine vorgefertigte Programme, die wir **importieren** müssen, um darauf zuzugreifen. Diese beiden Bibliotheken beinhalten verschiedene **Funktionen**, die wir einzeln oder alle auswählen können. In diesem Fall benutzen wir von der Bibliothek `machine`die Funktion `Pin` und von `utime` die Funktion `sleep`.

```py
pin = Pin("LED", Pin.OUT)
```

Hier definieren wir eine **Variable** namens `pin`, die die Funktion `Pin` benutzt und zwar mit den **Parametern** `"LED"` und `Pin.Out`. Hinweis: die LED ist in der `machine`-Bibliothek vom Raspberry Pi Pico schon vordefiniert. Mit `Pin.Out` sagen wir nur, dass der Pin als **Ausgang** definiert ist.

```py
while True:
```

Hier beginnt das eigentliche Programm. Wir haben hier eine sogenannte `while`-Schleife, die ausgeführt wird, solange ihre Bedingung wahr ist. Das Keyword `True` ist immer wahr, also haben wir hier eine sogenannte **Endlosschleife**, die immer ausgeführt wird.

```py
    pin.toggle()
    sleep(1)
```

Und diese beiden Befehle werden nun ausgeführt. `pin.toggle()` lässt den Zustand des Pins immer ändern (er ändert sich von 0 nach 1 und umgekehrt). Mit `sleep(1)` sagen wir dem Programm, dass es eine Sekunde warten soll.

*Aufgabe*

- Kannst Du die LED schneller oder langsamer blinken lassen?

*Tipp*

- Wenn Du mehr über die `machine.Pin`-Bibliothek erfahren möchtest, schau doch in der [MicroPython-Dokumentation](https://docs.micropython.org/en/latest/rp2/quickref.html#pins-and-gpio) nach!

Bislang haben wir noch kein Modul von PicoBricks benutzt. Lass uns jetzt den Code so umschreiben, dass wir die rote LED blinken lassen.

### PicoBricks Blinky

Was wir wissen müssen, um die rote LED auf PicoBricks blinken zu lassen ist, dass die LED am "General Purpose I/O (GPIO)" Nummer "7" hängt. Mit dieser Angaben ist es kinderleicht, den Code oben zu ändern. Kannst Du Dir vorstellen, welche Stelle geändert werden muss?

```py
from machine import Pin
from utime import sleep

pin = Pin(7, Pin.OUT)    # Wir müssen nur den GPIO ändern

while True:
    pin.toggle()
    sleep(1)
```

Wir müssen nur einen Wert in unserer Variable ändern! Wenn wir statt `"LED"` nun die Nummer `7` verwenden, dann wird der richtige GPIO vom Raspberry Pi Pico angesprochen.

## Benutzen wir den Taster

Nachdem wir nun die rote LED ansteuern können, wollen wir den Taster benutzen, um die LED leuchten zu lassen. Dazu müssen wir wissen (das können wir auf PicoBricks ablesen), dass der Taster an **GP10** angeschlossen ist (also Pin Nummer 10). Wieder müssen wir unseren Code nur ein wenig modifizieren, um einen vollkommen neuen Programmablauf zu bekommen:

```py
from machine import Pin

led = Pin(7, Pin.OUT)
push_button = Pin(10, Pin.IN, Pin.PULL_DOWN)

while True:
   logic_state = push_button.value()
   if logic_state == True:
      led.value(1)
   else:
      led.value(0)
```

### Was haben wir geändert?

1. Der Import der Bibliothek `utime` ist weggefallen. Wir wollen ja keine Zeiten mehr messen.
2. Zur besseren Lesbarkeit des Codes haben wir die Variable `pin` in `led` umbenannt.
1. Wir haben eine neue Variable definiert, nämlich `push_button`:

   ```py
   push_button = Pin(10, Pin.IN, Pin.PULL_DOWN)
   ```

   Wir benutzen I/O Nummer "10" als Eingang (`Pin.IN`) und als sogenannter `PULL_DOWN`. das bedeutet, dass der normale Zustand des Pins "0" ist (wir "ziehen" den Wert nach 0).

1. In der `while`-Schleife fragen wir zunächst den Wert des Tasters ab und weisen ihn einer neuen Variablen (`logic_state`) zu (das machen wir nebenher).
1. Dann benutzen wir den Wert in einer `if`-Abfrage, um je nachdem zu entscheiden, was mit der LED passieren soll:

   ```py
   if logic_state == True:
      led.value(1)
   else:
      led.value(0)
   ```

   Wenn der Wert von `logic_state` (und damit des Tasters) `True` also wahr ist (was gleichbedeutend ist mit "1"), wird die LED erleuchtet. Ansonsten (`else`) eben nicht.

*Aufgabe*

- Wie kannst Du die LED immer leuchten lassen und nur dann dunkel werden lassen, wenn der Taster gedrückt ist? Tipp: es gibt hier mehr als eine Lösung!

### Lassen wir den Summer ertönen

Als Zusatz soll nun der Summer ertönen, wenn der Taster gedrückt ist. Von PicoBricks können wir ablesen, dass der Summer an GP20 angeschlossen ist. Kannst Du Dir ungefähr vorstellen, wie Du den Pin ansteuern kannst? Kleiner Tipp: Du musst ihn als Ausgang konfigurieren!

```py
from machine import Pin, PWM # ermöglicht Zugriff auf Pin und PWM

# Wir definieren die led-Variable:
led = Pin(7, Pin.OUT)

# Wir definieren die push_button-Variable:
push_button = Pin(10, Pin.IN, Pin.PULL_DOWN)

# Wir definieren die buzzer-Variable, die ein PWm-Signal auf Pin 20 legt:
buzzer = PWM(Pin(20, Pin.OUT))

# Wir definieren die Frequenz des PWM-Signals (1000 Hz):
buzzer.freq(1000)

while True:
   logic_state = push_button.value()
   if logic_state == True:
      led.value(1)
      buzzer.duty_u16(6000)
   else:
      led.value(0)
      buzzer.duty_u16(0)
```

*Aufgaben*

- Wie beeinflusst Du den Ton, den der Summer von sich gibt?
- Was passiert, wenn Du den letzten Befehl (`buzzer.duty_u16(0)`) weglässt? warum passiert es?

*Tipp*

- Wenn Du mehr über die `machine.PWM`-Bibliothek erfahren möchtest, schau doch in der [MicroPython-Dokumentation](https://docs.micropython.org/en/latest/rp2/quickref.html#pwm-pulse-width-modulation) nach!

## Temperaturmessung

Benutzen wir jetzt zwei ganz andere PicoBricks-Module. Wir wollen die aktuelle Temperatur und Feuchtigkeit auf dem OLED-Display ausgeben lassen.

```py
from machine import Pin, I2C, ADC         # ermöglicht Zugriff auf die PicoBricks Hardware
from PicoBricks import SSD1306_I2C, DHT11 # ermöglicht Zugriff auf das OLED-Display und den DHT-Sensor
import utime                              # ermöglicht Zugriff auf die Zeitbibliothek

# Wir definieren die Breite und Höhe des Displays:
WIDTH  = 128
HEIGHT = 64

# Wir definieren die Pins sda and scl:
sda = machine.Pin(4)
scl = machine.Pin(5)

# Wir definieren eine Variable Namens ic2 für die I2C-Kommunikation (mit 20 MHz):
i2c = machine.I2C(0, sda=sda, scl=scl, freq=2000000)

# Wir definieren das OLED-Display (Breite, Höhe, Busanschluss):
oled = SSD1306_I2C(WIDTH, HEIGHT, i2c)

# Wir definieren den Pin, an dem der DHT-Sensor sitzt (GP11):
pico_temp = DHT11(Pin(11))

# Wir definieren eine Variable mit der aktuellen Zeit:
current_time = utime.time()

while True:
    if utime.time() - current_time >= 3:        # mach alle drei Sekunden ein Update
        current_time = utime.time()             # Setze die aktuelle Zeit neu
        try:
            pico_temp.measure()                 # mach eine Messung
        except Exception as e:                  # Wenn die Messung nicht geklappt hat
            print("Daten können veraltet sein") # Zeige Text an
        oled.fill(0)                            # Lösche das OLED-Display
        oled.show()                             # Zeige die 0 Werte
        temperature = pico_temp.temperature     # Setze die Variable temperature
        humidity = pico_temp.humidity           # Setze die Variable humidity
        oled.text("Temperatur: ", 15, 10)       # Zeige "Temperatur: " auf dem OLED an Position x = 15 y = 10 an
        oled.text(str(int(temperature)), 55, 25)
        oled.text("Feuchtigkeit: ", 13, 40)     # Zeige "Feuchtigkeit: " auf dem OLED an Position x = 13 y = 40 an
        oled.text(str(int(humidity)), 55, 55)
        oled.show()                             # Zeige alles auf dem OLED
        utime.sleep(0.5)                        # Warte eine halbe Sekunde
```

*Aufgaben*

- Kannst Du die LED rot aufleuchten lassen, wenn die Temperatur über einen bestimmten Wert steigt?
- Kannst Du den Text am linken Rand des Displays anzeigen lassen?
- Was passiert, wenn Du `str(int(temperature))` in `str(temperature)` änderst?

*Tipps*

- Wenn Du mehr über die `machine.I2C`-Bibliothek erfahren möchtest, schau doch in der [MicroPython-Dokumentation](https://docs.micropython.org/en/latest/rp2/quickref.html#hardware-i2c-bus) nach!
- Wenn Du mehr über die `machine.ADC`-Bibliothek erfahren möchtest, schau doch in der [MicroPython-Dokumentation](https://docs.micropython.org/en/latest/rp2/quickref.html#adc-analog-to-digital-conversion) nach!

## Zitterdraht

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

### Der Programmcode

Der folgende Programmcode sorgt für das Spiel.

```py
from machine import Pin, I2C, Timer # ermöglicht Zugriff auf die PicoBricks Hardware
from picobricks import SSD1306_I2C  # ermöglicht Zugriff auf das OLED-Display
from utime import sleep             # ermöglicht Zugriff auf die Zeitbibliothek

# Wir definieren die Breite und Höhe des Displays:
WIDTH  = 128                                            
HEIGHT = 64

# Wir definieren die Pins sda and scl:
sda = machine.Pin(4)
scl = machine.Pin(5)

# Wir definieren eine Variable Namens ic2 für die I2C-Kommunikation (mit 20 MHz):
i2c = machine.I2C(0, sda=sda, scl=scl, freq=2000000)

# Wir definieren das OLED-Display (Breite, Höhe, Busanschluss):
oled = SSD1306_I2C(WIDTH, HEIGHT, i2c)

# Wir definieren GP1 als Ausgang
wire = Pin(1,Pin.OUT)

# Wir definieren GP7 für die LED als Ausgang
led = Pin(7,Pin.OUT)

# Wir definieren GP20 für den Buzzer als Ausgang
buzzer = Pin(20, Pin.OUT)

# Wir definieren GP10 als Eingang für den Taster
button = Pin(10,Pin.IN,Pin.PULL_DOWN)

# Wir definieren eine Variable für die abgelaufene Zeit
endtime =0   


while True:
    led.low()                           # Zu Beginn ist die LED aus
    oled.fill(0)                        # Wir zeigen folgenden Text an
    oled.show()
    oled.text("ZITTERDRAHTSPIEL", 0, 0)
    oled.text("Tastendruck", 15, 17)
    oled.text("zum Start", 25, 35)
    oled.show()
    # Wenn der Taster '0' ist, zeigt das OLED an 'SPIEL BEGONNEN'
    while button.value() == 0:
        print("Drücke den Taster")
    oled.fill(0)
    oled.show()
    oled.text("SPIEL", 25, 35)
    oled.text("BEGONNEN", 25, 45)
    oled.show()
    wire.high()
    timer_start=utime.ticks_ms()
    # Wenn wire '1' ist, also der Draht berührt wurde, zeigt das OLED 'GAME OVER'
    while wire.value() == 1:
        print("Gestartet")
    # Berechnung der abgelaufenen Zeit
    endtime = utime.ticks_diff(utime.ticks_ms(), timer_start)
    print(endtime)
    oled.fill(0)
    oled.show()
    oled.text("GAME OVER!", 25, 35)
    oled.text(endtime + "ms" , 25, 45)
    oled.show()
    # Die LED leuchtet und der Summer summt
    led.high()
    buzzer.high()
    # Warten wir für fünf Sekunden und starten dann neu
    sleep(5)
    ```
