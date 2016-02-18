##### Beschreibung:
`WBB_BanUserID` sperrt einen Benutzer über die Benutzer ID.

##### Parameter:

`WBB_BanUserID(UserID, Reason[] = "", BanTime = 0, playerid = -1, index = 0, callback[] = "WBB_BanUserIDCallback")`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom Benutzer der gesperrt werden soll.
|Reason[]|Der Grund der Sperrung.
|BanTime|Die Zeit der Sperrung in Sekunden.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Die Funktion die aufgerufen werden soll.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index 1|Der Benutzer wurde erfolgreich gesperrt.
|Index -1|Parameter fehlen oder sind nicht gültig.
|Index -4|Es ist ein Fehler aufgetreten und der Benutzer konnte nicht gesperrt werden.
|Index -10|Ein Benutzer mit der ID existiert nicht oder die ID ist ungültig.

```pwn
WBB_BanUserID(1, "1337", 1337, playerid, 1);

forward WBB_BanUserIDCallback(playerid, response, data[]);
public WBB_BanUserIDCallback(playerid, response, data[])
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
					SendClientMessage(playerid, -1, "Du wurdest gesperrt.");
					Kick(playerid);
				}
			}
		}
	}
}
```

### Verwandte Funktionen

[[WBB_BanUsername]]: Sperrt einen Benutzer über den Benutzernamen.<br />
[[WBB_UnBanUserID]]: Entsperrt einen Benutzer über die Benutzer ID.<br />
[[WBB_UnBanUsername]]: Entsperrt einen Benutzer über den Benutzernamen.