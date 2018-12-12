# Compilazione
## Download
Per procedere alla compilazione per un ambiente ```production``` sará necessario, innanzitutto,
clonare il codice sorgente sul proprio dispositivo.

```bash
$ git clone https://github.com/tetofonta/gestionale
```

## Preconfigurazione
Una volta portato a termine lo scaricamento, verificare che i prerequisiti siano soddisfatti.
Devono esser presenti sulla macchina i seguenti applicativi: 
- __YARN__ installabile tramite npm
- un softwer, richiamabile tramite il comando __lpr__ per la stampa mediante cups:
é possibile utilizzare qualsiasi altra piattaforma fornendo un link ad un applicativo equivalente
- __openssl__ utilizzato per la creazione di certificati per la sicurezza https
- __mysql__ o installazioni equivalenti
- __nano__ come text editor predefinito

Verificata la presenza di tutti i componenti, eseguire lo script di configurazione con il comando
```bash
$ sh populate.sh
```

Esso genererá le directory necessarie e creerá i certificati per i protocolli sicuri, quindi verificherá 
la presenza di una versione giá configurata del file ```network.config.json``` che altrimenti verrá creata 
e aperta per la modifica.
Terminata la modifica del file (vedi [WIKI: Configurazione](https://github.com/tetofonta/gestionale/wiki/Configurazione))
verrá lanciato il comando
```bash
$ yarn install
```
che salverá le dipendenze dei moduli richiesti.

## Personalizzazione

Giunti a questo punto, il codice é pronto per essere compilato, modificato e testato.
Nel caso siu voglia aggiungere delle funzionalitá all'applicazione, seguire le istruzioni contenute nella pagina 
[WIKI: Sviluippo-moduli@Installazione](https://github.com/tetofonta/gestionale/wiki/Sviluppo-moduli) e fare 
riferimento alla repository del creatore.

### Testing
Per eseguire i test, lanciare il comando seguente dalla root directory:
```bash
$ yarn test
```
Esso lancerá la suite di test con __mocha__

## Compilazione

Per compilare gli eseguibili in formato binario, modificare il contenuto del file "deploy.sh" nel modo seguente:
```bash
#!/usr/bin/env bash
buildTargets="node6-linux-x64" #<-- List args here

#build skeleton
mkdir -p output
...
```

Sotto la voce ```buildTargets``` inserire la lista di versioni, separate da una virgola, volute.
le versioni sono cosí definite:
```
node[version]-[platform]-[arch]
```
una volta completata la modifica, eseguire il comando
```bash
$ yarn deploy
```

Verranno rigenerati i certificati, e consequentemente il risultato sará utilizzabile nella cartella ```./output```
