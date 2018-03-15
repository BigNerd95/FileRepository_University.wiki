# Sezioni principali
Il front end è suddiviso in quattro sezioni principali
- [Login](#login)
- [Registrazione](#registrazione)
- [Gestione files](#gestione-files)
- [Impostazioni](#impostazioni)

## Login
Questa è la sezione mostrata quando un utente arriva sul sito la prima volta.  
Se ha le credenziali può inserirle ed effettuare il login.   
Altrimenti può creare un nuovo account.  
 
Se viene fornita una password errata, viene avvertito tramite un messaggio di errore e la casella di input della password oscillerà.  

## Registrazione
In questa sezione è possibile creare un nuovo account.  
L'utente deve fornire il nome utente desiderato e scrivere due volte la nuova password.  

Se, durante la digitazione, l'utente inserisce un nome utente non più disponibile, viene avvisato e la casella colorata di rosso.  
Se le password immesse non corrispondono, la casella della seconda password verrà svuotata ed oscillerà, presentando il messaggio di reinserire nuovamente la password.  
Quando l'account è creato correttamente, l'utente viene automaticamente loggato.  

## Gestione files
Questa è la sezione mostrata quando l'utente ha effettuato il login.  

Se non sono presenti files, l'utente è invitato a trascinarne di nuovi sulla freccia di upload, la quale si illuminerà non appena verranno trascinati nuovi file sulla pagina.  
Una volta rilasciati i nuovi file sulla freccia, i file iniziano l'upload e per ognuno di essi verrà mostrata una progress bar per indicarne l'avanzamento.  
Se il server non dovesse fornire lo stato di avanzamento dell'upload, la progress bar lampeggerà fino al suo completamento.  
E' possibile annullare un upload in corso cliccando sulla x alla destra della sua progress bar.
  
I file caricati possono essere scaricati effettuando un doppio click su di essi.  
Per eliminare un file è sufficiente trascinarlo sul cestino, quando inizia il drag and drop, di un file caricato, il cestino si aprirà per indicare all'utente dove rilasciarlo.

Sono state rimosse le azioni di default del browser durante il drag and drop dei nuovi file per evitare che, se rilasciati per sbaglio, vengano renderizzati dal browser.

## Impostazioni
E' possibile:
- cambiare la password dell'account.
- eliminare il proprio account.  

Per effettuare queste due operazioni è necessario fornire la password attuale.

# Sicurezza
Ogni input dell'utente (ad esempio il nome di un file caricato) è filtrato, prima di essere renderizzato nel DOM con la funzione `escapeHTML` di Prototype, per evitare le XSS.

# Multi lingua
Il client supporta la traduzione automatica nella lingua dell'utente sulla base della lingua impostata nel browser.  
Sono presenti la traduzione in italiano e in inglese, ma è possibile aggiungerne altre nel file [localization.js](https://gitlab2.educ.di.unito.it/st148379/FileRepository/blob/master/js/localization.js)

# Mockup sezioni principali
## Login
![login](https://github.com/BigNerd95/FileRepository_University/raw/master/wiki_doc/login.png)

## Gestione files
![files](https://github.com/BigNerd95/FileRepository_University/raw/master/wiki_doc/files.png)

# Intercation design
![intera_design](https://github.com/BigNerd95/FileRepository_University/raw/master/wiki_doc/intera_design.png)