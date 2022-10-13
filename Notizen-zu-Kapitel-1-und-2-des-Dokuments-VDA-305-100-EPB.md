# Kapitel 1
## Vorab
Die Integration meint hier das softwareseitige einbringen einer EPB in ein ESC System. 

- Der Parking Brake Controller _(PBC)_ ist eine speziell für den Parking Brake Actuator zugeschnittene Softwarekomponente. 
- der HOST (in unserem Fall das IDB) beinhaltet die Leistungselektronik und notwendige Peripherie und steuert die erlebbaren Funktionen. 

# Kapitel 2
## zum EPB System gehören:
- Radbremsen, inkl. der notwendigen Aktuatoren
- PBC zur Ansteuerung der Parking Brake Aktuatoren
- HOST Software für die erlebbaren Funktionen, inkl. Peripherie
- gemeinsam genutzte Hardware, wie Prozessoren, Speicherbausteine, etc.

## Zum ESC System gehören:
- Hardware um aktiv an einer, oder an allen Radbremsen hydraulischen Druck aufbauen zu können.
- Software zur Realisierung der ESC Funktionen, wie ABS
- gemeinsam genutzte Hardware, wie Prozessoren, Speicherbausteine, etc.

## Anforderungen an eine el. Parkbremse im Rahmen der Integration
- die Anforderungen an eine el. Parkbremse müssen mindestens die gesetzlichen Anforderungen erfüllen
- die Anforderungen bleiben bei Integration in ein HOST System weiter verpflichtend
- durch Integration entstehen weder an Mechanik, noch an Elektronik neue Anforderungen
- Schnittstellendefinition zwischen Subsystemen  der Parkbremse, beschreiben Funktionsrahmen für maximale herstellerspezifische Funktionsausprägungen

## Aufteilung ZSB Bremse und HOST
Ist Grundvoraussetzung zur Kombinierung von Parkbremskomponenten verschiedener Hersteller
Die Ziele, welche mit dieser Unterteilung erreicht werden, sind:
- Verkapselung des Komponentenspezifischen Wissens
- Klare Definition von Verantwortungsbereichen
- unabhängiges Testen und die Freigabemöglichkeit verschiedener Herstelleranteile
- Herstellerspezifische Funktionalitätslevel der jeweiligen Komponenten ermöglichen 

## Umfang von ZSB Bremse und PBC Componenten
Wenn das Fahrzeug innerhalb eines definierten Neigungsbereiches geparkt in ist, muss es permanent gehalten werden, ohne das der Fahrer anwesend ist. Im Gegensatz dazu muss bei normaler Bremsung, die Bremse einen vorgegebenen Gradienten für eine gewisse Zeit halten, um das Fahrzeug zu verzögern bzw. halten zu können, wie z. B. bei der Autohold Funktion. Dazu muss ein Fahrer anwesend sein (Um einen Gradienten vorgeben zu können). Die richtige Freigabe der Bremse, meint das vollständige lösen der Bremse, sodass keine Kraft durch den Aktuator mehr anliegt.
Die PBC beinhaltet den Algorithmus zur Aufbringung der Klemmkraft, Modelle z. B Temperaturmodelle, Diagnoseroutinen, bspw. Service Mode zum wechseln der Bremsbeläge. Weiter stellt die PBC stellt dem HOST Informationen zur Diagnose zur Verfügung. Sie ist als eine Art Black box Software in den HOST integriert, weshalb sie vollständig getestet und freigegeben werden muss. Die Verwantwortung für die PBC liegt beim Hersteller der ZSB Bremse 

## Umfang des HOST inkl. EPB spezifischer SSM Komponenten
Der HOST muss dem Hersteller der ZSB Bremse die gesamte Peripherie bereitstellen, die notwendig ist, um die korrekte Funktion der Parkbremse sicherzustellen. 
### Hardwareseitig
- Leistungselektronik zur Betätigung der Bremse in beide Richtungen (betätigen und Lösen) und Messeinrichtungen zur Erfassung von Strömen und Spannungen
- Eine ESC Einheit zur bedarfsgerechten Unterstützung des Parkbremssystems bei statischen und dynamischen Funktionen
- Bereitstellung notwendiger Ressourcen in Form von flüchtigem und nicht flüchtigem Speicher, sowie Rechenleistung
- Kommunikationsschnittstelle zum Fahrzeugnetzwerk

### Softwareseitig
- ESC Funktionen zur Unterstützung des Parkbremssystems bei statischen und dynamischen Funktionen.
- Fahrerinfomationsschnittstelle 
- Fehlerverwaltung
- Degradationsmanagement
- Diagnoseschnittstelle
- Steuersoftware für die Leistungselektronik der EPB
- Signalverarbeitung
- Stillstandsmanager

Der Stillstandsmanager besteht weitestgehend aus erlebbaren Funktionen. Dazu gehören z B. eine Zustandserkennung des Fahrzeuges, oder auch Komfortfunktionen.
Die gesamte Verantwortung für das HOST Subsystem liegt beim Hersteller des ESC.

# Begriffe/Definitionen
OEM - Original Equipment Manufacturer; Erstausrüster/Originalhersteller
OES - Original Equipment Supplier; Originalzulieferer
PBC - Parking Brake Controller; Softwarekomponente speziell für Parking brake actuator
EPB - Electric Parking Brake; Elektrische Feststellbremse
HOST - Zentrale Steuereinheit; beinhaltet Leistungselektronik, sämtliche Peripherie und steuert erlebbare Funktionen
ZSB - Zusammenbau (in diesem Kontext)
SSM - Standstill manager
Degradationsmanagement - Bei Fehlererkennung, wird die Funktion der Bremse eingeschränkt, also die Funktionalität herabgesetzt.