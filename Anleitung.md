# Dokumentation der Navigations-Toolbar

<img width="1690" height="144" alt="grafik" src="https://github.com/user-attachments/assets/179f2aac-7eb2-40ec-b55d-b299afcb0b84" />

---

### 1 Karte laden
Öffnet einen Datei-Auswahldialog (Filepicker). Es können Bilddateien und `.pdf`-Dokumente geladen werden. Bei PDF-Dateien wird vorausgesetzt, dass die Karte als Bild auf der ersten Seite eingebettet ist.

---

### 2 Rotate Map
Dreht die Karte im Uhrzeigersinn um jeweils 90°. (Dreimal nach rechts entspricht einer Drehung nach links).

---

### 3 Overlay exportieren
Speichert die aktuelle Darstellung (alle erzeugten Formen, Linien sowie Notizen) als `.json`-Datei. Der Dateiname der geladenen Karte wird im Export automatisch mitgesichert.

---

### 4 Overlay importieren
Lädt eine zuvor exportierte `.json`-Datei. Die dazugehörige Karte sollte vor dem Import bereits geöffnet sein. Das System warnt automatisch, falls der Dateiname der aktuellen Karte von dem im Export hinterlegten Namen abweicht.

---

### 5 Pan/Zoom (auch per [Esc]-Taste)
Der Standardmodus der Anwendung:
* **Karte verschieben:** **Links-Klick halten** und die Maus bewegen.
* **Zoomen:** **Mausrad** drehen.

---

### 6 Nav Dreieck

<img width="359" height="215" alt="grafik" src="https://github.com/user-attachments/assets/e350ff9e-2811-4d23-aada-1c0f1a60a303" />

Blendet das Navigationsdreieck ein. Dieses verfügt über zwei verschiedene Modi:

#### Modus: Aktiv
Der Mauszeiger befindet sich exakt auf dem Nullpunkt des Dreiecks. Das Navigationsdreieck „hängt“ fest am Cursor und folgt jeder Mausbewegung.
In diesem Modus stehen drei Optionen zur Rotation zur Verfügung:
* **Grobe/Schnelle Rotation:** **Rechts-Klick halten** + Mausbewegung.
* **Mittlere Rotation (1°-Schritte):** **[Shift]** + **Mausrad**.
* **Feineinstellung (0,1°-Schritte):** Nur das **Mausrad** drehen.
* **Platzieren:** Ein einfacher **Links-Klick** beendet den aktiven Modus und platziert das Dreieck auf der Karte.

<img width="338" height="140" alt="grafik" src="https://github.com/user-attachments/assets/3b47d5fd-1744-4287-90fd-30073fe6ff75" />

#### Modus: Inaktiv
Das Navigationsdreieck liegt fest auf der Karte auf.
* **Verschieben:** Kann durch **Links-Klick halten** + Mausbewegung frei auf der Karte verschoben werden.
* **Reaktivieren:** Ein **Doppelklick** auf das Dreieck wechselt zurück in den *Aktiven Modus*.



* **Entfernen:** Das Navigationsdreieck kann ausschließlich über die Funktion **Reset** (Punkt 16) von der Arbeitsfläche gelöscht werden. Alternativ kann es temporär aus dem sichtbaren Bereich geschoben werden.

---

### 7 Anlegedreieck
Blendet das Anlegedreieck ein. 

<img width="435" height="222" alt="grafik" src="https://github.com/user-attachments/assets/f70d6750-5806-4c89-867a-6c1652d85e31" />

Das Anlegedreieck verfügt über drei verschiedene Modi:

#### Modus: Aktiv
Dieser Modus ist direkt nach dem Einblenden aktiv. Das Anlegedreieck heftet sich an den Mauszeiger und versucht automatisch, sich mit seiner Hypotenuse an die Seite des Navigationsdreiecks anzudocken, der es per Mausbewegung angenähert wird. Zum Beispiel, beim Ziehen des Anlegedreiecks über die Kathete des Navigationsdreiecks passt das Anlegedreieck seine Ausrichtung automatisch an:

<img width="214" height="160" alt="grafik" src="https://github.com/user-attachments/assets/6e372965-d040-4763-8e57-3b95a17fe81c" />  ==>
<img width="215" height="130" alt="grafik" src="https://github.com/user-attachments/assets/7af7cea3-001d-4c13-9c1a-b5b873adb475" />






Das Werkzeug besitzt eine kleine Einrast-Toleranz, sollte jedoch möglichst präzise an der Linie platziert werden. Ein **Links-Klick** platziert das Dreieck und wechselt in den Modus *Angelegt*.

#### Modus: Angelegt
In diesem Modus sind beide Dreiecke miteinander gekoppelt und können nur noch entlang der gemeinsamen Anlegeachse (zum Parallelverschieben) bewegt werden.
* **Verschieben:** **Links-Klick halten** + Mausbewegung auf dem jeweiligen Dreieck.
* **Lösen:** Ein **Doppelklick** auf eines der beiden Dreiecke versetzt es zurück in den *Aktiven Modus* (es hängt wieder frei am Mauszeiger).

<img width="436" height="280" alt="grafik" src="https://github.com/user-attachments/assets/a7cd3278-d0d2-4f3b-be39-19fc62bca24e" />

