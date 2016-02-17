##### Beschreibung:
`WBB_UnBanUserID` entsperrt einen Benutzer über die Benutzer ID.

##### Parameter:

`WBB_UnBanUserID(UserID, playerid = -1, index = 0, callback[] = "WBB_UnBanUserIDCallback")`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom Benutzer der entsperrt werden soll.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Die Funktion die aufgerufen werden soll.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index 1|Der Benutzer wurde erfolgreich gesperrt.
|Index -1|Parameter fehlen oder sind nicht gültig.
|Index -4|Es ist ein Fehler aufgetreten und der Benutzer konnte nicht entsperrt werden
|Index -10|Ein Benutzer mit der ID existiert nicht oder die ID ist ungültig.

```pwn
WBB_UnBanUserID(1, playerid, 1);

forward WBB_UnBanUserIDCallback(playerid, response, data[]);
public WBB_UnBanUserIDCallback(playerid, response, data[])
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
					SendClientMessage(playerid, -1, "Der Spieler wurde entsperrt.");
				}
			}
		}
	}
}
```

### Verwandte Funktionen

[[WBB_BanUsername]]: Sperrt einen Benutzer über den Benutzernamen.<br />
[[WBB_BanUserID]]: Sperrt einen Benutzer über die Benutzer ID.<br />
[[WBB_UnBanUsername]]: Entsperrt einen Benutzer über den Benutzernamen.