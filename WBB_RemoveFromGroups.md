##### Beschreibung
`WBB_RemoveFromGroups` entfernt einen Benutzer aus einer oder mehreren WBB4 Gruppen.

##### Aktions ID

`pWBB4_ACTION_WBBREMOVEFROMGROUPS` oder `6`.

##### Parameter

`WBB_RemoveFromGroups(UserID, GroupIDs[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
|GroupIDs[]|ID einer oder mehreren Gruppen aus die der Benutzer entfernt werden soll (mit Komma getrennt).
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Der Benutzer wurde aus den Gruppen entfernt.
|-1|null|Ein Benutzer mit dieser UserID existiert nicht.
|-2|null|Der Benutzer befindet sich nicht mehr in den angegebenen Gruppen.
|-3|null|Es ist ein Fehler vom WCF aufgetreten.

##### Beispiel

```pwn
WBB_RemoveFromGroups(1, "1,2,3", playerid, 1);
WBB_RemoveFromGroups(1, "1", playerid, 2);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBREMOVEFROMGROUPS )
	{
	    if ( status == 1 )
	    {
	        print("Gruppen entfernt!");
	    }
	    else
	    {
	        print("Leider ist ein Fehler aufgetreten :(");
	    }
	}
	return 1;
}
```