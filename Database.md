
Il database è usato per la sola gestione degli utenti.

### Struttura 

Il nome del database deve essere `repository`.  
E' necessaria una sola tabella chiamata `users`.  

#### Tabella `users`
| Nome colonna  |       Tipo       |        Opzioni                     | Descrizione| 
|----------------|-------------|-------------------------|------------|
| `id`                       | integer         | primary key, not null, autoincrement  | id utente, usato per identificare in modo univoco un utente e creare la cartella per i suoi file |
| `username`          | varchar(20) | unique, not null               | nome utente, usato per permettere di accedere ad un utente                                                   |
| `password`          | varchar(50)  | not null                            | hash md5 della password dell'utente                                                             |

### Creazione

Per creare il database eseguire questo comando:

```bash
mysql -uroot -p -e 'CREATE DATABASE repository;USE repository;CREATE TABLE users (id INTEGER NOT NULL AUTO_INCREMENT, username VARCHAR(20) UNIQUE NOT NULL, password VARCHAR(50) NOT NULL, PRIMARY KEY (id));'
```

### Configurazione accesso al database

Modificare il file [`config.php`](https://gitlab2.educ.di.unito.it/st148379/FileRepository/blob/master/config.php) nella radice del progetto inserendo le credenziali del database.
