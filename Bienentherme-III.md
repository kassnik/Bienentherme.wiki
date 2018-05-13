Die Bienentherme ist ein 100%iges OpenSource Projekt zum erstellen einer Bienenbeobachtungsplattform mit 
Hardwarekomponenten, welche im Handel für kleines Geld zu kaufen sind.
Das Low-Budget Projekt hat das Ziel, es Imkern zu ermöglichen, zu heutigen Hardwarepreiskosten 
Smarte Bienenvölkeranalysewerkzeuge selbst ohne Programmierkenntnisse zusammenzubauen lassen.

Gegenwärtig ist ein **Tages-Flugbienenaktivitätszähler** erstellt mit OpenCV und als Hardware Plattform ein Raspberry Pi 3.
Mit Kamera, Ladegerät soll man mit einem Smartphone in der Lage sein, am Bienenstand die berechneten Statistiken mit einem 
Mobilem Endgerät wie beispielsweise einem Handy oder Tablet in einem Web-Interface auslesen zu können.
Dafür bracht man am Bienenstand nur Strom, der Raspberry Pi baut sich sein eigenes Wifi-Netzwerk auf, auf welchen man sich mit seinem mobilen Gerät verbinden und eine Internetseite mit den Statistiken abrufen kann.

Ebenso wird an einer **Bienenvolk-Hyperthermie** auf Low-Budget Basis gearbeitet. Gegenwärtig sind alle Prototypen meiner Meinung nach noch nicht ausgereift und eine Anleitung zum und der Code stehen solange noch nicht öffentlich, weil für die Hyperthermie ein erhöhter Energieaufwand nötig ist und solange die Lösung noch nicht ausgereift ist, möchte ich keine halbfertige Lösung vorstellen. Trotzdem stelle ich die Versuche vor, welche Heizmethoden in Laufe der Entwicklung ausprobiert wurden und möchte meine manigfaltigen Erfahrungen mit diversen Hardwarekomponenten wie Peltier-Elementen, selbstgebauten Heiz-Wiederständen, Heizlüfter. 

Die Herausforderung in diesem Projekt ist das Resultat der Bienentherme auf für nicht technisch versierte Imker verfügbar zu machen. Es gibt viele Projekte im Netz welche die einzelnen Komponenten schon längst programmiert und Programmcode für die einzelenen Module wie beispielsweise einer Waage mit einem Standard-Gewichtssensor. Die Problematik ist jedoch, dass es für Standardhardware keine Gesamtlösung nur für Imker gibt, welche keine Programmiererfahrung und wenig Zeit zum aufsetzen des Systems haben. Meine Vision ist, dass man nach einer einfachen Installation von Rasbian auf einem Rasperry Pi 3 oder falls man den Bienenaktivitätszähler nicht bracht und beispielsweise nur die Bienenwaage braucht, dass man sich dann die standard-Komponenten welche man im normalem Elektronik-Versandhandel erwirbt, und in 15 Minuten die Bienenbeobachtungsstation per Anleitung zusammengebaut bekommt. Dass es reicht, mit wenigen Handgriffen und Kommandozeilen Code auf dem Raspberry Pi direkt die komplette Bienenbeobachtungsstation per Video-/Tutorial-Anleitung zusammenstellen zu können.

Vorerst werde ich ein Raspberry Pi Image zum Herunterladen veröffentlichen, da die Intallationsautomatisierungen mit Docker, Docker-Compose bzw. Docker Stack noch gebaut werden müssen. Ziel ist, nach erfolgreicher Installation des Rasberry Pi Images und Ansetzen der gewünschten Sensoren (Temperatursensor, Gewichtssensor, Kamera zum Flugaktivitätstracking an die Low-Budget Hardware, dass anschließend direkt die Datenaufnahme in eine lokale Datenbank beginnt und das Webinterface direkt verfügbar ist, mit dem man auch die Bienentherme konfigurieren kann. 

Entwickler sollen auch die Möglichkeit, bei Bedarf den Code anzupassen und selbst eigene Module zu indivitdualisieren oder zu erweitern. Ebenfalls kann im Forum ein Erfahrungsaustausch stattfinden bei dem Erkenntsnisse geteilt und Verbessert werden.

Elektronische Hardware ist heutzutage spott-billig geworden. Der Rasberry Pi 3 bietet für etwas mehr als 30€ eine Hardware-Basis, auf der man Lösungen mit überschaubarem Aufwand ausarbeiten kann, welche auf dem Markt noch gar nicht existieren
 oder völlig überteuert sind oder gar nur in Forschungseinrichtungen aufwändig erstellt wurden. 

Diese Projekt befindet sich noch in der Anfangsphase. Der Bienenzähler ist implementiert und wird veröffentlicht. Es wird an der Datenpersistenz und der Visualisierung über mehrere Tage gearbeitet, genauso wie an der Bienenvolk-Innen-Außen-Temperaturaufzeichnung und der Gewichtsaufzeichnung. Da dies ein gemeinnütziges Freizeit-Projekt ist und wegen meiner Vollzeit-Arbeit kommen die Fortschritte leider nur langsam voran. 

In der Pipeline ist ebenfalls eine Low-Budget Bienenwaage. Denkbar ist eine Einfache zum selbst zusammenschrauben Bienenwaage mit standard-Elektronikteilen. Die Kosten sollten sich vorraussichtlich unter 80€ betragen. Vorteil bei einer derartigen Bienenwaage ist im vergleich zu viel teureren kommerziellen Produkten, dass man per Web-Interface die Gewichtszunahme in einem gewünschten Diagramm auf einer Zeitachse begutachten kann. 

