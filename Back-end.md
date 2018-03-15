# Struttura server

La struttura del server segue il pattern architetturale MVC.  
Il Modello (Database e Repository) viene elaborato dal Controller (API) che fornisce le risorse alle View (client Web, client App) per implementare una qualsiasi rappresentazione dei dati.  

![MVC](https://github.com/BigNerd95/FileRepository_University/raw/master/wiki_doc/MVC.png)

# API
Le API del back end sono suddivise in due parti:
- [gestione utenti](api-user)
- [gestione file](api-file)

## Gestione utenti
Le API per gli utenti permettono di:
- [**registrare**](api-user#register) un nuovo account
- [**entrare**](api-user#login) con un account esistente
- [**uscire**](api-user#logout) se si è precedentemente entrati
- verificare lo [**stato**](api-user#status) di una sessione
- verificare la [**disponibilità**](api-user#available) di un nuovo **username**
- [**modificare**](api-user#edit) un account esistente
  - modificare la **password**
  - **eliminare** l'account

Il login degli utenti è gestito con le sessioni.  
Quando un utente registra un nuovo account, vene creata una nuova cartella dedicata a contenere i suoi file.  

## Gestione file
Le API per i file sono relative all'utente che ha effettuato l'accesso e permettono di:
- ottenere la [**lista**](api-file#list) dei file caricati
- [**caricare**](api-file#send) un nuovo file
  - E' possibile cambiare la dimensione massima dei file caricabili modificando il file [/API/file/.htaccess](https://github.com/BigNerd95/FileRepository_University/blob/master/.htaccess), la dimensione massima impostata è di 2GB
- verificare l'[**esistenza**](api-file#check) di un file
- [**scaricare**](api-file#get) un file esistente
- [**modificare**](api-file#edit) un file esistente
  - **eliminarlo**

Se vengono caricati file con lo stesso nome, il server automaticamente aggiungerà un numero incrementale prima dell'estensione del file.


# Sicurezza

## Database
Ogni password è salvata sotto forma di hash md5, cosi da garantire la privacy delle password utilizzate dagli utenti.  
Ogni parametro passato dagli utenti è validato prima di effettuare la query per evitare sql injection.  

## Repository
Alla directry contenente i file degli utenti è proibito l'accesso diretto dal web, cosi che ogni utente possa scaricare solo i suoi file e solo quando è loggato.

## Nomi file
Ai nomi dei file caricati sono rimossi i caratteri `/`, `\` e `..` per evitare che possano essere scritti fuori dalla cartella dell'utente.