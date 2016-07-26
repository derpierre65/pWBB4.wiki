##### Beschreibung
`WBB_DisableUserID` deaktiviert einen Benutzer über die Benutzer ID.

##### Aktions ID

`pWBB4_ACTION_WBBDISABLEUSERID` oder `14`.

##### Parameter

`WBB_DisableUserID(UserID, playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Der Benutzer wurde deaktiviert.
|-1|null|Der Benutzer existiert nicht.
|-2|null|Es ist ein Fehler aufgetreten.

##### Beispiel

```pwn
WBB_DisableUserID(1337, playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBBDISABLEUSERID )
	{
	    if ( status == 1 )
	    {
		    printf("Deaktiviert!");
	    }
	    else
		{
		    printf("Upps: %d!", status);
	    }
	}
	return 1;
}
```