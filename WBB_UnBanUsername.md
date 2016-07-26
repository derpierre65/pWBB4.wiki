##### Beschreibung
`WBB_UnbanUsername` entsperrt einen Benutzer über die Benutzer ID.

##### Aktions ID

`pWBB4_ACTION_WBBUNBANUSERNAME` oder `9`.

##### Parameter

`WBB_UnbanUsername(Username[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Name des WBB4 Benutzers.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Der Benutzer wurde entsperrt.
|-1|null|Der Benutzer existiert nicht.
|-2|null|Es ist ein Fehler aufgetreten.

##### Beispiel

```pwn
WBB_UnbanUsername(1337, playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBUNBANUSERNAME )
	{
	    if ( status == 1 )
	    {
		    print("Unbanned!");
	    }
	    else
		{
		    printf("Upps: %d!", status);
	    }
	}
	return 1;
}
```