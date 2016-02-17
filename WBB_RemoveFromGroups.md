##### Beschreibung:
`WBB_RemoveFromGroups` Entfernt einen Benutzer aus einer oder mehreren WBB4 Gruppen.

##### Parameter:

`WBB_RemoveFromGroups(UserID, GroupIDs[], playerid = -1, index = 0, callback[] = "WBB_RemoveFromGroupsCallback")`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
|GroupIDs[]|ID einer oder mehreren Gruppen aus die der Benutzer entfernt werden soll (ID,ID,ID oder ID).
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Die Funktion die aufgerufen werden soll.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index 1|Der Benutzer wurde erfolgreich aus einer oder mehreren Gruppen entfernt.
|Index -1|Parameter fehlen oder sind nicht gültig.
|Index -4|Es ist ein Fehler aufgetreten und der Benutzer konnte nicht aus einer oder mehreren Gruppen entfernt werden.
|Index -10|Der Benutzer mit der ID existiert nicht oder die ID ist ungültig.

```pwn
WBB_AddToGroups(1, "1,2,3", playerid, 1);
WBB_AddToGroups(1, "1", playerid, 2);

forward WBB_AddToGroupsCallback(playerid, response, data[]);
public WBB_AddToGroupsCallback(playerid, response, data[])
{
	if ( response == 200 )
	{
		new index, status;
		if ( !sscanf(data, "dd", index, status) )
		{
			if ( status == 1 )
			{
				if ( index == 1 )
				{
					print("Der Benutzer wurde aus den Gruppen 1, 2 und 3 entfernt");
				}
				else
				{
					print("Der Benutzer wurde aus der Gruppe 1 entfernt.");
				}
			}
		}
	}
}
```

### Verwandte Funktionen

[[WBB_AddToGroups]]: Fügt einen Benutzer einer oder mehreren WBB4 Gruppen hinzu.