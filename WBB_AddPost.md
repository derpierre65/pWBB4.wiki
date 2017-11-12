<table><tbody><tr><td valign="middle" align="center">
<p> </p><strong>Wichtiger Hinweis</strong><p> </p>
</td><td align="center"><p> </p>
Diese Funktion wurde in <strong>pWBB4 0.3</strong> hinzugefügt und funktioniert in früheren Versionen nicht.<br />
Diese Funktion wurde in <strong>pWBB4 0.5</strong> für WSF Nutzer verändert: [[WBB_AddPost (WSF)]].
<p> </p></td></tr></tbody></table>

##### Beschreibung
`WBB_AddPost` erstellt ein Beitrag in einem Thread.

##### Aktions ID

`pWBB4_ACTION_WBBADDPOST` oder `15`.

##### Parameter

`WBB_AddPost(Username[], ThreadID, Subject[], Message[], enableBBCodes = 1, enableHtml = 0, enableSmilies = 1, showSignature = 1, isDisabled = 0, isGuest = 0, playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|Username[]|Benutzername vom WBB4 Benutzer.
|ThreadID|ID vom Thread in dem der Beitrag erstellt werden soll.
|Subject[]|Titel vom Post.
|Message[]|Inhalt vom Post.
|enableBBCodes|(optional) Aktiviert BBCodes im Beitrag.
|enableHtml|(optional) Aktiviert HTML im Beitrag.
|enableSmilies|(optional) Aktiviert Smilies im Beitrag.
|showSignature|(optional) Aktiviert die Signatur vom Beitragsersteller.
|isDisabled|(optional) Wenn 1 muss der Beitrag durch die Moderation erst freigeschaltet werden.
|isGuest|(optional) Wenn der Benutzername kein registrierter Benutzername ist wird der Beitrag als Gast erstellt, ansonsten wird eine Fehlermeldung zurückgegeben.
|playerid|(optional) Die Spielerid wird dem Funktionsaufruf mitgegeben.
|index|(optional) Der Index wird dem Funktionsaufruf mitgegeben.

##### Rückgabe:

|Status|Response|Beschreibung
|---|---|---|
|1|postID|Die PostID vom neuen Post.
|-1|Username[]|Der Benutzer existiert nicht.
|-2|null|Das Thema existiert nicht.
|-3|1, 2, 3|Das Thema ist geschlossen (1), gelöscht (2) oder deaktiviert (3).
|-4|null|Der Text ist leer.
|-5|null|Der Text enthält zensierte Wörter.
|-6|null|Der Text ist zu lang.
|-7|null|Der Text ist zu kurz.
|-8|null|Der Text enthält zu wenig Wörter.

##### Beispiel

```pwn
WBB_AddPost("derpierre65", 1337, "pWBB4", "Dieser Beitrag wurde von [b]pWBB4[/b] erstellt. :)", 1, 0, 1, 1, 0, 0, playerid, 1);

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
        if ( action == pWBB4_ACTION_WBBADDPOST )
        {
            if ( status == 1 )
			{
			        printf("Der Post wurde erfolgreich erstellt! PostID = %d", strval(response));
            }
			else if ( status == -1 )
			{
					printf("Der Benutzername '%s' ist ungültig.", response);
			}
			else if ( status == -2 )
			{
					print("Das Thema existiert nicht.");
			}
			else if ( status == -3 )
			{
					new responseID = strval(response);
					if ( responseID == 1)
					{
						print("Das Thema wurde geschlossen.");
					}
					else if ( responseID == 2 )
					{
						print("Das Thema wurde gelöscht.");
					}
					else
					{
						print("Das Thema wurde deaktiviert.");
					}
			}
			else if ( status == -4 ) {
					print("Der Text ist leer.");
			}
			else if ( status == -5 ) {
					print("Der Text enthält zensierte Wörter.");
			}
			else if ( status == -6 ) {
					print("Der Text ist zu lang");
			}
			else if ( status == -7 ) {
					print("Der Text ist zu kurz");
			}
			else if ( status == -7 ) {
					print("Der Text enthält zu wenig Wörter");
			}
        }
        return 1;
}
```