Tutte le comunicazioni tra front end e back end sono effettuate in AJAX inviando richieste POST e ricevendo dal server messaggi in formato JSON.  
Le chiamate AJAX sono effettuate con la libreria Prototype.  

# Struttura messaggi JSON
In tutti i messaggi è presente:
- un errore per fornire il feedback sull'operazione eseguita.
- una lista di argomenti opzionali, relativi all'API richiamata, presenti solo se l'operazione ha avuto successo (quindi con errore NO_ERROR).

### Errori generici
- NO_ERROR
- DB_ERROR
- FAILED_ACTION
- UNKNOWN_ACTION
- MISSING_PARAMETER

### Errori API utenti
- NOT_LOGGEDIN
- ALREADY_LOGGEDIN
- WRONG_CREDENTIALS
- USER_ALREADY_EXISTS
- REGISTRATION_FAILED
- INVALID_USERNAME
- INVALID_PASSWORD

### Errori API file
- UPLOAD_FAILED
- INVALID_DIRECTORY
- FILE_NOT_FOUND

### Esempio di risposta JSON
Alla richiesta della API per ottenere la lista dei file caricati si riceverà una risposta simile a questa:
```json
{ 
    "error": "NO_ERROR",
    "files": [
        "2_3_31.jpg",
        "8i654XjMT.gif",
        "a.jpg",
        "db_user_books_copia.sqlite",
        "imgres.jpg",
        "imgres.png",
        "index.html",
        "login.html",
        "prova.asd",
        "tvos10.mobileconfig"
    ]
}
```

# Caricamento file
Anche l'upload dei file è effettuato con AJAX ma Prototype non supporta il caricamento di file, quindi è stata utilizzata una `XMLHTTPRequest` nativa del browser.  


