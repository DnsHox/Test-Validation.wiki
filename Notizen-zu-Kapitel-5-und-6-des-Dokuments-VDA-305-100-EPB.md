# Kapitel 5, Nachweis der Sicherheit der Austauschbarkeit
## Verantwortlichkeiten, Schnittstellenkoordinierung
### Grundsätzliches
Der OES des HOST und der Bremse erstellen eine eigene System FMEA gemäß der funktionales Verantwortlichkeiten im Kreuzaustausch und berichten dem OEM direkt, über den von ihr verantworteten Anteil.
## PMHF nach ISO 26262
### Grundsätzliches
Folgende Punkte gelten für den Nachweis einer PMHF in Übereinstimmung mit der ISO 26262
- Die Zuweisung von Sicherheitszielen von jeder Partei ist in Kapitel vier beschrieben.
- Jede Partei überwacht nur die von ihr ausgelieferte Hardware und bewertet nur die eigenen Messungen um die Sicherheitsziele für die Diagnoseabdecjung zu erreichen.
- Nur der OEM und hat das recht die einzelnen Bewertungen (PMHF) zu prüfen.

# Kapitel 6 Test Konzept
## Test Strategie
Nur der OES ist zur Freigabe des Teile, welches er liefert, berechtigt. Die Umfänge der Austauschbarkeitsspezifischen Tests, beziehen sich auf die Integration von Software zweier OES. Die von der der Zusammenbau Bremse festgelegten Anforderungen an die HOST Hardware, sollten vom ESC OES freigegeben und als Validierung betrachtet werden. Das V-Modell ist die Basis für die Entwicklung und Freigabe.

## Verifizierung
Es muss sichergestellt sein, dass die verschiedenen für die Entwicklungsstadien notwendigen Funktionen entsprechend der, mit dem OEM vereinbarten Spezifikationen umgesetzt werden und Fehler so früh, wie möglich erkannt werden. Das wird durch eine zweckmäßige, einmalige Verteilung der Testaufgaben und Verantwortlichkeiten zwischen den OES erreicht, unter der Berücksichtigung der grundsätzlichen Standarts und Qualitätsziele.

## Validierung
Für den Anwender muss sichergestellt sein, dass die spezifischen Anforderungen die relevante Funktion ausreichend präzise und vollständig beschreibt. Die Validierung wird für die einzelnen Teile, die der OES auf Basis der jeweiligen Anforderungen an jede Baugruppe, einschließlich der vereinbarten Austauschbarkeitsschnittstellen. 

## Test Stufen
Die Teststufen werden vom Softwareentwicklungsprozess, gemäß des V-Modells abgeleitet. Das Austauschbarkeitskonzept verlangt keine Hadrwarerelevanten Teststufen zwischen den OES, sodass Hardwarerelevante Teststufen im Verantwortungsbereich des jeweiligen OES liegen. Gemäß des Austauschbarkeitskonzeptes, sollten Softwaretests für den jeweiligen Lieferumfang ausgeführt werden und sie liegen im Verantwortungsbereich des jeweiligen OES.

## Allgemeines und Festlegung der Teststrategie
Abhängig vom Entwicklungsstand und vom Reifegrad des Projektes, müssen die Testaktivitäten mit von dem jeweiligen OES mit dem OEM abgestimmt werden und vom OES ausgeführt werden. Der ESC OES und der Bremsen OES sind verantwortlich für das erstellen von Testkonzepten auf Komponentenebene, für ihre Lieferanteile.

## Voraussetzungen für Komponenten und Systemtests
Wenn die Integrierte Bremse, die Zusammenbau Bremse und den EPB relevanten Teil des ESC umfasst, gibt es Abhängigkeiten zwischen dem ESC System und dem EPB System. Um unabhängig entwickeln zu können (inkl. Tests und Freigabe), sollte die jeweilige Komponente zwischen ESC OES und dem Bremsen OES bei einem vereinbarten Reifegrad ausgetauscht werden. 

Dazu werden die folgenden Komponenten benötigt:
### vom OEM:
- Sensorspezifikationen von Sensoren, welche für Sequenzsteuerungen innerhalb der Stimulationsmatrix für den OES zur Entwicklung der Sensorsimulation (z. B. PBC Einheit, Radgeschwindigkeitssensoren etc.)
- Kommunikationsmatrix zur Simulation der Fahrzeugkommunikation und der Bus Simulation durch den OES. Es wird empfohlen diese in ein Standartformat, wie _*dbc*_, _*Autosar XML*_, oder _*Fibex*_ zu überführen.


### vom ESC OES:
- ESC Hardware, abhängig vom Entwicklungsstatus, z. B. Prototypen.
- HOST Bibliothek (geschützte Version, Basisfunktionen etc.) für den Bremsen OES, zur Integration der PBC Software in den HOST.
- Toolkette des ESC Zusammenbaus für den Bremsen Zusammenhaus OES zur Integration der PBC Software in den HOST
- Bereitstellen einer Kommunikationsmatrix zur Restbussimulation an den Bremsen OES in dem vom OEM zur Auftragsvergabe spezifizierten Format zu jedem Software Entwicklungsstand.

### vom Bremsen OES:
- Aktuatoren der Parkbremse, alternativ eine Lastsimulation zur Entwicklung.
- PBC Bibliothek, inkl. PBC Paramfile

## Freigabeempfehlung 


# Begriffe
FMEA - **F** ehler **M** öglichkeits **E** influss **A** nalyse ist eine Methode. Dabei wird bei jedem System jede Fehlerursache betrachtet und jede Fehlerquelle jedes Bauteils untersucht. Sie dient dazu Anhand der Betrachtungen, Gegenmaßnahmen ergreifen zu können, um so jegliche Gefahr zu minimieren.
Sie gehört zur Hazard RA _("Hazard Risk Assessment")_, somit Entwicklungsprozess und ist eine Norm. Es gibt Bewertungskataloge für die FMEA Kennwerte. Nur dem OEM wird das Recht eingeräumt, in die einzelnen S-FMEAs Einsicht 
zu nehmen, jedoch nicht dem Kreuztauschpartner.

PMHF - **P** roballistische **M** etrik für **H** ardware **F** ehler ist im Endeffekt ein Instrument, mit der sich die Lebensdauer von Hardware einordnen lässt, ähnlich wie bei einer MTTF.  

Sequenz - Aufeinanderfolge von etwas gleichartigem