##### Beschreibung
`PHP_Hash` führt den PHP Befehl [hash](http://php.net/manual/de/function.hash.php) aus.

##### Parameter

`PHP_Hash(String[], Algo[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|String[]|Der Text der gehasht werden soll.
|Algo[]|Name des gewählten Hash-Algorithmus (z.B. "md5", "sha256", "haval160,4", usw...).

##### Rückgabe

|Status|Beschreibung
|-------------|:--
|1|Erfolgreich (response ist der hash).
|-1|Ungültiger Algorithmus.

```pwn
PHP_Hash("1337", "sha256");

forward pWBB4_Callback(action, index, status, response[]);
public pWBB4_Callback(action, index, status, response[]) {
	if ( action == pWBB4_ACTION_PHPHASH )
	{
	    if ( status == 200 )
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