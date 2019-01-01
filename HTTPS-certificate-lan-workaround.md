# LAN CERTIFICATED HOST

Nel momento in cui abiamo la necessitá di permettere a degli ospiti l'accesso ad un servizio in rete locale
dove é necessaria la riservatezza dell'autenticazione o del committente, é necessario migrare il traffico da 
http plaintext a https/TLS.
Il problema ora si é spostato:
Sebbene sia possibile avere un traffico in rete cifrato, se non si dispone di un'ente di certificazione 
riconosciuto tutti i client non accetteranno il certificato emettendo errori che con alcuni web browser
puó portare ad errori fatali.
Il probema si é ulteriormente spostato, dato che gli enti di certificazione non accettano distribuzioni
di certificati per domini non verificati.

## Soluzione

Per prima cosa é necessario disporre di un dominio con la possibilitá di aggiungere record DNS.
Quindi, dopo aver aperto la porta 80 del nostro modem/router e puntata verso il nostro pc,
aggiungiamo i record DNS per ogni macchina puntandoli al nostro IP pubblico.

É inoltre necessario utilizzare un sistema UNIX like.

Per esempio, se siamo in possesso del dominio example.com, e necessitiamo dei certificati per 
il load balancer (chiameremo la macchina __web__), per il login manager (__login__) e per il manager (__manager__)
creeremo tre record DNS di tipo A puntandoli al nostro ip pubblico (es 11.12.24.23).
potremo dunque raggiungere il nostro computer attraverso internet tramite gli indirizzi
- web.example.com
- login.example.com
- manager.example.com

Sfruttando l'ente di certificazione [let's encrypt](https://letsencrypt.org/), otteniamo quindi i certificati
mediante certbot:

Installare certbot ([See here](https://certbot.eff.org/))

ottenere i certificati con il comando
```
# certbot certonly --standalone --preferred-challenges http -d web.example.com
# certbot certonly --standalone --preferred-challenges http -d login.example.com
# certbot certonly --standalone --preferred-challenges http -d manager.example.com
```

L'output del comando ci consentirá di ottenere i file dei certificati, generalmente nella directory
__/etc/letsencrypt/live/--your cert folder--__

I file necessari sono:
- __cert*.pem__ (file di certificato, utilizzato come __server.crt__)
- __privkey*.pem__ (file di certificato, utilizzato come __server.key__)

I certificati saranno ora validi se raggiungeremo gli host mediante un DNS posto nella rete locale.
