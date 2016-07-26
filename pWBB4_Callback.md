##### Beschreibung
`pWBB4_Callback` ist der Grundcallback von pWBB4 und ist für alle Funktionen zuständig.
Dieser Callback Name darf nicht verändert werden.

##### Parameter

`pWBB4_Callback(action, index, playerid, status, response[])`

|Parameter|Beschreibung
|-------------|:--
|action|Die Aktions ID einer Funktion, jede Funktion hat eine einmalige ID.
|index|Der angegebene Index (Standard: -1).
|playerid|Die angegebene Playerid (Standard: -1).
|status|Der Status der von einer Funktion zurückkommt (siehe jeweilige Funktion).
|response[]|Zusätzliche Response Informationen (siehe jeweilige Funktion).

##### Beispiel

```pwn
forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
        // Verarbeitung der Funktionen
        return 1;
}
```