Diese Include basiert auf einen HTTP Request.
Für diese Include Datei wird `sscanf` benötigt.
Alle Funktionen sind hier im Wiki aufgelistet, dokumentiert und haben Beispiele.


Die Include unterstützt außerdem einige PHP Funktionen, eine WBB4 Installation wird für diesen Funktionsbereich nicht benötigt.

##### Callback Funktionen

[[pWBB4_Callback]]

##### Andere Funktionen

[[pWBB4_CheckUpdate]]<br />

##### PHP Funktionen

[[PHP_Hash]]<br />
[[PHP_CheckEmail]]

##### WBB4 Funktionen
[[WBB_AddUser]]<br />
[[WBB_CheckPassword]]<br />
[[WBB_AddToGroups]]<br />
[[WBB_RemoveFromGroups]]<br />
[[WBB_BanUsername]]<br />
[[WBB_BanUserID]]<br />
[[WBB_UnbanUsername]]<br />
[[WBB_UnbanUserID]]<br />
[[WBB_EnableUsername]]<br />
[[WBB_EnableUserID]]<br />
[[WBB_AddPost]] (Funktion für WSF 5: [[WBB_AddPost (WSF)]])<br />
[[WBB_AddPostUserID]] (Funktion für WSF 5: [[WBB_AddPostUserID (WSF)]])<br />
[[WBB_DisableUsername]]<br />
[[WBB_DisableUserID]]<br />
[[WBB_GetUserID]]<br />
[[WBB_IsBannedUserID]]<br />
[[WBB_IsBannedUsername]]

##### Rückgabe Werte für alle Funktionen

Es gibt Rückgabe Werte die für alle Funktionen existieren, einige davon können nur auftreten wenn die Include Datei geändert wird.

|Status|Response|Beschreibung
|---|---|---|
|400|null|Der HTTP Request ist ungültig oder Parameter fehlen.
|403|null|Der Security Key oder die Remote Adresse ist ungültig.
|406|null|Die Aktion wird nicht akzeptiert.