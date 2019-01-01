# Configurazione
All'interno della directory sono presenti due file di configurazione.
Il primo file, di carattere globale, é situato nella root directory 
e viene aperto in modalitá di modifica con **nano** al momento della
preconfigurazione [Wiki: Preconfigurazione](https://github.com/tetofonta/gestionale/wiki/Compilazione#Preconfigurazione)
## ./network.config.json
Il file é un documento JSON contenente nel proprio root vari campi di configurazione
sia client che server.
```json
{
  "mysql": {/*...*/},
  "network": {/*...*/},
  "mqtt": {/*...*/},
  "react": {/*...*/},
  "toPrinter": [/*...*/],
  "guest": {/*...*/},
  "load_balancer": {/*...*/},
  "serverIP": "--server ip--",
  "serverPort": /*--server https port--*/,
  "serverPortHttp": /*--server https port--*/,
  "sagraName": "--nome sagra--",
  "printerName": "--nome stampante--"
}
```
### mysql
Il gruppo di configurazione mysql determina i parametri di connessione al DBSM SQL presente nella rete.
viene cosí definito:
```json
{
"mysql": {
    "user": "nome utente con cui effettuare la connessione",
    "host": "hostname o indirizzo ip del DBSM, raggiungibile dalla rete. Non localhost",
    "password": "Password per la connessione",
    "database": "nome del database (generalmente GSagrav2",
    "timestamp_offset": 0,
    "queryTimeHistory": 500
  }
}
```
- Il parametro `timestamp_offset` riguarda l'aggiunta di secondi da efferruare su ogni data salvata, per permettere
agli organizzatori di eventi di rendere il termine della giornata lavorativa coincidente alla mezzanotte, pur 
chiudendo il sistema alle 6.00 AM.
Ció é ottenibile sottraendo 21600 (6ore * 60minuti * 60secondi) ai valori del database.

- Il parametro `queryTimeHistory` imposta la lunghezza della lista contenente i tempi di query, influenzando 
il limite di dati presenti nella sezione statistiche di sistema.

L'utente di mysql deve avere i permessi di eseguire le seguenti query sul database:
- SELECT FROM
- INSERT INTO
- UPDATE 
- INSERT INTO ... ON DUPLICATE KEY UPDATE
- DELETE FROM
- LAST_INSERT_ID()


### network
Il gruppo network é responsabile della gestione delle prioritá d'accesso
mediante analisi dei pacchetti.
Viene cosí definito:
```json
{
  "network": {
    "opNetwork": {
      "ip": [192, 168, 1, 0],
      "subnet": 24
    },
    "iptables": "iptables",
    "host_internet_minutes": 60,
    "use_ssl": true,
    "lb_use_ssl": true,
    "captive_login_use_ssl": true,
    "only_from_balanced": false,
    "registration_timeout": 900,
    "internet_iface": "enp3s0",
    "guest_interface": "wlp2s0",
    "renew_interval": 10
  }
}
```
All'interno del gruppo `opNetwork` vengono specificati i parametri della rete 
abilitata.
nel campo `ip` vengono inseriti i valori dell'indirizzo di rete, mentre il campo subnet
contiene il numero di bit della maschera di sottorete.
Nell'esempio la rete dalla quale sará possibile accedere al sistema é
**`192.168.1.0/24`** equivalente a **`192.168.1.0 SN: 255.255.255.0`**
Nel caso non si voglia utilizzare un filtro della rete é possibile impostare
il campo `subnet` a 0, ed eventualmente il valore `ip` a `[0, 0, 0, 0]`.

- `iptables` Comando di iptables
- `host_internet_minutes` Durata massima della connessione per il client
- `use_ssl` definisce se il web server debba utilizzare una connessione cifrata.
- `lb_use_ssl` definisce se il load balancer debba utilizzare una connessione cifrata verso gli host.
- `captive_login_use_ssl` definisce se il captive portal debba utilizzare una connessione cifrata verso gli host.
- `only_from_balanced` controlla se i web server accettino le richieste dirette o solo quelle provenienti
dal web server.
- `client_speed_limit` decide la limitazione di banda per i client connessi ad internet (pacchetti/s)
- `registration_timeout` secondi di validitá delle credenziali internet prima del login
- `internet_iface` nome dell'interfaccia verso cui indirizzare il traffico per internet.
- `guest_interface` nome dell'interfaccia della rete guest
- `renew_interval` intervallo in secondi tra i ping del captive portal per verificare la presenza del client
e la sua identitá mediante arping.

### mqtt
```json
{
    "mqtt": {
        "broker": {
            "bind": "0.0.0.0",
            "port": 1887,
            "secure": 1847,
            "ws": {
              "bind": "0.0.0.0",
              "port": 1886,
              "secure": 1846
            }
        },
        "order-official": "order/official",
        "order-guest": "order/guest",
        "order-listmsg": "order/msg",
        "order-listch": "order/channel",
        "track": "analytics/tracking",
        "load_send": "load/send",
        "load_access": "load/sub",
        "listSendTimeout": 2
    }
}
```
All'inteno del blocco `mqtt` vi é la configurazione del broker mqtt.
gli indirizzi di binding sono gli indirizzi dove ascoltare per la ricezione dei messaggi,
posti a `0.0.0.0` per indicare tutti gli indirizzi disponibili della macchina.
- I parametri port e secure corrispondono alle porte per la comunicazione dei pacchetti normali
e dei pacchetti sotto TLS.
- I parametri `order-*`, `track` e `load_*` definiscono i nomi dei topic sui quali inviare le varie tipologie
relativi, mentre il topic `track` definisce il topic di invio delle statistiche di utilizzo da parte dei client
Il parametro `listSendTimeout` rappresenta il limite di tempo accettato per ricevere le 
liste degli ordini guest

### react
```json
{
  "react": {
    "primary_color": "#2196f3",
    "secondary_color": "#ff1080",
    "theme": "light",
    "use_shadows": false,
    "categoryWidth": "25%",
    "categoryHeight": 200,
    "productsHeight": 110,
    "productsWidth": {
      "360": 6,
      "768": 4,
      "1024": 3,
      "1920": 2,
      "over": 2
    },
    "tileWidth": 270,
    "currency": "EUR",
    "orderCifres": 4,
    "scontrino": "/TEMPLATES/scontrino.json",
    "dashboard_use_ads": true,
    "cassa_guest": true,
    "scontrini": {
      "descrizione scontrino": [
        "Categoria",
        ...
      ],
      ...
    }
  }
}
  ```

- I parametri `primary_color` e `secondary_color` gestiscono i colori dell'interfaccia.
Generalmente il colore primario tende al blu o verde, mentre il colore secondario tende a divenire rosso.

- `use_shadows` controlla le ombre dell'interfaccia utente; fornendo una maggiore distinzione tra gli elementi
della pagina o rendendo l'interfaccia piú semplice e pulita.

- `categoryWidth` e `categoryHeight` controllano la larghezza (in percentuale rispetto alla larghezza della pagina)
 e l'altezza (in pixel) delle mattonelle delle categorie presenti nel modulo Cassa.
 
- `productsHeight` controlla l'altezza delle mattonelle relative ai prodotti (in pixel), mentre l'oggetto
`productsWidth` determina la loro larghezza.
per ogni chiave, determinante la larghezza massima della pagina, il valore viene inteso come numero di
colonne occupate partendo dal presupposto che la pagina sia divisa in 12 colonne.
Nell'esempio tutte le visualizzazioni fino a 360px di larghezza verranno presentate con due prodotti per riga.

- `titleWidth` controlla la larghezza massima (in pixel) delle piastrelle prodotti.

- `currency` verrá utilizzata nel sistema per determinare la valuta corrente e verrá riportata in tutti i luoghi
dove essa compare.

- `orderCifres` determina il numero di cifre da inserire nel numero di ordine. Se questo valore equivale a 4
l'ordine numero 93 verrá rappresentato con la dicitura **0093**

- `scontrino` rappresenta l'indirizzo al quale rivolgersi per ottenere il modello degli scontrini da stampare.
Notare che questo indirizzo é interno e assoluto. Nel caso si voglia utilizzare un indirizzo proveniente da 
un altro host, la richiesta dovrá settare gli header **cors**.

- `dashboard_use_ads` se impostato a `true`, permetterá alla dashboard guest di mostrare annunci.

- `cassa_guest` se impostato a `true`, permetterá a tutti coloro connessi alla rete guest di effettuare ordini
protetti per poi essere confermati grazie alla cassa self service.

- `scontrini` é un oggetto, le cui chiavi verranno trasformate in una pagina scontrino che verrá stampata.
ogni chiave definirá una lista di tutte le categorie le quali prodotti verranno inserite nella lista dello 
scontrino in questione.

### toPrinter
```json
{
  "toPrinter": [
    "categoria",
    "..."
  ]
}
```

Il blocco contiene una lista di categorie (definite in react.scontrini) le quali verranno stampate direttamente
nella stampante di default.
Non verranno stampati negli scontrini.

### guest

```json
{
  "guest": {
    "timeout": 900
  }
}
```
Il parametro `timeout` determina il tempo massimo trascorribile per cui un ordine self service sia valido.

### load_balancer

```json
{
    "load_intervals": 10,
    "allowed_hosts": ["217.0.15.2", "217.0.15.3"],
    "log_packets": true,
    "log_filter": ["client", "header", "body", "response"],
    "load_balanced_sign_header": "Load-Balanced",
    "timeout": 20
}
```

- `load_intervals` definisce il numero di secondi tra l'invio di un carico server da parte del web server
 e il seguente
- `allowed_hosts`: Una lista degli host che possono connettersi al load balancer e riceverne le richieste
- `log_packets` se true le richieste ricevute verranno salvate nel file di log, altrimenti non ve ne sará
traccia
- `log_filter` é una lista di chiavi corrspondenti alle parti di pacchitto da salvare: non ha influenza 
se `log_packets` é uguale a false;
    - client: ip del mittente
    - header: header della richiesta
    - body: corpo della richiesta
    - response: risposta del webserver

### root

```json
{
  "static_root": "/absolute/poth/to/backend/static/folder",
  "serverIP": "--ip con cui raggiungere il gestionale dalle reti--",
  "MQTTIP": "--ip con cui raggiungere il server--",
  "loginIP": "--ip con cui raggiungere il captive portal--",
  "managerIP": "--ip con cui raggiungere il gestore--",
  "serverPort": 5000, //Porta su cui i webserver rimarranno in ascolto
  "serverPortHttp": 6000, //Porta su cui i webserver rimarranno in ascolto HTTP se network.use_ssl == true
  "serverLoginPort": 9000, //Porta su cui il captive portal rimarrá in ascolto per connessioni (http) 
                           //compito del firewall impedirne l'accesso da reti guest
  "managerPort": 7000, //Porta su cui il captive portal rimarrá in ascolto per connessioni (http)
  "loadBalancerPort": 8000, //Porta su cui il load balancer rimarrá in ascolto
  "loadBalancerPortHttp": 4000, //Porta su cui il load balancer rimarrá in ascolto HTTP se network.lb_use_ssl == true
  "sagraName": "--nome della sagra--",
  "printerName": "--nome della stampante di rete per la stampa degli ordini--"
}
```
