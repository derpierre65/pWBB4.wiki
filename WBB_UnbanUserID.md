##### Beschreibung
`WBB_UnbanUserID` entsperrt einen Benutzer über die Benutzer ID.

##### Aktions ID

`pWBB4_ACTION_WBBUNBANUSERID` oder `10`.

##### Parameter

`WBB_UnbanUserID(UserID, playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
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
WBB_UnbanUserID(1337, playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBUNBANUSERID )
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