##### Beschreibung
`WBB_EnableUserID` aktiviert einen Benutzer über die Benutzer ID.

##### Aktions ID

`pWBB4_ACTION_WBBENABLEUSERID` oder `12`.

##### Parameter

`WBB_EnableUserID(UserID, playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Der Benutzer wurde aktiviert.
|-1|null|Der Benutzer existiert nicht.
|-2|null|Es ist ein Fehler aufgetreten.

##### Beispiel

```pwn
WBB_EnableUserID("derpierre65", playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBBENABLEUSERID )
	{
	    if ( status == 1 )
	    {
		    printf("Aktiviert!");
	    }
	    else
		{
		    printf("Upps: %d!", status);
	    }
	}
	return 1;
}
```