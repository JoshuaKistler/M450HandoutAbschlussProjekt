# Testbericht GamesLibrary Backend

**Datum:** 08.12.2026 von Leon. Der Stand ist der Commit 9620bcd.

## Umfang

Geprüft wurden die REST Schnittstelle des `GameController` mit `@WebMvcTest` und MockMvc auch die bestehenden Tests des `backend`-Moduls. Nicht geprüft wurden vorallem weitere Controller endpunkte wie `SteamController` und auch das Frontend.

## Ergebnis je Testfall

| ID | Testfall | Erwartet | Ergebnis |
| :--- | :--- | :--- | :--- |
| T1 | `GameControllerTest`: Liste (`GET /api/games`) | HTTP 200, 2 Einträge, erster Titel `Portal` | bestanden |
| T2 | `GameControllerTest`: Suche (`GET /api/games/search?title=portal`) | HTTP 200, Titel `Portal` | bestanden |
| T3 | `GameControllerTest`: Unbekannte ID (`GET /api/games/99`) | HTTP 404, Feld `message` passt | bestanden |
| T4 | `GameApiIntegrationTest`: `getAllGames` | HTTP 200, Liste nicht leer | bestanden |
| T5 | `GameApiIntegrationTest`: Suche exakter Treffer | HTTP 200, genau 1 Spiel | bestanden |
| T6 | `GameApiIntegrationTest`: Suche ohne Treffer | HTTP 200, leere Liste | bestanden |
| T7 | `GameApiIntegrationTest`: ID `999999` | HTTP 404 | bestanden |
| T8 | `BackendApplicationTests`: `contextLoads` | Kontext startet | bestanden |
| T9 | `TitleNormalizerTest`: `trimsSurroundingSpaces` | `" Zelda "` wird zu `"Zelda"` | bestanden |
| T10 | `TitleNormalizerTest`: `collapsesMultipleSpaces` | `"Super Mario Kart"` | bestanden |
| T11 | `TitleNormalizerTest`: `capitalizesFirstLetter` | `"Zelda"` | bestanden |
| T12 | `TitleNormalizerTest`: `rejectsNullEmptyOrBlank` (`null`) | `IllegalArgumentException` | bestanden |
| T13 | `TitleNormalizerTest`: `rejectsNullEmptyOrBlank` (`""`) | `IllegalArgumentException` | bestanden |
| T14 | `TitleNormalizerTest`: `rejectsNullEmptyOrBlank` (`" "`) | `IllegalArgumentException` | bestanden |
| T15 | `GameBadgesTest`: `releasedLastWeek` | neu | bestanden |
| T16 | `GameBadgesTest`: `releasedLastYear` | nicht neu | bestanden |

## Offene Defekte

| ID | Beschreibung | Schweregrad | Komponente |
| :--- | :--- | :--- | :--- |
| DEF-01 | der einzige Defekt den wir gefunden haben ist eine geringe Testabdeckung im Controller-Bereich, weil viele Codepfade noch ungetestet. | niedrig | `controller` (`SteamController` / `GameController`) |

## Kennzahlen

* **Testabdeckung (JaCoCo Total):** 43 % (178 von 411 Instructions ausgeführt, 233 verfehlt; `GameController`: 26 %, `SteamController`: 6 %, `service`: 56 %, `config`: 59 %)
* **Durchlaufquote:** 16 / 16 = 100 % *(16 durchgeführt von 16 geplant; 0 Skipped)*
* **Erfolgsquote:** 16 / 16 = 100 % *(16 bestanden von 16 durchgeführt; 0 Failures, 0 Errors)*
* **Fehlerdichte:** Keine Fehler also 0

## Empfehlung

**Freigeben**: Meiner Meinung nach kann man diser Stand so wie er ist freigeben. Denn bei 100 % Erfolgsquote (16/16 bestandene Tests) und grüner GitHub-Actions-Pipeline denke ich ist es logisch das es freigegeben werden kann, da der einzige erfasste Defekt (`DEF-01`, niedrige Testabdeckung mit 43 % Total) nur einen niedrigen Schweregrad hat und keine roten Tests vorliegen.