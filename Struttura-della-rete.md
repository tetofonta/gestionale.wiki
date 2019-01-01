# NETWORK Setup

La struttura della rete raccomandata é composta da tre sotto reti, dedicate ai vari settori dell'applicazione.
Normalmente le reti non devono comunicare, ad eccezione dei pacchetti icmp che verranno gestiti unidirezionalmente.

Per la realizzazione della rete sono necessarie almeno due macchine fisiche:
- Una macchina con sistema operativo linux con il compito di instradare i pacchetti e presentare alle reti operative
le pagine dell'applicazione e garantire l'autenticazione degli utenti.
- Una macchina con il webserver avviato, iun grado di fornire gli accessi all'API e in grado di gestire il database.

Il sistema é scalabile e architetturalmente flessibile:
Nell'immagine seguente il sistema presenta le due reti operative (GUEST e OP) con range di indirizzi IP 
assegnati dal server DHCP presente dal router fornendo indirizzi di classe B per gestire un eventuale elevato numero
di utenti.
La rete di gestione puó essere cablata oppure wireless con MAC filtering, per garantire la sicurezza dei dati.
Il comportamento dell'applicazione sará di conseguenza diverso relativamente alla rete di appartenenza del mittente:
se il client mostra un indirizzo della rete OP allora l'applicazione richiederá il login dell'utente e attiverá
le funzionalitá per gli operatori; mentre se il mittente appartiene ad un'altra rete, non sara possibile accedere 
all'intero applicativo ma bensí solo alle funzioni dichiarate pubbliche dall'amministratore di rete.
É possibile notare come all'interno della rete dove risiedono gli apparati sensibili, gli indirizzi IP
sono assegnati staticamente, le funzioni di gestione delle autenticazioni e i client MQTT sono stati dislocati
nella macchina "Manager" e il database viene separato.
La macchina con il DBSM viene collegata a due reti diverse per permettere la ridondanza dei dati in una rete ad hoc.
é consigliato dimensionare le reti con subnet mask maggiore possibile, in modo da limitare ulteriori macchine connesse.

