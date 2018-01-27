##### Beschreibung
`WBB_AddToGroups` fügt einen Benutzer einer oder mehreren WBB4 Gruppen hinzu.

##### Aktions ID

`pWBB4_ACTION_WBBADDTOGROUPS` oder `5`.

##### Parameter

`WBB_AddToGroups(UserID, GroupIDs[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
|GroupIDs[]|ID einer oder mehreren Gruppen die der Benutzer erhalten soll (mit Komma getrennt).
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Der Benutzer wurde zu den Gruppen hinzugefügt.
|-1|null|Ein Benutzer mit dieser UserID existiert nicht.
|-2|null|Der Benutzer ist bereits in allen angegebenen Gruppen.
|-3|null|Es ist ein Fehler vom WCF aufgetreten.

##### Beispiel

```pwn
WBB_AddToGroups(1, "1,2,3", playerid, 1);
WBB_AddToGroups(1, "1", playerid, 2);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBADDTOGROUPS )
	{
	    if ( status == 1 )
	    {
	        print("Gruppen erhalten!");
	    }
	    else
	    {
	        print("Leider ist ein Fehler aufgetreten :(");
	    }
	}
	return 1;
}
```