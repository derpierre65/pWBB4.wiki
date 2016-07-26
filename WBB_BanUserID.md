##### Beschreibung
`WBB_BanUserID` sperrt einen Benutzer über die Benutzer ID.

##### Aktions ID

`pWBB4_ACTION_WBBBANUSERID` oder `8`.

##### Parameter

`WBB_BanUserID(UserID, Reason[] = "", BanTime = 0, playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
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
WBB_BanUserID(1, "33", 7, playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBBANUSERID )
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