Die Backend-Dokumentation ist in die Bereiche Nutzer-Management und Kommentar-Management unterteilt.  

Im Nutzermanagement werden alle Anfragen bezüglich Login und Registrierung spezifiziert. Das Kommentar-Management behandelt alle Anfragen bezüglich der Kommentare.

## Auth-Management

### Der User-Typ

```
{ 
  userId: String,
  favorites: List<String>,
  name: String,
  passwordHash: String,
  visits: Visits,
}
```
Das "favorites"-Property enthält eine Liste mit den Pfaden der als Favoriten markierten Seiten. 

### Der Visits-Typ

```
{ 
  geschichte: Int,
  arten: Int,
  loesen: Int,
}
```
In jedem Property sind die Anzahl der Aufrufe der jeweiligen Seite gespeichert. 

### Registrierung

Pfad:  ``/auth/register``  
Http-Method: `POST`  
Request data:
```
{ 
  name: String,
  passwordHash: String,
}
```

Response data: 
```
{ 
  sessionId: String,
}
```

Possible Errors: `409 Conflict`: Es existiert **bereits ein Nutzer** mit dem angegebenen Nutzernamen.  


### Login

Pfad:  ``/auth/login``  
Http-Method: `POST`  
Request data:
```
{ 
  name: String,
  passwordHash: String,
}
```

Response data:  
```
{ 
  sessionId: String,
}
```
Possible Errors: `404 Not found`: Es kann für die angegebenen Daten **kein Nutzer** gefunden werden.  

### Logout
Pfad:  ``/auth/logout``  
Http-Method: `DELETE`  
Request data: keine  
Response data: keine  

## Nutzer-Management

### Inhalt als Favorit markieren

Pfad: `/user/favorite`  
Http-Method: `PUT`  
Request data:
```
{ 
  content: String,
}
```
Response data: keine  
Possible Errors: `401 Unauthorized`: Es kann **kein angemeldeter Nutzer** gefunden werden.  

### Inhalt entfavorisieren

Pfad: `/user/favorite`  
Http-Method: `DELETE`  
Request data:
```
{ 
  content: String,
}
```
Response data: keine  
Possible Errors: `401 Unauthorized`: Es kann **kein angemeldeter Nutzer** gefunden werden.  

### Favoriten abrufen
Pfad: `/user/favorite`  
Http-Method: `GET`  

Request data: keine  
Response data:
```
{ 
  favorites: List<String>,
}
```
Possible Errors: `401 Unauthorized`: Es kann **kein angemeldeter Nutzer** gefunden werden.  

### Seitenbesuch registrieren
Pfad: `/user/most-visited`  
Http-Method: `POST`  
Request data:
```
{ 
  content: String,
}
```
Response data: keine  
Possible Errors: `401 Unauthorized`: Es kann **kein angemeldeter Nutzer** gefunden werden.  

### Meist besuchte Seite abrufen
Pfad: `/user/most-visited`  
Http-Method: `GET`  

Response data:
```
{ 
  content: String,
}
```
Possible Errors: `401 Unauthorized`: Es kann **kein angemeldeter Nutzer** gefunden werden.  
Possible Errors: `404 Not found`: Es kann für die angegebenen Daten **keine meistbesuchte Seite** gefunden werden.  

## Kommentar-Management

### Der Comment-Typ

```
{ 
  commentId: String,
  userId: String,
  username: String,
  text: String,
  creationDate: Date,
  origin: String,
}
```


### Kommentarerstellung

Pfad:  `/comment`  
Http-Method: `POST`  
Request data:
```
{ 
  text: String,
  origin: String,
}
```

Response data: keine  


### Kommentare abrufen

Pfad:  `/comment:origin`  
Http-Method: `GET`  

Request data: keine  
Response data:
```
{ 
  comments: List<Comment>,
}
```
Possible Errors: `404 Not found`: Es können für die angegebene Seite **keine Kommentare** gefunden werden.  
