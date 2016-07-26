##### Beschreibung
`WBB_EnableUsername` aktiviert einen Benutzer über den Benutzernamen.

##### Aktions ID

`pWBB4_ACTION_WBBENABLEUSERNAME` oder `11`.

##### Parameter

`WBB_EnableUsername(Username[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Name des WBB4 Benutzers.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Der Benutzer wurde aktiviert.
|-1|null|Der Benutzer existiert nicht.
|-2|null|Es ist ein Fehler aufgetreten.

##### Beispiel

```pwn
WBB_EnableUsername("derpierre65", playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBBENABLEUSERNAME )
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