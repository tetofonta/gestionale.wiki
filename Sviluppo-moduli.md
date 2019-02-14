# Sviluppo di moduli aggiuntivi

Il programma é predisposto per la personalizzazione su due fronti, strettamente collegati tra loro.

## Moduli backend.

I moduli backend contengono ogniuno una chiamata api del server principale.

### Backend

Un modulo standard si presenta in questo modo:

###### index.js
```js
module.exports.auth_required = true;
module.exports.privs = [];
module.exports.format = [
    {
        field: "fieldname",
        type: "typeRequired",
        required: true,
        strict: false
    },
    {
        field: "fieldname",
        type: "array",
        required: true,
        inner: [
            {
                field: "fieldname",
                type: "typeRequired",
                required: true,
                strict: false
            },
        ]
    }
];

module.exports.callback = (proxy) => {
        /*module logics*/
};

```

- __auth_required__: se true il modulo verrá richiamato solo se l'utente effettuante la richiesta é autenticato.
- __privs__: richiesto solo se `auth_required = true`: un array di stringhe contenenti la descrizione dei previlegi
necessari per richiamare il modulo.
Se sono presenti piú previlegi, l'operazione logica effettuata é OR
- __format__: un array di oggetti definenti i parametri da passare in caso di richiesta POST.
La lista verrá usata per filtrare i parametri e bloccare eventuali richieste non complete.
L'oggetto deve contenere: 
    - __field__: nome del parametro richiesto
    - __type__: tipo richiesto (typeof). in caso di un array, `type: "array"`
    - __required__: in caso sia true, la richiesta viene bloccata in mancanza del parametro, altrimenti
    ne viene controllato il tipo se presente.
    - __strict__: se non definito sará considerato true: se true il tipo dovrá per forza essere quello descritto, 
    pena il blocco della richiesta; altrimenti il tipo non verrá controllato.
    - __inner__: considerato solo se `type: "array"`, array di oggetti descriventi i campi necessari.

#### Oggetto proxy

```js
let proxy = {
        recv: req.body, //corpo della richiesta ricevuta
        req: req, //oggetto di richiesta express
        res: res, // oggetto di risposta

        send: (data) => res.send(data),// funzione, permette di rispondere direttamente

        getConnection: getConnection, // ritorna un oggetto di tipo Connection contenente la connessione a mysql
        secure: secure, // function(obj) ritorna la rappresentazione sicura dell'oggetto da inserire in una query

        cfg: cfg, //oggetto di configurazione (network.config.json)
        getNW: () => getNW(req), // ritorna true se la richiesta proviene dalla rete OP
    };
```

###### package.json
```json
{
  "name": "nome del modulo",
  "index": "index.js",
  "version": "1.0",
  "license": "GPL3",
  "private": true,
  "api_name": "chiave con cui l'api verrá chiamata nel frontend, tramite const.apiCalls",
  "api_url": "url per la chiamata api",
  "api_action": "POST o GET",
  "api_enable": true,
  "dependencies": {
      
  }
}
```

index.test.part.js: test suite per jest
deve esporre una sola funzione nominata run con i seguenti parametri:
- connection: Connectioon relativa alla connessione al database.
- secure: funzione mysql_secure
- get: function(to, cb): effettua una richiesta GET all'url `to` ed esegue cb(error, rescode, body)
- post: function(to, data, headers, cb): effettua una richiesta POST con parametri data (string) headers (object) all'url `to` ed esegue cb(error, rescode, body)
- cfg: oggetto di configurazine
- users: un oggetto cosí definito per ogni utente di test
```
{
    username: "token",
    username: "token"
}
```
'''
disponibili al testing i seguenti utenti con relativi previlegi:
user | password | AMMINISTRAZIONE | BUONI | CASSA | EDITOR | MAGAZZINO | STATISTICHE | STORICO | UTENTI
zGCUMaGmze | GlAJ7ZHzFT | [x] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] 
hZqv1ejqxp | YgtOmpiQPO | [ ] | [x] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] 
bwC0R1Xzhs | vzEFUm5hen | [ ] | [ ] | [x] | [ ] | [ ] | [ ] | [ ] | [ ] 
jZEd8rSlzz | mhKIoZ7VRn | [ ] | [ ] | [ ] | [x] | [ ] | [ ] | [ ] | [ ] 
crbofQFG90 | Ln13m9rQzp | [ ] | [ ] | [ ] | [ ] | [x] | [ ] | [ ] | [ ] 
tF4zBelNuu | 1jNHAkg2ZS | [ ] | [ ] | [ ] | [ ] | [ ] | [x] | [ ] | [ ] 
vhl7gGF4GY | mCykuYdwUr | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [x] | [ ] 
Jphx9LMutr | 0u6DbIO8eq | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [x] 
'''


#### Special Types

##### Connection

Rappresenta una connessione al database. (vedi [mysqljs/mysql](https://github.com/mysqljs/mysql))
###### Metodi 
- ###### query(querytext, function(err, ret) )
    - querytext: testo della query
    - callback: funzione: parametri:
        - err: eventuali errori avvenuti
        - ret: array dei risultati. ogni riga é rappresentata da un oggetto associando __nome della colonna__:valore



### Frontend

Un modulo standard si presenta in questo modo:

```js
import React from 'react'
import {withStyles} from '@material-ui/core/styles';
import NavBar from "./components/NavBar";
import {POST, POSTSync, GET, GETSync} from "./network";
import * as cfg from "./configs/network.config"


const styles = theme => ({
    /*Here you can define css classes using material UI specs*/
});

class Template extends React.Component {

    state = {

    };


    componentDidMount() {

    }

    render() {
        return (
            <div>
                <NavBar titleText='Module Title' history={this.props.history} showHome={true}/>

            </div>)
            ;
    }
}

let classe = withStyles(styles)(Template);
export {classe}
export default withStyles(styles)(Template)

```

Per aggiungere dipendenze, modificare il file package.json presente nella rood directory.

Guardare 
- [Material UI](https://material-ui.com/)
- [React](https://reactjs.org/)