#### Modus: Inaktiv
Befindet sich das Anlegedreieck nicht im aktiven oder angelegten Zustand (sprich: frei abgelegt auf der Karte), verhält es sich analog zum inaktiven Navigationsdreieck. Es kann mittels **Links-Klick halten** + Mausbewegung frei verschoben werden.

* **Entfernen:** Das Anlegedreieck kann ausschließlich über die Funktion **Reset** (Punkt 16) von der Arbeitsfläche gelöscht werden. Es kann bei Nichtgebrauch jedoch einfach aus dem Arbeitsbereich geschoben werden.

---

### 8 Zirkel
Nach dem Aktivieren des Zirkels erfolgt zunächst keine grafische Darstellung des Werkzeugs. Der Mauszeiger wird stattdessen von einem Indikator-Kreis umrahmt.

<img width="299" height="163" alt="grafik" src="https://github.com/user-attachments/assets/7233707d-8884-4a63-90fa-71aa9fb97e7f" />

* **Phase 1 (Mittelpunkt):** Der erste **Links-Klick** definiert den Einstichpunkt (Zentrum des Kreises).
* **Phase 2 (Radius):** Der zweite **Links-Klick** definiert den Radius/Abstand. Daraufhin wird das Zirkel-Inlay auf der Karte eingeblendet.

<img width="534" height="310" alt="grafik" src="https://github.com/user-attachments/assets/201cae99-6435-4566-803c-9da8d6431d4a" />

In diesem Moment ist der Zirkel inaktiv platziert. Ein **Links-Klick** auf einen beliebigen Teil des Zirkels aktiviert ihn erneut und hängt ihn an den Mauszeiger (wieder erkennbar am Kreis um den Cursor).

<img width="330" height="211" alt="grafik" src="https://github.com/user-attachments/assets/4bb4ed83-07dd-46d3-878a-b15892afe599" />

Im **Aktiven Modus** kann der Zirkel rotiert werden. Analog zum Navigationsdreieck gibt es drei Rotationsgeschwindigkeiten:
* **Grobe Einstellung:** **Rechts-Klick halten** + Mausbewegung.
* **Mittlere Einstellung (1°-Schritte):** **[Shift]** + **Mausrad**.
* **Feineinstellung (0,1°-Schritte):** Nur das **Mausrad** drehen.

*Hinweis: Der Zirkel rotiert unabhängig vom gewählten Anfasserpunkt immer um den zentralen Scheitelpunkt der beiden Schenkel.*

Wenn der Zirkel an die Kanten der Karte bewegt wird, rotiert er automatisch rechtwinlick zur jeweiligen Kante. Dies vermeidet langes ausrichten, wenn z.B. zum messen einer Entfernung oder zur Abnahme des Abstands zu einem Median.

* **Entfernen:** Der Zirkel kann über den **Reset** (Punkt 16) gelöscht werden. Alternativ löscht ein erneutes Aktivieren der Zirkel-Funktion in der Toolbar den aktuell dargestellten Zirkel.

---

### Eintragungs-Tools 9 bis 12 (Linie, Pfeil, Kreis, Marker)
Dienen zum Zeichnen von Formen für Eintragungen und Markierungen direkt auf der Seekarte.

<img width="347" height="80" alt="grafik" src="https://github.com/user-attachments/assets/3a7f5134-2f24-4918-b234-40fd245cd165" />

* **Bedienung:** Jede Form beginnt mit einem **Links-Klick** (Startpunkt). Durch anschließende Mausbewegung wird die Länge oder der Radius bestimmt. Ein zweiter **Links-Klick** platziert die Form final.
* **Abbrechen:** Der laufende Zeichenvorgang kann jederzeit mit der **[Esc]**-Taste oder durch Klick auf „Pan/Zoom“ abgebrochen werden.
* **Hinweis:** Der Zeichenmodus bleibt standardmäßig für aufeinanderfolgende Zeichnungen aktiv. Er muss aktiv verlassen werden (z. B. durch Auswahl von „Pan/Zoom“).

---

### 13 Text
Ermöglicht das Hinzufügen von Textbeschriftungen. Ein **Links-Klick** auf der Karte öffnet das Eingabefenster.

<img width="469" height="192" alt="grafik" src="https://github.com/user-attachments/assets/8510a2bd-3081-4b43-a3e2-d6f7cc9e150c" />

---

### 14 Radierer
Im Radiermodus können gezeichnete Formen wieder von der Karte entfernt werden. Der Radierer besitzt eine sehr feine, punktuelle Erkennung („spitze“ Hitbox) und erfordert ein präzises Treffen der jeweiligen Formlinie. Erhöhe bei Bedarf die Zoomstufe der Karte. 
*Hinweis: Text-Elemente können mit diesem Werkzeug nicht ausradiert werden.*

---

### 15 Notizen
Öffnet und schließt ein separates Notizblock-Fenster zur freien Texteingabe. Die hier hinterlegten Notizen werden beim Overlay-Export mitgespeichert.

<img width="514" height="381" alt="grafik" src="https://github.com/user-attachments/assets/6bb5931d-4fa0-46cf-9a44-87d36a217292" />

---

### 16 Reset
Entfernt temporäre Werkzeuge (wie Navigationsdreieck, Anlegedreieck und Zirkel) sofort von der Arbeitsfläche. Dauerhafte Karteneintragungen (gezeichnete Formen, Linien, Texte) sowie die Inhalte des Notizblocks bleiben davon unberührt.
