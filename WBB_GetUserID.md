<table><tbody><tr><td valign="middle" align="center">
<p> </p><strong>Wichtiger Hinweis</strong><p> </p>
</td><td align="center"><p> </p>
Diese Funktion wurde in <strong>pWBB4 0.2</strong> hinzugefügt und funktioniert in früheren Versionen nicht.
<p> </p></td></tr></tbody></table>

##### Beschreibung
`WBB_GetUserID` gibt die Benutzer ID von einem WBB4 Benutzernamen zurück.

##### Aktions ID

`pWBB4_ACTION_GETUSERID` oder `17`.

##### Parameter

`WBB_GetUserID(Username[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Benutzername vom WBB4 Benutzer.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe:

|Status|Response|Beschreibung
|---|---|---|
|1|Benutzer ID|Die Benutzer ID vom Benutzer.
|-1|Username[]|Der Benutzername ist nicht vergeben.

##### Beispiel

```pwn
WBB_GetUserID("derpierre65", playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
        if ( action == pWBB4_ACTION_WBBGETUSERID )
        {
            if ( status == 1 )
			{
			        printf("Die Benutzer ID lautet: %d", strval(response));
            }
			else
			{
					printf("Der Benutzername '%s' ist ungültig.", response);
			}
        }
        return 1;
}
```