<table><tbody><tr><td valign="middle" align="center">
<p> </p><strong>Wichtiger Hinweis</strong><p> </p>
</td><td align="center"><p> </p>
Diese Funktion wurde in <strong>pWBB4 0.4</strong> hinzugefügt und funktioniert in früheren Versionen nicht.
<p> </p></td></tr></tbody></table>

##### Beschreibung
`pWBB4_CheckUpdate` überprüft ob ein API Update vorhanden ist.

##### Aktions ID

`pWBB4_ACTION_CHECKUPDATE` oder `19`.

##### Parameter

`pWBB4_CheckUpdate()`

Diese Funktion hat keine Parameter.

##### Rückgabe:

|Status|Response|Beschreibung
|---|---|---|
|1|Neue Version|Es ist ein Update vorhanden.
|0|null|Es ist kein Update vorhanden.

##### Beispiel

```pwn
pWBB4_CheckUpdate();

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
        if ( action == pWBB4_ACTION_CHECKUPDATE )
        {
            if ( status == 1 )
			{
				printf("Es ist ein Update von pWBB4 auf Version %s verfügbar, bitte erst aktualisieren.", response);
			}
			else
			{
				print("Alles gut pWBB4 hat kein neues Update.");
			}
        }
        return 1;
}
```