# Eseguibili

## Mappa delle connessioni

![App Image](https://raw.githubusercontent.com/tetofonta/gestionale/master/images/appmap.png)

I client appartenenti alla rete GUEST dialogheranno con il router, il cui compito iniziale é di reindirizzare tutto
 il traffico verso la rete internet al load balancer; divenendo un captive portal.

Grazie ad __iptables__ solo le richieste http(80 o 8080) e https(443) proveninti da client autenticati 
e verificati tramite indirizzo MAC verranno concesse, reinderizzando invece tutte le richieste 
non autenticate.
Per i client connessi alla rete OP l'accesso ad internet é sempre garantito solo sulle porte http(80, 8080) e
https(443).
Tutto il traffico __mqtt__ verrá concesso solo verso il broker:
l'unico traffico concesso alle reti OP e GUEST sará __mqtt over ws__(1886) oppure __mqtts over wss__(1846) 
_(Porte definite nelle configurazioni)_; mentre per tutti gli host nella rete di sistema il traffico mqtt
sará concesso anche sulle porte __mqtt__(1887) o __mqtts__(1847).
Le connessioni https verranno accettate dal load balancer (se configurato) per poi reinderizzare tutto
il traffico in base alla propria configurazione:
se il `parametro network.use_ssl` sará uguale a `true` allora il traffico interno 
LOAD_BALANCER <==> WEB_SERVER sará cifrato; alrimenti il traffico sará in chiaro perché trasmesso con
protocollo http.
Analogamente per il traffico WEB_SERVER <==> MANAGER e WEB_SERVER <==> CAPTIVE, gestito dai parametri 
`network.captive_login_use_ssl` e `network.manager_use_ssl`.

Una volta compilati gli eseguibili, essi verranno salvati secondo questa disposizione:

- ./output
    - CAPTIVE
        - sslcert
            - server.key
            - server.crt
        - captive-* (exe)
    - LOAD_BALANCER
        - sslcert
            - server.key
            - server.crt
        - lb-* (exe)
    - MANAGER
        - sslcert
            - server.key
            - server.crt
        - manager-* (exe)
    - MQTT
        - broker
            - sslcert
                - server.key
                - server.crt
            - broker-* (exe)
        - guestTracker
            - guestTracker-* (exe)
        - orderPrinter
            - orderPrinter-* (exe)
        - orderProcessor
            - orderProcessor-* (exe)
    - SERVER
        - sslcert
            - server.key
            - server.crt
        - static
            `[static files]`
        - init-* (exe)
        
### captive-*

Questa applicazione é a tutti gli effetti un attuatore di regole per __iptables__.
Il concetto di finzionameno é semplice.
Essendo in esecuzione sul router, l'applicazione rimane in ascolto per richieste di login, proxate dal webserver,
e, una volta accettate comparandole con i dati del database, mettendo in azione le regole per cui
il client effettuante la richiesta di login possa navigare sulla rete senza essere reindirizzato al server.

![login process](https://raw.githubusercontent.com/tetofonta/gestionale/master/images/captivelogin.png)

Il processo di login parte dall'utente: con il susseguirsi di richieste di forwarding,
prima dal load balancer, poi dal webserver verso il loginmanager; viene controllata la veridicitá della chiave
e (se la richiesta é verificata) viene inserita la regola necessaria alla navigazione dell'host in rete.

Dopo l'accettazione, il loginmanager contatterá periodicamente il client in questione, mediante ARP Requests,
Questo per verificare l'identitá dell'host, in modo che, in caso di disconnessione o riassegnazione dell'indirizzo ip
da parte del dhcp, non sia permessa la navigazione e le regole rimosse.
Ció lascia un lasso di tempo nel quale un'host potrá navigare senza autorizzazione, limitato all'intervallo 
di controllo ARP.

### broker-*

l'applicativo é un normale broker mqtt, esponendo quattro interfacce per la connessione:
- mqtt (default port 1887)
- mqtts (default port 1847)
- mqtt over ws (default port 1886)
- mqtts over wss (default port 1846)

La necessitá di esporre mqtts e mqtts over wss é data dai provvedimenti pro sicurezza dei principali web browser
Se la connessione avviene sotto protocollo cifrato (https), le connessioni uscenti (websocket e cors) dovranno
anch'esse essere sicure e in alcuni casi (firefox) certificate.

L'unica differenza é che i pacchetti provenienti dal topic `mqtt.order-official` verranno accettati solo se
provenienti dalla rete OP.

### manager-*

L'applicativo si occupa di gestire tutti gli aspetti non duplicabili dei processi.
Siccome la mappa degli utenti loggati e il numero di ordine devono essere unici o distribuiti e sincronizzati
all'interno dei webserver, la cui molteplicitá é necessaria per garantire la ridondanza del servizio.

Di conseguenza le routine di autenticazione, rinnovo delle credenziali e di ottenimento numero ordine sono 
dislocate in questo applicativo e raggiunte tramite forward del webserver.

### guestTracker-*

L'applicativo é responsabile del mantenimento della lista degli ordini guest, garantendone l'integritá.
Il sistema di ordini guest é un database distribuito con uno o piú sorveglianti sempre online.
Alla ricezione di un nuovo ordine guest, ogni applicativo di gestione self lo salverá nella propria lista locale.
Non avere un sistema cetrale puó portare a discrepanze nelle liste, perció, ogni `mqtt.listRefresh` secondi, 
la lista verrá redistribuita dal processo avviato con flag `-worker-enable`.
La lista verrá distribuita anche nel caso un nuovo host entri nella rete.

-- sequence diagram --

### orderPrinter-*

L'applicativo resta in ascolto per ordini dal topic `mqtt.order-official`, mandandoli in stampa sulla stampante
di rete salvata nel server cups locale `printerName`.

### orderProcessor-*

L'applicativo resta in ascolto per ordini dal topic `mqtt.order-official`, salvandoli all'interno del database
specificato.

### init-*

L'applicativo é il responsabile delle chiamate API e della distribuzione dell'applicazione.
L'applicazione, ogni dato statico da distribuire sono distribuiti dalla directry `static`, mentre 
le chiamate api sono chiamate mediante richieste GET o POST /api/*.
All'avvio, il webserver invierá un pacchetto dati mqtt sul topic `mqtt.load_access` per cominicare
a tutti i load balancer presenti e connessi che la macchina é disponibile all'attivitá.
Periodicamente, con intervalli definiti da `load_balancer.load_intervals` secondi, l'applicazione
invierá il proprio carico di lavoro.

![login process](https://raw.githubusercontent.com/tetofonta/gestionale/master/images/logincall.png)

Durante le chiamate api, verrá inviata una richiesta per verificare che l'utente sia loggato (nel caso sia richiesto)

![presentation](https://raw.githubusercontent.com/tetofonta/gestionale/master/images/presentation.png)

Se il mittente della richiesta é un client della rete guest, le funzioni private verranno oscurate e 
verranno concesse solo determinate azioni; mentre l'applicazione completa potrá essere raggiunta solo tramite
le rete OP.

### lb-*

L'applicativo mantiene una mappa con il carico di ogni host.
alla ricezione di una richiesta, viene estratto l'host con carico minore e la richiesta verrá inoltrata.
In oltre, i dati possono essere salvati, impostati tramite le configurazioni presenti in `load_balancer`.

-- sequence for auth and choose --