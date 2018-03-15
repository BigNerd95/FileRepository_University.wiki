# FileRepository

## Scopo

Questo sito permette, agli utenti registrati, di salvare i propri file online e di poterli riscaricare in qualsiasi momento.  
E' possibile effettuare l'upload e il download di più file simultaneamente.  
Solo il proprietario può scaricare i file caricati.

## Struttura

Il [server](back-end) è strutturato in API utilizzabili da qualsiasi tipo di client ([web](front-end) o applicazione).  
- [API utenti](api-user)
- [API files](api-file)

La [comunicazione client server](comunicazione-client-server) avviene mediante messaggi in formato JSON.  
E' fornita una implementazione del client in formato [web](front-end).

## Installazione

Per installare il sito è necessario:
- copiare la [radice](/../) del progetto nella directory del webserver
- [creare](database#creazione) il database
- [configurare](database##configurazione-accesso-al-database) l'accesso del server al database 


## Demo
![Download video](/uploads/bb0c0a15d8dac2373de078f2ad58323b/demo_site_m.m4v)
