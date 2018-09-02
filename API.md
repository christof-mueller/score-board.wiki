# Nachrichten-Format
Jede Nachricht wird als JSON-Objekt codiert.
{ typ: "<TYP>",
  parameter: [ {<parameter-name>: "<parameter-value>"}]
}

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
## UNDO
Letzte Eingabe wird rückgängig gemacht.
## TIMEOUT
Ein Spieler nimmt ein Timeout. Sofern Timeout möglich, startet die Timeout-Uhr.
* player (ENUM: PLAYER_A, PLAYER_B)
Antwort: HTTP-200 oder 400 (Bad Request)
Body: -

## NEW_TEAM_GAME
Spielstandsanzeige wird auf 0:0 gestellt und der Team-Spielstandsanzeige-Modus wird aktiviert.
Antwort: HTTP-200 oder 400 (Bad Request)
Body: -

## GAME
Ein Team hat einen Punkt erzielt.
Parameter:
* team (ENUM: TEAM_A, TEAM_B)
Antwort: HTTP-200 oder 400 (Bad Request)
Body: -

## GET_STATUS
Die Tafel meldet den aktuellen Status (Punkte, Sätze, Aufschlag, Timeouts, etc.) als Antwort.
Antwort: HTTP-200 oder 400 (Bad Request)
Body: Status

## Response: STATUS
{ mode: ""  (GAME oder TEAM_GAME)  
..
}