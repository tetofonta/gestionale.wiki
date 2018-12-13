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
  "serverIP": "--server ip--",
  "serverPort": /*--server https port--*/,
  "serverPortHttp": /*--server https port--*/,
  "sagraName": "--nome sagra--",
  "printerName": "--nome stampante--"
}
```