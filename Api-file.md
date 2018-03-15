# List
Permette di ottenere la lista dei file caricati.
#### Parametri necessari:
- (nessuno)

#### Possibili risposte:
- NO_ERROR (con parametro aggiuntivo)
  - files (array contenente i nomi dei file caricati)
- NOT_LOGGEDIN (utente non loggato, non è possibile listare i file)

# Send
Permette di caricare nuovi file.
### Parametri necessari:
- file (file binario multipart)

#### Possibili risposte:
- NO_ERROR (file caricato con successo)
- NOT_LOGGEDIN (utente non loggato, non è possibile caricare file)
- UPLOAD_FAILED (upload fallito, file non caricato)

# Edit
Permette di modificare un file esistente
#### Parametri necessari:
- filename (nome del file da modificare)
- action (modifica da effettuare sul file)
  - delete (elimina il file con il nome passato in filename)

#### Possibili risposte:
- NO_ERROR (modifica effettuata con successo)
- NOT_LOGGEDIN (utente non loggato, non può essere modificato il file)
- UNKNOWN_ACTION (modifica sconosciuta)
- FILE_NOT_FOUND (file non esistente, non si possono effettuare modifiche)
- MISSING_PARAMETER (parametri mancanti, "filename" o "action")

# Check
Permette di verificare l'esistenza di un file prima di poterlo scaricare.
#### Parametri necessari:
- filename (nome del file di cui verificare l'esistenza)

#### Possibili risposte:
- NO_ERROR (file esistente)
- NOT_LOGGEDIN (utente non loggato, non può essere verificata la presenza del file)
- FILE_NOT_FOUND (file non esistente)
- MISSING_PARAMETER (parametro "filename" mancante)

# Get
Permette di scaricare un file esistente.  
Verificare prima l'esistenza del file con l'API Check.  
#### Parametri necessari:
- filename (nome del file da scaricare)

#### Possibili risposte:
- NOT_LOGGEDIN (utente non loggato, non può essere scaricato il file)
- MISSING_PARAMETER (parametro "filename" mancante)

In caso di successo, per forzare il download del file la risposta non sarà di tipo JSON, ma:
- application/force-download (se il file esiste, per forzarne il download)
- text/html con errore 404 Not Found (se il file non esiste)
