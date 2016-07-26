##### Beschreibung
`PHP_CheckEmail` überprüft ob die E-Mail Adresse gültig ist.

##### Parameter

`PHP_CheckEmail(Email[], playerid = -1, index = 0)`

|Parameter|Beschreibung
|-------------|:--
|Email[]|Die E-Mail Adresse die überprüft werden soll.

##### Rückgabe

|Status|Response|Beschreibung
|---|---|---|
|1|E-Mail Adresse|Adresse ist gültig.
|0|E-Mail Adresse|Adresse ist ungültig.

```pwn
PHP_CheckEmail("hallo@test.de");
PHP_CheckEmail("hallo");

forward pWBB4_Callback(action, index, playerid, status, response[]);
public pWBB4_Callback(action, index, playerid, status, response[]) {
        if ( action == pWBB4_ACTION_PHPCHECKEMAIL )
        {
                if ( status == 1 )
                {
                        printf("Email %s ist gültig :)", response);
                }
                else
                {
                        printf("Email %s ist ungültig :(", response);
                }
        }
        return 1;
}
```

### Verwandte Funktionen

[[PHP_Hash]]: Führt den PHP Befehl [hash](http://php.net/manual/de/function.hash.php) aus.