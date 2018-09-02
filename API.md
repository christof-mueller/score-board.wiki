# Nachrichten-Typen
## NEW_GAME
Spielstandsanzeige wird auf 0:0 gestellt und der Tisch-Spielstandsanzeige-Modus wird aktiviert.
Parameter:
* service (ENUM: PLAYER_A, PLAYER_B)
Antwort: OK oder NOT_OK
## POINT
Ein Spieler hat einen Punkt erzielt.
Parameter:
* player (ENUM: PLAYER_A, PLAYER_B)
Antwort: OK oder NOT_OK
## Undo (UNDO)
Letzte Eingabe wird rückgängig gemacht.
## Timeout (TIMEOUT)
Ein Spieler nimmt ein Timeout. Sofern Timeout möglich, startet die Timeout-Uhr.
* player (ENUM: PLAYER_A, PLAYER_B)
Antwort: OK oder NOT_OK

## NEW_TEAM_GAME
Spielstandsanzeige wird auf 0:0 gestellt und der Team-Spielstandsanzeige-Modus wird aktiviert.
Antwort: OK oder NOT_OK
## GAME
Ein Team hat einen Punkt erzielt.
Parameter:
* team (ENUM: TEAM_A, TEAM_B)
Antwort: OK oder NOT_OK

## STATUS
Die Tafel meldet den aktuellen Status (Punkte, Sätze, Aufschlag, Timeouts, etc.) als Antwort.
Antwort: Status-Objekt