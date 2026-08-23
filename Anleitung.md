
<img width="1690" height="144" alt="grafik" src="https://github.com/user-attachments/assets/179f2aac-7eb2-40ec-b55d-b299afcb0b84" />

***

### 1 Karte laden
Öffnet Filepicker Dialog. Kann Bilddateien und .pdf laden, bei .pdf wird erwartet, dass auf der ersten Seite die Karte als Bild vorhanden ist.

***

### 2 Rotate Map
Dreht die Karte im Uhrzeigersinn - drei Mal rechts ist einmal links.

***
### 3 Overlay exportieren
Speichert die aktuelle Darstellung, d.h. die erzeugten Shapes sowie Notes als .json Datei. Speichert außerdem den Dateinamen der Karte im Export.
***
### 4 Overlay importieren
Lädt eine zuvor exportierte .json Datei. Karte sollte vor Import des Overlay geöffnet werden. Warnt falls Dateiname der aktuelle Karte vom Dateinamen des Export abweicht.
***
### 5 Pan/Zoom (auch [Esc] Taste)
Standardmodus: Links-Klick halten + Mausbewegung um Karte zu schieben. Mausrad für Zoom.
***
### 6 Nav Dreieck
Navigationsdreieck einblenden. Das Navigationsdreieck hat zwei Modus:
* Aktiv: Mauszeiger steht im 0-Punkt des Navigationsdreieck:
<img width="338" height="140" alt="grafik" src="https://github.com/user-attachments/assets/3b47d5fd-1744-4287-90fd-30073fe6ff75" />

Das Navigationsdreieck "hängt" am Mauszeiger und bewegt sich mit Mausbewegung. 
Im "Aktiv"-Modus gibt es drei Rotationsbewegungen:

* Rechts-Klicck halten + Mausbewegung: grobe und sehr schnelle Rotation
* [Shift] + Mausrad: Rotation in 1° Schritten, mittlere Geschwindigkeit
* Mausrad: Rotation in 0.1° Schritten für Feineinstellung. Langsame Geschwindigkeit.
* Links-Klick: "Aktiv"-Modus verlassen und Navigationsdreieck platzieren

* Nicht-Aktiv: Navigationsdreieck wird auf Karte dargestellt. 
<img width="359" height="215" alt="grafik" src="https://github.com/user-attachments/assets/e350ff9e-2811-4d23-aada-1c0f1a60a303" />

In diesem Modus kann das Navigationsdreieck frei verschoben werden, indem man es Links-Klick-Halten + Mausbewegung verschiebt.
* Doppel-Klick auf Navigationsdreieck wechselt in den "Aktiv"-Modus

Löschen: Das Navigationsdreieck kann nur per "Reset" (Punkt 16) von der Arbeitsfläche entfernt werden. Man kann es temporär aus dem Arbeitsbereich schieben.

***
### 7 Anlegedreieck
Anlegedreieck einblenden:

<img width="544" height="278" alt="grafik" src="https://github.com/user-attachments/assets/f70d6750-5806-4c89-867a-6c1652d85e31" />

Das Anlegedreieck verfügt ebenfalls über mehrere Modus:
* "Aktiv"
* "Nicht-Aktiv"
* "Angelegt"

Beim Einblenden ist der "Aktiv"-Modus aktiviert. Das bedeutet es versucht sich automatisch mit der Hypotenuse an die Seite des Navigationsdreieck anzudocken, über die es per Mausbewegung angenähert wird:

<img width="1159" height="496" alt="grafik" src="https://github.com/user-attachments/assets/82afe396-e41e-465a-b4a4-1bd40fe37188" />

Beim ziehen des Anlegedreiecks über die Kathete des Navigationsdreiecks wechselt das Anlegedreieck seine Ausrichtung:
<img width="1041" height="645" alt="grafik" src="https://github.com/user-attachments/assets/356b6d06-8d76-49ef-9511-fe5078e8261f" />

Das Anlegedreieck hat eine kleine Toleranz, sollte aber möglichst auf der Linie platziert werden. Links-Klick platziert es, damit wechselt es in den "Angelegt" Modus. In diesem Modus können beide Dreiecke nur noch über die angelegt Achse bewegt werden:

<img width="873" height="560" alt="grafik" src="https://github.com/user-attachments/assets/a7cd3278-d0d2-4f3b-be39-19fc62bca24e" />

