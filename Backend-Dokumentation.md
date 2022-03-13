Backend-Dokumentation

Die Backend-Dokumentation ist in die Bereiche Nutzer-Management und Kommentar-Management unterteilt. Im Nutzermanagement werden alle Anfragen bezüglich Login und Registrierung spezifiziert. Das Kommentar-Management behandelt alle Anfragen bezüglich der Kommentare.

## Nutzer-Management

### Registrierung

Pfad:  ``/register``  
Http-Method: `POST`  
Request data:
```
{ 
  email: String,
  name: String,
  password: String,
}
```

Response data: 
```
{ 
  sessionId: String,
}
```


### Anmeldung

Pfad:  ``/login``  
Http-Method: `POST`  
Request data:
```
{ 
  email: String,
  password: String,
}
```

Response data: 
```
{ 
  sessionId: String,
}
```

## Kommentar-Management
