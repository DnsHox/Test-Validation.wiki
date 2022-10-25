# Kapitel 7: Handling von Fehlerhaften Komponenten
Gemäß der Einteilung der EPB Komponenten in Kapitel zwei, werden bei einem Defekt unter Umständen alle drei Parteien involviert. Erst der OEM, anschließend die beiden OES des EBP Systems. Des Weiteren wird eine Unterteilung in zwei Zeitfenster vorgenommen: 
1. Das der allgemeinen Entwicklungsaktivitäten und der Serienauslieferung
2. Das der länger andauernden Feldbeobachtungen 

Grundsätzlich sind die jeweiligen OES für ihren Lieferumfang verantwortlich. Fehlerhafte Komponenten dürfen nur vom jeweiligen OES aussortiert werden. Alle involvierten Parteien, müssen in der Lage sein den Fehlerspeicher aus zu lesen. 
Aufgrund der Systemarchitektur ist die Diagnosefunktionalität inkl. des Auslesbarkeit des Fehlerspeichers Teil des ESC. Verantwortungstrennung gemäß des Lieferumfangs. Das bedeutet, dass die ESC ihre Komponenten überwacht und die Bremse ihre angesteuerten Aktuatoren ebenfalls überwacht. Notwendige Signale werden zwischen ESC und Zusammenbau Bremse ausgetauscht. 