##### Beschreibung:
`WBB_EnableSignatureUsername` aktiviert die Signatur eines Benutzers über den Benutzernamen.

##### Parameter:

`WBB_EnableSignatureUsername(Username[], playerid = -1, index = 0, callback[] = "WBB_EnableSignatureUsernameCallback")`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Benutzername vom Benutzer von dem die Signatur aktiviert werden soll.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Die Funktion die aufgerufen werden soll.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index 1|Die Signatur vom Benutzer wurde aktiviert.
|Index -1|Parameter fehlen oder sind nicht gültig.
|Index -4|Es ist ein Fehler aufgetreten und die Signatur konnte nicht aktiviert werden.
|Index -10|Ein Benutzer mit dem Namen existiert nicht.

```pwn
WBB_EnableSignatureUsername("derpierre65", playerid, 1);

forward WBB_EnableSignatureUsernameCallback(playerid, response, data[]);
public WBB_EnableSignatureUsernameCallback(playerid, response, data[])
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
					SendClientMessage(playerid, -1, "Signatur wurde aktiviert.");
				}
			}
		}
	}
}
```

### Verwandte Funktionen

[[WBB_EnableUserID]]: Aktiviert ein Benutzer über die Benutzer ID.<br />
[[WBB_EnableUsername]]: Aktiviert ein Benutzer über den Benutzernamen.<br />
[[WBB_EnableSignatureUserID]]: Aktiviert die Signatur eines Benutzers über die Benutzer ID.<br />
[[WBB_EnableAvatarUsername]]: Aktiviert den Avatar eines Benutzers über den Benutzernamen.<br />
[[WBB_EnableAvatarUserID]]: Aktiviert den Avatar eines Benutzers über die Benutzer ID.<br />
[[WBB_DisableUsername]]: Deaktiviert ein Benutzer über die Benutzer ID.<br />
[[WBB_DisableUserID]]: Deaktiviert ein Benutzer über den Benutzernamen.<br />
[[WBB_DisableSignatureUsername]]: Deaktiviert die Signatur eines Benutzers über den Benutzernamen.<br />
[[WBB_DisableSignatureUserID]]: Deaktiviert die Signatur eines Benutzers über die Benutzer ID.<br />
[[WBB_DisableAvatarUsername]]: Deaktiviert den Avatar eines Benutzers über den Benutzernamen.<br />
[[WBB_DisableAvatarUserID]]: Deaktiviert den Avatar eines Benutzers über die Benutzer ID.