##### Beschreibung
`WBB_CheckPassword` überprüft ob das Passwort von einem Benutzer richtig ist.

##### Aktions ID

`pWBB4_ACTION_WBBCHECKPASSWORD` oder `4`.

##### Parameter

`WBB_CheckPassword(UserID, Password[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|UserID|ID vom WBB4 Benutzer.
|Password[]|Das Passwort welches überprüft werden soll.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---
|1|null|Die Aktion wurde erfolgreich ausgeführt.
|-1|null|Ein Benutzer mit dieser UserID existiert nicht.
|-2|null|Das Passwort ist falsch.

##### Beispiel

```pwn
WBB_CheckPassword(1, "1337", playerid, 2);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
	if ( action == pWBB4_ACTION_CHECKPASSWORD )
    {
		if ( status == 1 )
		{
		    print("Das Passwort ist richtig!");
		}
		else if ( status == -1 )
		{
		    print("Benutzer mit dieser UserID existiert nicht :(");
		}
		else if ( status == -2 )
		{
		    print("Das Passwort ist falsch!");
		}
    }
    return 1;
}
```