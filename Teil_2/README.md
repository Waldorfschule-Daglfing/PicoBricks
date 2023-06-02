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

1. Klicke im nächsten Fenster auf *Kits and Boards*:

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