Un'ultima interfacia é connessa al modem/router dell'ISP per garantire l'accesso ad internet.
La rete é dimensionata con Subnet /30 per permettere la connessione di due soli host.
![Network topology](https://raw.githubusercontent.com/tetofonta/gestionale/master/images/nwt1.png)

## ROUTER

Sulla macchina "ROUTER" verranno lanciati i processi del broker mqtt, load balancer, captive manager e data manager.
In base alla configurazione verranno definite le porte di ascolto.
In aggiunta la macchina fornirá i servizi DHCP per le reti e di DNS.

## Firewall
Sebbene la configurazine del firewall del router sia lasciata all'utente, ecco le linee guida.

Per garantire la sicurezza é consigliabile isoplare inizialmente le reti e prevenirne ogni comunicazione con
il router, ad eccezione della rete con apparati sensibili che verrá utilizzata per l'amministrazione e del traffico loopback.

```bash
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -A INPUT -s <system nw>/24 -j ACCEPT
iptables -A INPUT -i lo -j ACCEPT
```

Il traffico dalla rete internet verrá instradato e ricevuto solo se i pacchetti sono risposta per qualche richiesta,

```bash
iptables -A INPUT -i <internet interface> -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -A FORWARD -i <internet interface> -m state --state RELATED,ESTABLISHED -j ACCEPT
```

Sará quindi necessario garantire le richieste DHCP e DNS (udp e tcp) da tutte le reti , oltre che permettere
alle risposte DNS da internet di essere ricevute.

```bash
iptables -A INPUT -p udp --dport 67:68 -j ACCEPT
iptables -A INPUT -p udp --dport 53 -j ACCEPT
iptables -A INPUT -p tcp --dport 53 -j ACCEPT
iptables -A INPUT -p udp --sport 53 --dport 1024:65535 -m state --state ESTABLISHED -j ACCEPT
iptables -A INPUT -p tcp --sport 53 --dport 1024:65535 -m state --state ESTABLISHED -j ACCEPT
```

Permettiamo dunque il traffico http(s), verso il broker (tramite websocket) a tutti

```bash
iptables -A INPUT -p tcp -m multiport --dports 80,443,<lb http>,<lb https>,<broker ws>,<broker wss> -j ACCEPT.
```

Per rendere il captive portal sulla rete guest attivo dovremmo reinderizzare il traffico http e https al nostro load balancer
con `dns lb ip` si intende l'indirizzo ip dell'interfaccia su cui verrá raggiunto il load balancer e che verrá
distribuito dal server dns

```bash
iptables -t nat -A PREROUTING -i <guest interface> -p tcp --dport 80 -j DNAT --to-destination <dns lb ip>:80
iptables -t nat -A PREROUTING -i <guest interface> -p tcp --dport 443 -j DNAT --to-destination <dns lb ip>:443
```

Ora vogliamo far figurare che le porte http e https del load balancer in esecuzione siano le reali 80 e 443
reinderizzando il traffico, e volendo inoltre interrompere il traffico sulle porte originali.

```bash
iptables -t mangle -A PREROUTING -p tcp --dports <lb http> -j MARK --set-mark 1
iptables -t mangle -A PREROUTING -p tcp --dports <lb https> -j MARK --set-mark 1

iptables -I INPUT -m mark --mark 1 -j DROP

iptables -t nat -A PREROUTING -d <dns lb ip> -p tcp --dport 80 -j REDIRECT --to-ports <lb http>
iptables -t nat -A PREROUTING -d <dns lb ip> -p tcp --dport 443 -j REDIRECT --to-ports <lb https>
```
Permettiamo a tutte le reti di raggiungere l'indirizzo puntato dal dns

```bash
iptables -A FORWARD -d <dns lb ip> -j ACCEPT
```

Permettiamo dunque alla rete di sistema di raggiungere internet senza limitazioni, la rete op potrá raggiungere 
internet solo sulle porte 80,443,8080.

```bash
iptables -A FORWARD -s <system network> -o <internet interface> -j ACCEPT
iptables -A FORWARD -i <op interface> -o <internet interface> -p tcp -m multiport --dports 80,443,8080 -j ACCEPT
```

Effettuiamo il NAT delle richieste verso la rete internet
```bash
iptables -t nat -A POSTROUTING -o <internet interface> -j SNAT --to-source <internet interface ip>
```

Permettiamo infine il ping:
- il router potrá essere pingato solo dalla rete di sistema (tutte le porte permesse).
- Potrá anche ricevere le risposte alle proprie richieste.
- La rete di sistema potrá pingare tutti
- la rete op potrá pingare solo guest e internet
- le rete guest non potrá pingare

```bash
iptables -A INPUT -s <system network> -p icmp -j ACCEPT
iptables -A INPUT -p icmp -m state --state ESTABLISHED -j ACCEPT
iptables -A FORWARD -s <system network> -p icmp -j ACCEPT
iptables -A FORWARD -p icmp -m state --state ESTABLISHED -j ACCEPT
iptables -A FORWARD ! -d <system network> -i <op interface> -p icmp -j ACCEPT
```

Giunti a questo punto dobbiamo creare una catena per limitare la velocitá dei client guest i quali hanno 
effettuato l'accesso, oltre che a una catena per evitare il DNAT verso il gestionale

```bash
iptables -N RATELIMIT
iptables -A RATELIMIT -m limit --limit 10/sec -j ACCEPT
iptables -A RATELIMIT -j DROP
#Client speed limited to 10 packets per second

iptables -t nat -N HOSTFW
iptables -t nat -A HOSTFW -d <dns lb ip> -p tcp --dport 443 -j REDIRECT --to-ports <lb https>
iptables -t nat -A HOSTFW -d <dns lb ip> -p tcp --dport 80 -j REDIRECT --to-ports <lb http>
iptables -t nat -A HOSTFW -j ACCEPT

```

Con la prima catena limiteremo gli host a 10 pacchetti al secondo
Con la seconda catena, saltaremo il DNAT della tabella nat consentendo la navigazione in rete.

Quando un client con ip "IP" verrá abilitato alla navigazione verranno eseguiti i seguenti comandi
```bash
iptables -t nat -I PREROUTING -s <IP> -j HOSTFW
iptables -I FORWARD -s <IP> -p tcp -m multiport --dports 80,443,8080 -j RATELIMIT
```