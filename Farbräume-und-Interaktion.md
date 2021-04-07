# Farben und Interaktion
Bis jetzt haben wir bloss mit schwarz, weiss und Grauwerten gearbeitet.
Um Farben zu erzeugen können wir mit drei Argumenten die roten, grünen und blauen Anteile einer Farbe angeben. Die Farben beziehen sich auf das RGB Farbmodell. Die drei Zahlen sind für die Werte von rot, grün und blau. Sie reichen von 0 bis 255 für jeden Farbkanal. 0 ist kein Anteil der Farbe, 255 voller Anteil. Versuchen wir es mit einer türkisfarbenen Farbe:<br/>
`fill(0, 128, 128);`<br/>
Wir können sogar einen vierten Parameter hinzufügen, der die Transparenz steuert. Der Alpha-Wert reicht von 0 bis 255.<br/>

`fill(0, 128, 128, 100);`<br/>

Hier noch einmal zusammenfassend erklärt: <br/>

`fill(0)` Mit einem Argument ergibt sich ein Wert zwischen schwarz und weiss<br/>
`fill(0, 100)` Mit zwei Argumenten ergibt sich ein Wert zwischen schwarz und weiss. Das zweite Argument ist die Transparenz. 0 ist ganz transparent, 255 ganz deckend.<br/>
`fill(255,0,0)` Mit drei Argumenten bezieht sich die erste Angabe auf den Rotwert, die zweite auf den Grünwert, die dritte auf den Blauwert<br/>
`fill(255,0,0, 100)` Mit vier Argumenten bezieht sich die erste Angabe auf den Rotwert, die zweite auf den Grünwert, die dritte auf den Blauwert und die vierte auf die Transparenz.<br/><br/>
Analog zu `fill(0)` funktionieren auch `background(0)` oder `stroke(0)`.<br/><br/>

## Interaktion
Wir möchten nun ein bisschen Interaktion ausprobieren und mit dem Mauszeiger die Farben ändern. P5.js stellt uns sogenannten Systemvariablen zur Verfügung, über die wir die x und y Koordinate der Maus abfragen können. Die Variablen heissen `mouseX` und `mouseY`. Im Beispiel [Beispiel Interaktion mouseX](https://editor.p5js.org/hzuellig/sketches/jyYpde2JK) wird die x Position der Maus verwendet, um den Background anzupassen. <br/>
Probiere, eine Kopie dieses Beispiels zu machen und mouseY für die Farbe des Kreises zu verwenden. <br/>

***
Todo: Mache ein eigenes Beispiel und bespiele den RGB Farbwert über mouseX, mouseY. Du kannst die Variablen auch mehrfach verwenden oder mathematische Operationen ausführen. mouseX+10 würde beispielsweise 10 zu dem Wert von mouseX hinzuzählen. Du kannst übrigens die Operationen direkt an der Stelle verwenden, wo du die Argumente übergibst. <br/>
`fill(mouseX+10)`<br/>