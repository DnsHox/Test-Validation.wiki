# Kapitel 3 (Inhalt)
wird die Architektur der vorgestellt. Dazu gibt es zuerst einen Überblick über die gesamte Architektur, anschließend wird, das zusammenwirken einzelner Komponenten dargestellt und beschrieben. Weiter wird die Hardware, bzw. werden die Anforderungen an die Hardware der Elektronik beschrieben. 

# Kapitel 4
## Funktionale Sicherheit
Die Funktionale Sicherheit wird gemäß der ISO 26262 betrachtet. In diesem Dokument werden ausschließlich die E/E (**E**lektrische und **/** oder **E**lektronische) Komponenten der EPB betrachtet. Es werden keine Sicherheitsanforderungen an Signale gestellt, die mit dem ASIL Level QM eingestuft werden.
## Hazards 
Dieser Abschnitt befasst sich mit Hazards und die Einstufung in ASIL Level. Es sind auch die ASIL Einstufungen einzelner Funktionen und Teilfunktionen aufgeführt. 
## Klassifikation relevanter Signale und Unterfunktionen
Die dem PBC Modul zugewiesenen ASIL Einstufungen dürfen ASIL B nicht überschreiten, um Austauschbarkeits Sicherheitskonzept zu bewahren. Um das sicher zu stellen, sind ASIL Zerlegungen für Hazards mit Einstufung als ASIL C und D erlaubt.
## Hardware
Die Hardware wird in Anhängigkeit vom anliegenden Strom in Kombination mit der Fehleramplitude eingestuft.
## PBC Software Integration
Im Austauschbarkeitskonzept sind die Funktionen des PBC Funktionsblock vollständig in Software implementiert. In der Regel beinhaltet die ESC Funktionen mit einer Risikoeinstufung bis ASIL D. Die Implementierung muss man den Anforderungen der ISO 26262 erfolgen, Abschnitt _"Produktentwicklung auf Softwareebene"_ erfolgen. Insbesondere ausreichende Unabhängigkeit der PBC Funktion von anderen ESC Funktionen muss mittels geeigneter Messungen sichergestellt werden, wieder nach ISO 26262 _"Kriterien für Koexistenz"_

**weiter auf Seite 62**


# Begriffe
Arbitrierung - entscheidet beim CAN Bus, welches Steuergerät zu welchem Zeitpunkt sprechen darf