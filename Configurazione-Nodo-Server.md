Il nodo server è un jar eseguibile che ha il compito di eseguire le richieste provenienti dai client.

Ogni nodo server effettua il discovery di altri nodi utilizzando uno specifico indirizzo di multicast per poi connettersi via tcp alla porta selezionata in fase di startup.

Tutti i client ed i server appartenenti allo stesso cluster devono avere le stesse credenziali

| Comando  | De  | Default |
| :------------ |:---------------:| :-----:|
| userName      | Username da utilizzare per l'autenticazione dei client e server | muskel |
| password      | Password da utilizzare per l'autenticazione dei client e server        |  password |
| portNumber| Numero porta da aprire per la ricezione delle connessioni in ingresso        |    5701 |
| portAutoIncrement| Se true il sistema cerca un nuova porta nel caso sia già in uso        |    true |
| groups| Lista separata da , dei nomi di gruppi ai quali il server aderisce        |  |
| multicastGroup| Il nome del gruppo di multicast utilizzato per la ricerca degli altri nodi server        |    224.2.2.3 |
| multicastPort|  Il numero di porta del gruppo di multicast utilizzato per la ricerca degli altri nodi server       |    54327 |
| logging.path|  E' il path dove scrivere il file di log spring.log      |    /tmp |
| localexecutors|  E' possibile definire i nomi dei thread pool locali e il loro pool size. Il formato è nome:poolsize oppure nome (in questo caso prende il pool size della macchina).       |    local:Numero Thread |
