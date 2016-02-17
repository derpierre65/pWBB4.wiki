##### Beschreibung:
`WBB_CheckPassword` überprüft ob das Passwort von einem Benutzer richtig ist.

##### Parameter:

`WBB_CheckPassword(UserID, Password[], playerid = -1, index = 0, callback[] = "WBB_CheckPasswordCallback")`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
|Password[]|Das Passwort welches überprüft werden soll.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Die Funktion die aufgerufen werden soll.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index 1|Die Passwörter stimmen überein.
|Index -1|Parameter fehlen oder sind nicht gültig.
|Index -10|Der Benutzer mit der ID existiert nicht oder die ID ist ungültig.

```pwn
WBB_CheckPassword(1, "1337", playerid, 2);

forward WBB_CheckPasswordCallback(playerid, response, data[]);
public WBB_CheckPasswordCallback(playerid, response, data[])
{
	if ( response == 200 )
	{
		new index, status;
		if ( !sscanf(data, "dd", index, status) )
		{
			if ( index == 2 )
			{
				if ( status == 1 )
				{
					SendClientMessage(playerid, -1, "Dein Passwort ist gültig.");
				}
				else
				{
					SendClientMessage(playerid, -1, "Dein Passwort ist falsch.");
				}
			}
		}
	}
}
```

### Verwandte Funktionen

[[WBB_AddUser]]: Erstellt ein neuen Benutzer im WBB4.