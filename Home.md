# Einführung
**Dieses Wiki enthält eine Reihe von Inputs, Übungen und Links. Ihr arbeitet unterschiedlich schnell und mit unterschiedlichem Vorwissen das ist in Ordnung – ihr müsst nicht alles durcharbeiten. Wichtiger ist, dass ihr auswählt, experimentiert, entwerft, Varianten erstellt und begreift, wie Gestaltung und Code zusammenhängen können. Im Prinzip könnt ihr je nach Vorwissen irgendwo einsteigen, die Schwierigkeitsgrade nehmen aber graduell zu.** <br/>

* [Auf dieser Seite](https://github.com/hzuellig/WBUZH/wiki/) bekommst du einen Einblick in die Arbeitsumgebung und die Referenz
* [Formen zeichnen](https://github.com/hzuellig/WBUZH/wiki/Formen,-Stile,-Komposition) bietet einen Einstieg für Anfänger
* [Variablen, Rhythmus, Komposition](https://github.com/hzuellig/WBUZH/wiki/Variablen) baut auf dem Formen zeichnen auf und führt ein neues Programmierkonzept (die Variablen) ein
* [Interaktionen, Farbmodus](https://github.com/hzuellig/WBUZH/wiki/Farbr%C3%A4ume-und-Interaktion) benutzt eine Systemvariable, steigt ein in etwas Farbenlehre, und behandelt das RGB und das HSL Farbmodell. Ergänzend dazu ist die Übung Interaktion of Colors aufbauend auf Studien von Joseph Albers.
* [Schleifen](https://github.com/hzuellig/WBUZH/wiki/Schleifen) ist das anspruchsvollste Kapitel und führt ein, wie in JavaScript eine Schleife geschrieben wird. While Schleifen, for Schleifen und schlussendlich auch geschachtelte Schleifen werden eingeführt.<br/>

Übungen sind so markiert: :fire: **And now you try:**
***
**Kurzer Video zum Einstieg (60 s), Einblick in Creative Coding Arbeiten aus dem Vorkurs F+F: https://vimeo.com/535234869** <br/>
Die Arbeiten stammen von Lia Looser, Ben Reusser und Ella Rocca. Die Konzepte, die wir behandelt hatten, entsprechen denen, die hier behandelt sind – ohne die doppelte Schleife. Den Code ihrer Arbeiten könnt ihr euch hier anschauen: <br/>
Lia Looser: https://editor.p5js.org/lia.l/sketches/kyHB48TpI<br/>
Ben Reusser: https://editor.p5js.org/Benen/sketches/jQupv-2Qo<br/>
Ella Rocca: https://editor.p5js.org/yasqueenella/sketches/c55z5MXMV<br/>


<a href="https://vimeo.com/535234869" target="_blank">[[images/intro.png\| width=600px]]</a><br/>
***

# P5.js kennenlernen
## Referenz, Arbeitsumgebung, Grundfunktionen

In dieser Einheit arbeitest du mit P5.js und bekommst einen Einblick in Creative Coding. Dieses aktuelle Gebiet schlägt eine Brücke zwischen Gestaltung und Code und beinhaltet das Erzeugen von Bildern durch Algorithmen. Der Reiz der Arbeit besteht im Wechsel zwischen visueller Erscheinung und regelhafter Beschreibung. Die Arbeitsumgebung P5.js wurde mit dem Ziel entwickelt, Gestaltenden zu ermöglichen, Code als Gestaltungsinstrument zu nutzen.

## Browserbasierter Editor
Mit dem Live-Editor kann man eigene Programme (aka Sketches) direkt im Browser ausführen lassen. Sobald ihr einen sogenannten Sketch (=Zeichnung) erstellt, so seht ihr zwei Blöcke Code. Der erste Block heisst setup() und der zweite draw(). In Programmiersprache nennt man solche Blöcke Funktionen. Ihr werdet diese zwei Funktionen für alle eure Sketches brauchen. setup() wird einmal aufgerufen und ausgeführt, nämlich dann, wenn man das Programm startet. draw() dagegen wird Standardmässig 60 Mal in der Sekunde aufgerufen. In setup() gehören Grundeinstellungen wie die Grösse der canvas (=Zeichenfenster). Innerhalb draw() wird gezeichnet. Alle Befehle zum Zeichnen gehören in die draw() Funktion. <br/>
Ihr könnt den Live Editor benutzen, ohne einen Account anzulegen. Aber falls ihr eure Arbeit speichern möchtet, müsst ihr ein (Gratis) Profil anlegen. (Alternativ kann man die Arbeiten auch lokal speichern)<br/>

***

:fire: **And now you try:**<br/>[https://editor.p5js.org/](https://editor.p5js.org/) in einem modernen Browser (Chrome, Firefox, Safari, Microsoft Edge) aufrufen. 

## Zeichnen 
Der Nullpunkt unseres Koordinatensystems liegt in der linken oberen Ecke.<br/> ![Bild Koordinatensystem](https://raw.githubusercontent.com/wiki/hzuellig/Creative_Coding/images/Koordinatensystem.jpg)<br/>
Um dich vertraut zu machen, kannst du erste einfach Formen zeichnen. Wir beginnen mit einem Punkt. P5.js bietet uns verschiedene Funktionen, um Formen zu zeichnen. Je nach Form müssen unterschiedliche Angaben gemacht werden. Für einen Punkt sind das x und y Koordinate, für einen Kreis hingegen x und y Koordinate des Mittelpunkts und Durchmesser. Für ein Rechteck wiederum ist es die x und y Koordinate der linken oberen Ecke, Breite und Höhe. 
Die Art der Schreibweise (=Syntax) findest du in der Referenz.<br/>[https://p5js.org/reference/](https://p5js.org/reference/)
Schau dir als Beispiele folgende Formen an:<br/>
* Linie: https://p5js.org/reference/#/p5/line
* Ellipse https://p5js.org/reference/#/p5/ellipse
* Rechteck https://p5js.org/reference/#/p5/rect
Auf jeder Seite findest du oben ein Beispiel einer Anwendung. Bei `line()` ist das `line(30, 20, 85, 75);` <br/>
Diese Befehlszeile bedeutet, rufe den (P5.js internen) Befehl line auf mit den Werten (=Argument) 30, 20, 85, 75. Die Argumente sind immer in runden Klammern notiert – unterschiedliche Argumente sind mit Komma getrennt und jeder Befehl endet mit einem Strichpunkt. <br/>
Was bedeuten nun diese Argumente? Ihr ahnt wahrscheinlich, dass sie mit der Geometrie zu tun haben – eine Linie kann ich im Koordniatensystem mit x1,y1,x2,y2 angeben. Wie aber ist die Reihenfolge? <br/>
Dafür müsst ihr in der Referenzseite etwas weiter runter scrollen, dort steht bei Syntax: `line(x1, y1, x2, y2)`. Hier werden nun nicht mehr konkrete Werte wie im Beispiel oben angegeben, sondern Platzhalter.  Und dann bei Parameters wird erklärt, was die Bedeutung dieser Platzhalter ist. <br/>
x1 Number: the x-coordinate of the first point<br/>
y1 Number: the y-coordinate of the first point<br/>
x2 Number: the x-coordinate of the second point<br/>
y2 Number: the y-coordinate of the second point<br/>
Am Anfang arbeitet man sehr viel mit der Referenz! Mit der Zeit kennt man die Befehle auswendig :-)<br/>

***

:fire: **And now you try:** <br/>
<span style="color:#0d7f73">Mach dich mit den drei Formen vertraut und erstelle einen ersten Sketch, bei dem du sie verwendest. <br/>
Zur Erinnerung: alle Befehle gehören in die draw Funktion und müssen mit einem Strichpunkt abgeschlossen werden. <br/>
Falls du ein Beispiel möchtest: https://editor.p5js.org/hzuellig/sketches/sbg3Xljxe</span>