# Endpunkte GamesLibrary

| Methode | Pfad | Zweck |
| :--- | :--- | :--- |
| `GET` | `/api/games` | Alle Spiele aus der Datenbank abrufen |
| `POST` | `/api/games` | Ein neues Spiel erstellen |
| `GET` | `/api/games/{id}` | Ein bestimmtes Spiel anhand seiner ID abrufen |
| `PUT` | `/api/games/{id}` | Ein bestehendes Spiel anhand seiner ID aktualisieren |
| `DELETE` | `/api/games/{id}` | Ein Spiel anhand seiner ID löschen |
| `GET` | `/api/games/search` | Spiele anhand des Titels suchen (`?title=...`) |
| `GET` | `/api/steam/search` | Spiele über die Steam-Schnittstelle suchen (`?term=...`) |
| `GET` | `/api/steam/game/{appId}` | Spieldetails von Steam anhand der `appId` abrufen |