Dazu Links-Klick-Halten + Mausbewegung auf das jeweilige Dreieck.

Doppelklick auf eines der beiden Dreiecke versetzt es wieder in den Aktiv Modus, es wird am Mauszeiger gefangen. 

Wenn das Anlegedreieck nicht angelegt ist, ~nicht auf Grund liegt und nicht vor Anker ist es in Fahrt, aber nicht in Fahrt durchs Wasser.~ im "nicht-Aktiv" Modus. Es verhält sich dann analog zum Navigationsdreick und kann per Links-Klick-Halten + Mausbewegung verschoben werden.

Löschen: Das Anlegedreieck kann nur per "Reset" (Punkt 16) von der Arbeitsfläche entfernt werden. Man kann es aber aus dem Arbeitsbereich schieben, falls es kurzfristig nicht benötigt wird.

***
### 8 Zirkel
Wenn der Zirkel aktiviert ist, kommt erst noch keine grafische Darstellung. Einzig der Mauszeiger wird mit einem Kreis umrahmt:

<img width="299" height="163" alt="grafik" src="https://github.com/user-attachments/assets/7233707d-8884-4a63-90fa-71aa9fb97e7f" />

Dies ist Phase 1, Links-Klick definiert den ersten Einstichpunkt. Ein zweiter Links-Klick definiert den zweiten Einstichpunkt, der Zirkel wird daraufhin eingeblendet:

<img width="534" height="310" alt="grafik" src="https://github.com/user-attachments/assets/201cae99-6435-4566-803c-9da8d6431d4a" />

In diesem Moment ist der Zirkel nicht aktiv. Ein Links-Klick auf einen Teil des Zirkel aktiviert ihn und er wird an den Mauszeiger gehängt. Optisch wird das durch einen Kreis um den Mauszeiger dargestellt:

<img width="330" height="211" alt="grafik" src="https://github.com/user-attachments/assets/4bb4ed83-07dd-46d3-878a-b15892afe599" />

In diesem "Aktiv"-Modus kann der Zirkel rotiert werden. Analog zum Navigationsdreieck gibt es drei Rotationsmodus:
* Rechts-Klick-Halten + Mausbewegung: Grobe Einstellung, schnelle Rotation
* [Shift] + Mausrad: Mittlere Einstellung in 1° Schritten, mittlere Geschwindigkeit
* Mausrad: Feineinstellung in 0.1° Schritten

Achtung, der Zirkel dreht unabhängig des Anfasspunkt um den Zentralen Punkt der beiden Schenkel.

Löschen: Der Zirkel kann per Reset (Punkt 16) gelöscht werden. Ein erneute Aktivieren der Zirkelfunktion löscht den aktuell dargestellten Zirkel ebenfalls.

***
### Eintragungs-Tools 9 - 12
Zeichnet entpsrechende Form um Eintragungen in der Karte vorzunehmen. Jede Form beginnt mit einem Links-Klick und verwendet Mausbewegung um Länge oder Radius zu bestimmen. Ein zweiter Links-Klick platziert die Form. Abbrechen mit [Esc] Taste oder Klick auf "Pan/Zoom". 
Der Zeichnungsmodus muss aktiv verlassen werden, z.B. mit Klick auf einen anderen Modus wie "Pan/Zoom".

<img width="347" height="80" alt="grafik" src="https://github.com/user-attachments/assets/3a7f5134-2f24-4918-b234-40fd245cd165" />

***
### 13 Text
Beschriftung hinzufügen. Links-Klick öffnet ein Eingabefenster.
<img width="469" height="192" alt="grafik" src="https://github.com/user-attachments/assets/8510a2bd-3081-4b43-a3e2-d6f7cc9e150c" />


***
### 14 Radierer 
Im Radiermodus können Formen entfernt werden. Der Radierer ist ziemlich "spitz" und erfordert genaues treffen der Form. Ggf. Zoomstufe erhöhen.
Text kann nicht radiert werden.

***
### 15 Notizen

Öffnen und Schließen des Notizblocks. Erlaubt freie Texteingabe.

<img width="514" height="381" alt="grafik" src="https://github.com/user-attachments/assets/6bb5931d-4fa0-46cf-9a44-87d36a217292" />


***
### 16 Reset
Reset entfernt Werkzeuge von der Arbeitsfläche. Formen, Text und Notizen werden nicht entfernt.

***