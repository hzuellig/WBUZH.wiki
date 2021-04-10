# Formen, Stile, Komposition
Beim Erstellen eines Sketches spielen verschiedene Faktoren eine Rolle:<br/>

Format - Wie gross ist mein Sketch? Welche Proportionen hat er?<br/>
Form - Kreis, Ellipse, Linie, Rechteck?<br/>
Position - Wo platzieren wir es auf unserer Leinwand?<br/>
Grösse - Welche Grösse haben die Formen?<br/>
Proportion - Beziehungen zwischen den Formen<br/>

Mit diesen fünf Beziehungen kann man schon Vieles machen. Zur Inspiration:
![Inspiration Formen](https://raw.githubusercontent.com/hzuellig/WBUZH/main/Formen.png)

## Reihenfolge der Befehle
Schreibt zuerst diesen Befehl für ein Rechteck und dann einen Kreis, sieht es so aus.
`rect(10,190,380,10);`<br/>
`ellipse(200,200,200,200);`<br/>
[[https://raw.githubusercontent.com/wiki/hzuellig/Creative_Coding/images/Reihenfolge.png \| height=300px]] <br/>
Wechselt einmal die Reihenfolge der Zeichnungsbefehle.
Was passiert und was könnt ihr daraus schliessen?<br/><br/>
Die Befehle werden von oben nach unten abgearbeitet und gezeichnet. Zeichnet ihr zuerst einen Kreis und dann ein Rechteck, dann liegt das Rechteck auf dem Kreis.
## Stile
Alle Objekte, die wir bisher gezeichnet haben, besitzen eine Konturlinie und sind weiss gefüllt. Der Hintergrund ist hellgrau. Das sind Voreinstellungen können und verändert werden.
### Konturlinien
Standardmässig ist die Konturlinie 1 Pixel breit.<br/>
`strokeWeight(10);`<br/>
Mit diesem Befehl setzt du die Linie auf 10 Pixel.<br/>
Möchtest du, dass das Objekt gar keine Konturlinie hat, kannst du das so angeben:<br/>
`noStroke();`
### Füllung
In einem ersten Schritt schauen wir uns Füllungen von schwarz bis weiss, inklusive der Grauwerte an. Die Werte liegen im Bereich von 0 bis 255, wobei 255 weiss, 128 mittelgrau und 0 schwarz ist.<br/>
Bisher war der Hintergrund immer hellgrau, die Striche immer schwarz und die Füllung immer weiss. <br/>
Um den Hintergrund zu ändern können wir den Befehl `background(0)` verwenden. Auch background ist ein Befehl von P5.js. Unter der Referenz lest ihr https://p5js.org/reference/#/p5/background <br/>
`background(color)` und unter Parameter gray Number: specifies a value between white and black  (0-255)<br/>
Der Befehl  `background(0)` kreiert einen schwarzen Hintergrund.<br/>
Um die Farbe der Füllung zu verändern, könnt ihr den Befehl `fill(255);` verwenden. Unter fill https://p5js.org/reference/#/p5/fill findet ihr `fill(value)` - auch hier ist der value wieder von 0-255 möglich. 
### Grösse des Sketches
`createCanvas(500, 700);`<br/>
Die Grösse des Sketches gibst du ganz am Anfang in der setup Funktion an. Das erste Argument ist die Breite, das zweite die Höhe. 

***
**Alle Angaben zu Objektstil müssen ausgeführt werden, bevor das Objekt auf den Canvas gezeichnet wird! Diese Stilangaben sind so lange gültig, bis du sie durch neue Definitionen ersetzt, d.h. überschreibst.**

***
:fire: **And now you try:**  <br/>
Gestalte eine freie Komposition.
Wähle das Format und positioniere dabei die Formen (weiss, grau, schwarz) bewusst – arbeite mit den oben genannten Prinzipien.