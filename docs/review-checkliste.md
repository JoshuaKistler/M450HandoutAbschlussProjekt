# Review-Checkliste

Jede Frage wird mit Ja oder Nein beantwortet. Ein Nein ist ein Befund.

| Nr | Gruppe | Frage | Wo prüfen |
|---|---|---|---|
| 1 | Namen und Lesbarkeit | Enthält die Klasse keine auskommentierten Codezeilen mehr? | Geänderte Dateien |
| 2 | Namen und Lesbarkeit | Sind alle Zahlen mit fachlicher Bedeutung als benannte Konstanten definiert? | Geänderte Java-Klassen |
| 3 | Funktionen und Klassen | Hat jede Methode höchstens vier Parameter? | Service und Controller Klassen |
| 4 | Funktionen und Klassen | Kommt jede Methode mit maximal drei Verschachtelungsebenen aus? | Geänderte Java Methoden |
| 5 | Funktionen und Klassen | Ist jede Berechnungs und Geschäftslogik nur an einer einzigen Stelle im Code vorhanden, und nicht irgendwie Doppelt? | Service Klassen |
| 6 | Tests | Folgen alle Unit Tests dem einem bestimmten und gleichen Aufbau? | Testklassen |
| 7 | Tests | Beschreiben alle Testmethoden im Namen das erwartete Verhalten und die Bedingung? | Testklassen |
| 8 | Tests | Laufen alle automatisierten Tests mit dem Befehl ./mvnw verify ohne Fehler durch? | CI Pipeline |
| 9 | Sicherheit und Konfiguration | Sind Passwörter, API-Schlüssel und Zugangsdaten aus dem Quellcode ausgelagert? | Überall im Code |
| 10 | Sicherheit und Konfiguration | Enthalten Fehlermeldungen für Endbenutzer keine internen Stacktraces oder Datenbankdetails? | Controller und Exception Handler |
