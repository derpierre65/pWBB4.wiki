##### Beschreibung
`WBB_DisableUsername` deaktiviert einen Benutzer über den Benutzernamen.

##### Aktions ID

`pWBB4_ACTION_WBBDISABLEUSERNAME` oder `13`.

##### Parameter

`WBB_DisableUsername(Username[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Name des WBB4 Benutzers.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Der Benutzer wurde deaktiviert.
|-1|null|Der Benutzer existiert nicht.
|-2|null|Es ist ein Fehler aufgetreten.

##### Beispiel

```pwn
WBB_DisableUsername("derpierre65", playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBDISABLEUSERNAME )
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