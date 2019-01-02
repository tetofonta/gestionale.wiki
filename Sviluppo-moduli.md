# Sviluppo di moduli aggiuntivi

Il programma é predisposto per la personalizzazione su due fronti, strettamente collegati tra loro.

## Moduli backend.

I moduli backend contengono ogniuno una chiamata api del server principale.

### Aggiunta

- Copiare il file (generalmente nominato `module_*.js`) all'interno della directory `backend`.
- modificare il file `backend/api.json` dichiarando l'esistenza del modulo aggiungendo l'oggetto sotto
descritto in coda:

```
"<api name>": {
  "modulePath": "./module_* (path to the module relative inside backend)",
  "url": "<calling url>",
  "action": "POST or GET",
  "enabled": true
}
```

```
{
  "apicalls": {
  
    ...
    
    "refresh": {
      "modulePath": "./module_auth_refresh",
      "url": "/api/refresh",
      "action": "POST",
      "enabled": true
-   }
+   },
+   "<api name>": {
      "modulePath": "./module_* (path to the module relative inside backend)",
      "url": "<calling url>",
      "action": "POST or GET",
      "enabled": true
    }
  }
}
```

- Compilare ed avviare.

### Sviluppo

Un modulo standard si presenta in questo modo:

```js
const {getNW} = require("./network");
const {getConnection, secure} = require("./mysql");
const {onUserAuthenticated} = require("./auth");
const cfg = require("./network.config");
/* other imports with require() */

/**
* Api call body
* @param req express request object
* @param res express response object
*/
module.exports.callback = function (req, res) {
    /* api call code */
}
```

#### Special Types

##### Connection

Rappresenta una connessione al database. (vedi [mysqljs/mysql](https://github.com/mysqljs/mysql))
###### Metodi 
- ###### query(querytext, function(err, ret) )
    - querytext: testo della query
    - callback: funzione: parametri:
        - err: eventuali errori avvenuti
        - ret: array dei risultati. ogni riga é rappresentata da un oggetto associando __nome della colonna__:valore

#### Funzioni legacy

##### getNW(req) (from ./network)

###### Parametri
- req:
    oggetto di richiesta express
    
###### Return
    `true` se la richiesta proviene dalla rete OP, false altrimenti.

##### getConnection() (from ./mysql)

###### Return
Ritorna l'oggetto `Connection` di connessione al database con il quale é possibile effettuare queries

##### secure(obj) (from ./mysql)

###### Parametri
- obj: oggetto, la cui rappresentazione sicura verrá ritornata

###### Return
Oggetto o stringa sicura da inserire in una query

##### onUserAuthenticated(req, res, function(data), privs, permitGuest) (from ./auth)"

###### Parametri
- req: oggetto di richiesta di express
- res: oggetto di risposta di express
- callback: la funzione verrá richiamata solo se l'utente che ha effettuato la richiesta é loggato e ha i previlegi voluti
- privs: Array di stringhe con la descrizione del previlegio come da database voluto.
l'array viene trattato come set di OR, dunque un utente verrá dichiarato valido se ha il previlegio [0] o [1].

### cfg
É un oggetto contenente tutte le configurazioni definite all'interno di network.config.json
