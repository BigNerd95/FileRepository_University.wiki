# Login
Permette di far accedere un utente (già registrato).
### Parametri necessari:
- username (nome utente dell'account)
- password (password dell'account)

### Possibili risposte:
- NO_ERROR (login effettuato con successo)
- WRONG_CREDENTIALS (username o password forniti errati)
- ALREADY_LOGGEDIN (utente già loggato, deve uscire prima di poter accedere nuovamente, parametro aggiuntivo)
  - username (nome utente dell'account loggato)
- MISSING_PARAMETER (parametri "username" o "password" mancanti)

# Logout
Permette di far uscire un utente (entrato precedentemente).
### Parametri necessari:
- (nessuno)

### Possibili risposte:
- NO_ERROR (utente uscito correttamente)
- NOT_LOGGEDIN (utente non loggato, è necessario accedere prima di poter uscire)

# Register
Permette di creare un nuovo utente.
### Parametri necessari:
- username (nuovo nome utente dell'account)
- password (nuova password dell'account)

### Possibili risposte:
- NO_ERROR (account creato correttamente, l'utente è ora loggato)
- ALREADY_LOGGEDIN (utente già loggato, deve prima uscire per creare un nuovo account, parametro aggiuntivo)
  - username (nome utente dell'account loggato)
- USER_ALREADY_EXISTS (il nome utente passato esiste già, non è possibile creare l'account)
- REGISTRATION_FAILED (creazione dell'account fallita)
- MISSING_PARAMETER (parametri "username" o "password" mancanti)
- INVALID_USERNAME (il parametro "username" non è conforme alle specifiche, parametri aggiuntivi)
  - min (lunghezza minima)
  - max (lunghezza massima)
- INVALID_PASSWORD (il parametro "password" non è conforme alle specifiche, parametri aggiuntivi)
  - min (lunghezza minima)
  - max (lunghezza massima)

# Status
Permette di verificare lo stato di una sessione (verificare se si è loggati o no).
### Parametri necessari:
- (nessuno)

### Possibili risposte:
- NO_ERROR (utente loggato, parametro aggiuntivo)
  - username (nome utente dell'account loggato)
- NOT_LOGGEDIN (l'utente non è loggato)

# Available
Permette di verificare se un nome utente è disponibile (cioè non è già registrato).
### Parametri necessari:
- username (nome utente da verificare)

### Possibili risposte:
- NO_ERROR (nome utente disponibile)
- USER_ALREADY_EXISTS (nome utente NON disponibile)
- ALREADY_LOGGEDIN (utente già loggato, è necessario effettuare il logout per verificare la disponibilità di un nome utente)
- MISSING_PARAMETER (parametro "username" mancante)

# Edit
Permette di modificare un account.
### Parametri necessari:
- password (per apportare modifiche all'account è sempre necessario fornire la password)
- action (possibili modifiche da apportare all'account)
  - editPassword (modificare la password)
  - deleteAccount (eliminare l'account)

### Possibili risposte:
- NO_ERROR (azione effettuata con successo)
- NOT_LOGGEDIN (l'utente deve essere loggato per poter apportare modifiche al suo account)
- UNKNOWN_ACTION (modifica sconosciuta)
- MISSING_PARAMETER (parametro "password" o "action" mancanti)
- WRONG_CREDENTIALS (password fornita errata)
- FAILED_ACTION (modifica fallita)
- INVALID_PASSWORD (il parametro "password" non è conforme alle specifiche, parametri aggiuntivi)
  - min (lunghezza minima)
  - max (lunghezza massima)
