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
  userId: String,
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
  userId: String,
}
```

## Kommentar-Management

### Kommentarerstellung

Pfad:  ``/comment``  
Http-Method: `POST`  
Request data:
```
{ 
  comment: String,
  origin: String,
  userId: String,
}
```

Response data: no response


### Kommentare abrufen

Pfad:  ``/comment``  
Http-Method: `GET`  
Request data:
```
{ 
  origin: String,
}
```

Response data:
```
{ 
  comments: comment[],
}
```