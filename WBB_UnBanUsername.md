##### Beschreibung:
`WBB_UnBanUsername` entsperrt einen Benutzer über den Benutzernamen.

##### Parameter:

`WBB_UnBanUsername(Username[], playerid = -1, index = 0, callback[] = "WBB_UnBanUsernameCallback")`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Benutzername vom Benutzer der gesperrt werden soll.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Die Funktion die aufgerufen werden soll.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index 1|Der Benutzer wurde erfolgreich gesperrt.
|Index -1|Parameter fehlen oder sind nicht gültig.
|Index -4|Es ist ein Fehler aufgetreten und der Benutzer konnte nicht gesperrt werden
|Index -10|Ein Benutzer mit dem Namen existiert nicht.

```pwn
WBB_UnBanUsername("derpierre65", playerid, 1);

forward WBB_UnBanUsernameCallback(playerid, response, data[]);
public WBB_UnBanUsernameCallback(playerid, response, data[])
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

[[WBB_BanUserID]]: Sperrt einen Benutzer über die Benutzer ID.<br />
[[WBB_UnBanUserID]]: Entsperrt einen Benutzer über die Benutzer ID.<br />
[[WBB_BanUsername]]: Sperrt einen Benutzer über den Benutzernamen.