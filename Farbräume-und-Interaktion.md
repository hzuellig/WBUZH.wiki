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
**Todo:** <br/>Mache ein eigenes Beispiel und bespiele den RGB Farbwert über mouseX, mouseY. Du kannst die Variablen auch mehrfach verwenden oder mathematische Operationen ausführen. mouseX+10 würde beispielsweise 10 zu dem Wert von mouseX hinzuzählen. Du kannst übrigens die Operationen direkt an der Stelle verwenden, wo du die Argumente übergibst. <br/>
`fill(mouseX+10)`<br/>
Wer etwas Inspiration braucht: https://editor.p5js.org/hzuellig/sketches/7OXILsCFW <br/>

## Farbraum verändern
Du hast vielleicht festgestellt, dass es relativ schwierig ist, im RGB Farbmodus Farben gezielt auf Sättigung und Dunkelheit hin zu verändern. Der RGB Farbraum basiert auf additiver Farbmischung https://de.wikipedia.org/wiki/RGB-Farbraum. <br/>
P5.js bietet uns an, den Farbmodus zu verändern. Mit dem Befehl `colorMode(HSL);` stellen wir den Farbmodus um. <br/>
Damit ändert sich die inhaltliche Bedeutung der Argumente, die wir den Farbfunktionen (z.Bsp. `fill()`) übergeben. Statt `fill(r,g,b);` (rot, grün, blau) sind es nun Hue, Saturation und Lightness Angaben. <br/>Hue (Farbe) geht von 0-360 (Farbkreis)<br/>
Saturation (Sättigung) von 0-100 (bei 100 volle Sättigung)<br/>
Lightness (Helligkeit) von 0-100 (0 schwarz, 100 weiss, 50 volle Farbe) <br/><br/>
### Die drei Faktoren Hue, Saturation, Lightness
Ihr könnt in diesem Farbmodus nämlich gezielt die Sättigung oder Helligkeit einer Farbe verändern. Das HSL Farbmodell basiert auf dem Farbkreis [(Link Farbkreis)](https://de.wikipedia.org/wiki/Farbkreis) und ergänzt die Dimensionen Sättigung und Helligkeit einer Farbe. Dreidimensional kann man sich das so vorstellen:<br/>
[[https://github.com/hzuellig/Creative_Coding/wiki/images/HSL_color_solid_dblcone_chroma_gray.png \| width=400px]]<br/>
_By Hcl-hcv_models.svg: Jacob RusHSL_color_solid_dblcone.png: SharkDderivative work: SharkD  Talk - Hcl-hcv_models.svgHSL_color_solid_dblcone.png, CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=9802536_
<br/>**Hue** ist die Farbdimension und bildet sich in der Darstellung auf dem Kreis in 360 Grad ab.<br/>
**Saturation** ist die Farbsättigung und bildet sich in ab der Horizontalen. Je ungesättigter desto grauer wird es gegen die Mitte.<br/>
**Lightness** ist die Helligkeitsdimension und bildet sich in der Vertikalen ab. Je heller, desto weisser, je dunkler desto schwärzer.<br/>
Farbmodus in p5.js: https://p5js.org/reference/#/p5/colorMode colorMode(HSL) stellt den Farbmodus auf HSL um.<br/>
Dann sind die drei Argumente in fill(180,50,50); (Beispiel) nicht mehr Rot, Grün, Blau sondern Hue, Saturation, Brightness.<br/><br/>

Betrachtet das Beispiel von vorhin im HSL Modus: [Beispiel im HSL Farbmodus](https://editor.p5js.org/hzuellig/sketches/givz7Xu8D)