##### Beschreibung
`WBB_BanUsername` sperrt einen Benutzer über den Benutzernamen.

##### Aktions ID

`pWBB4_ACTION_WBBBANUSERNAME` oder `7`.

##### Parameter

`WBB_BanUsername(Username[], Reason[] = "", BanTime = 0, playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Name des WBB4 Benutzers.
|Reason[]|(optional) Der Grund der Sperrung.
|BanTime|(optional) Die Zeit der Sperrung in Sekunden.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Der Benutzer wurde gesperrt.
|-1|null|Der Benutzer existiert nicht.
|-2|null|Es ist ein Fehler aufgetreten.

##### Beispiel

```pwn
WBB_BanUsername("derpierre65", "1337", 1337, playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBBANUSERNAME )
	{
	    if ( status == 1 )
	    {
		    SendClientMessage(playerid, -1, "Banned!");
	        Kick(playerid);
	    }
	    else
		{
		    printf("Upps: %d!", status);
	    }
	}
	return 1;
}
```