##### Beschreibung
`WBB_AddUser` fügt ein neuen WBB4 Benutzer hinzu.

##### Aktions ID

`pWBB4_ACTION_WBBADDUSER` oder `3`.

##### Parameter

`WBB_AddUser(Username[], Password[], Email[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Benutzername vom WBB4 Benutzer.
|Password[]|Passwort vom Benutzer.
|Email[]|E-Mail vom Benutzer.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe:

|Status|Response|Beschreibung
|---|---|---|
|1|UserID|Die UserID vom neuen User.
|-1|Username[]|Der Benutzername ist ungültig.
|-2|Username[]|Der Benutzername ist bereits vergeben.
|-3|Password[]|Das Passwort ist nicht sicher genug.
|-4|Email[]|Die E-Mail Adresse ist ungültig.
|-5|Email[]|Die E-Mail Adresse ist bereits vergeben.

##### Beispiel

```pwn
WBB_AddUser("derpierre65", "1337", "admin@derpierre65.de", playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
        if ( action == pWBB4_ACTION_WBBADDUSER )
        {
            if ( status == 1 )
			{
			        printf("Der User wurde erfolgreich erstellt! UserID = %d", strval(response));
            }
			else if ( status == -1 )
			{
					printf("Der Benutzername '%s' ist ungültig.", response);
			}
			else if ( status == -2 )
			{
					printf("Der Benutzername '%s' ist bereits vergeben.", response);
			}
			else if ( status == -3 )
			{
					printf("Das Passwort '%s' ist nicht sicher genug.", response);
			}
			else if ( status == -4 ) {
					printf("Die E-Mail Adresse '%s' ist ungültig.", response);
			}
			else if ( status == -5 ) {
					printf("Die E-Mail Adresse '%s' ist bereits vergeben.", response);
			}
        }
        return 1;
}
```