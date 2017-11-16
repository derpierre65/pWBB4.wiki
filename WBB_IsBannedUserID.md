<table><tbody><tr><td valign="middle" align="center">
<p> </p><strong>Wichtiger Hinweis</strong><p> </p>
</td><td align="center"><p> </p>
Diese Funktion wurde in <strong>pWBB4 0.6</strong> hinzugefügt und funktioniert in früheren Versionen nicht.
<p> </p></td></tr></tbody></table>

##### Beschreibung
`WBB_IsBannedUserID` überprüft ob die angegebene UserID gebannt ist.

##### Aktions ID

`pWBB4_ACTION_WBBISBANNED` oder `20`.

##### Parameter

`WBB_IsBannedUserID(UserID, playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom Benutzer.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe:

|Status|Response|Beschreibung
|---|---|---|
|1|Bann Grund|Der Benutzer ist gebannt.
|-1|UserID|Der Benutzer existiert nicht.

##### Beispiel

```pwn
WBB_IsBannedUserID(1337, playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_WBBISBANNED )
	{
		if ( status == 1 )
		{
			printf("Der Nutzer ist gebannt, Grund: %s", response);
		}
		else if ( status == 0 )
		{
			printf("Benutzer ist nicht gebannt.");
		}
		else if ( status == -1 )
		{
			printf("Benutzer mit der ID '%s' nicht gefunden.", response);
		}
        }
	return 1;
}
```