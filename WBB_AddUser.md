##### Beschreibung:
`WBB_AddUser` fügt ein neuen WBB4 Benutzer hinzu.

##### Parameter:

`WBB_AddUser(Username[], Password[], Email[], playerid = -1, index = 0, callback[] = "WBB_AddUserCallback")`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Benutzername vom WBB4 Benutzer.
|Password[]|Passwort vom Benutzer.
|Email[]|E-Mail vom Benutzer.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.
|callback[]|(optional) Die Funktion die aufgerufen werden soll.

##### Rückgabe:

|Rückgabe|Beschreibung
|-------------|:--
|Index UserID|Die Aktion wurde erfolgreich ausgeführt (hier wird die UserID mit gegeben).
|Index -1|Parameter fehlen oder sind nicht gültig.
|Index -2|Der Benutzername ist ungültig oder bereits vergeben.
|Index -5|Die E-Mail Adresse ist ungültig oder bereits vergeben.

```pwn
WBB_AddUser("derpierre65", "1337", "admin@derpierre65.de", playerid, 1);

forward WBB_AddUserCallback(playerid, response, data[]);
public WBB_AddUserCallback(playerid, response, data[])
{
	if ( response == 200 )
	{
		new index, status;
		if ( !sscanf(data, "dd", index, status) )
		{
			if ( status > 0 )
			{
				print("WBB Benutzer erfolgreich erstellt!");
				printf("UserID: %d", status);
				printf("Index: %d", index);
			}
			else
			{
				print("WBB_AddUser fehlgeschlagen!");
			}
		}
	}
}
```

### Verwandte Funktionen

[[WBB_CheckPassword]]: Überprüft das Passwort mit der ID von einem WBB4 Benutzer.