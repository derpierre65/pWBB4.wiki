##### Beschreibung
`PHP_Hash` führt den PHP Befehl [hash](http://php.net/manual/de/function.hash.php) aus.

##### Parameter

`PHP_Hash(String[], Algo[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|String[]|Der Text der gehasht werden soll.
|Algo[]|Name des gewählten Hash-Algorithmus (z.B. "md5", "sha256", "haval160,4", usw...).

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---|
|1|Hash|Der Hash vom String.
|0|null|Der Algorithmus ist ungültig.

```pwn
PHP_Hash("1337", "sha256");

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[])
{
	if ( action == pWBB4_ACTION_PHPHASH )
	{
		if ( status == 1 )
		{
			printf("Der Hash für 'derpierre65' ist: %s", response);
		}
		else
		{
			printf("Leider wurde ein falscher Algorithmus verwendet :(");
		}
	}
	return 1;
}
```

### Verwandte Funktionen

[[PHP_CheckEmail]]: Überprüft ob die E-Mail Adresse gültig ist.