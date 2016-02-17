##### Beschreibung:
`WBB_AddUser` fügt ein neuen Benutzer zum WBB4 hinzu.

##### Parameter:

`WBB_AddUser(Username[], Password[], Email[], playerid = -1, index = 0, callback[] = "WBB_AddUserCallback")`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Benutzername vom Benutzer.
|Password[]|Passwort vom Benutzer.
|Email[]|E-Mail vom Benutzer.
|playerid|(optional) Spielerid der den Benutzer erstellt hat.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Der Callback der aufgerufen wird.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index 1 UserID|Der Benutzer wurde erfolgreich erstellt (hier wird die UserID mit gegeben).
|Index -1 0|Parameter fehlen oder sind nicht gültig.
|Index -2 0|Der Benutzername ist ungültig oder bereits vergeben.
|Index -5 0|Die E-Mail Adresse ist ungültig oder bereits vergeben.

```pwn
WBB_AddUser("derpierre65", "1337", "admin@derpierre65.de", playerid, 1);

forward WBB_AddUserCallback(playerid, response, data[]);
public WBB_AddUserCallback(playerid, response, data[])
{
	if ( response == 200 )
	{
		new index, status, userid;
		if ( !sscanf(data, "ddd", index, status, userid )
		{
			if ( status == 1 )
			{
				print("WBB User created!");
				printf("UserID: %d", userid);
				printf("Index: %d", index);
			}
			else
			{
				print("WBB_AddUser failed!");
			}
		}
	}
}
```

### Verwandte Funktionen

coming soon