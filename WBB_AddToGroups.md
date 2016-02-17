##### Beschreibung:
`WBB_AddToGroups` fügt einen Benutzer einer oder mehreren WBB4 Gruppen hinzu.

##### Parameter:

`WBB_AddToGroups(UserID, GroupIDs[], playerid = -1, index = 0, callback[] = "WBB_AddToGroupsCallback")`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
|GroupIDs[]|ID einer Gruppe oder mehreren Gruppen die der Benutzer erhalten soll (ID,ID,ID oder ID).
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Die Funktion die aufgerufen werden soll.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index 1|Der Benutzer wurde erfolgreich zur Gruppe oder den Gruppen hinzugefügt.
|Index -1|Parameter fehlen oder sind nicht gültig.
|Index -4|Es ist ein Fehler aufgetreten und der Benutzer konnte nicht zur Gruppe oder den Gruppen hinzugefügt werden.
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
					print("Der Benutzer wurde den Gruppen 1, 2 und 3 hinzugefügt");
				}
				else
				{
					print("Der Benutzer wurde zur Gruppe 1 hinzugefügt.");
				}
			}
		}
	}
}
```

### Verwandte Funktionen

[[WBB_RemoveFromGroups]]: Entfernt einen Benutzer von einer oder mehreren WBB4 Gruppen.