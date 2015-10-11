Il nodo server è un jar eseguibile che ha il compito di elaborare le richieste provenienti dai client.

Ogni nodo server effettua il discovery di altri nodi utilizzando uno specifico indirizzo di multicast per poi connettersi via tcp alla porta selezionata in fase di startup. In alternativa è possibile configurare range di indirizzi tcp ai quali collegarsi direttamente

Tutti i client ed i server appartenenti allo stesso cluster devono avere le stesse credenziali.

I parametri di configurazione del server mostrati di seguito possono essere inseriti in due modi:

1) Command Line indicando --Comando

```sh
$ java -jar muskel-server-x.y.z.jar --portNumber=3600 ...
```

2) All'interno di un file di properties 

```sh
$ java -jar muskel-server-x.y.z.jar --spring.config.location=/var/tmp/example.properties
```
| Comando  | Descrizione  | Default |
| :------------ |:---------------:| :-----:|
| name      | Username da utilizzare per l'autenticazione dei client e server | muskel |
| password      | Password da utilizzare per l'autenticazione dei client e server        |  password |
| portNumber| Numero porta da aprire per la ricezione delle connessioni in ingresso        |    5701 |
| portAutoIncrement| Se true il sistema cerca un nuova porta nel caso fosse già in uso        |    true |
| groups| Lista separata da , dei nomi di gruppi ai quali il server aderisce        |  |
| discoveryMulticastGroup| Il nome del gruppo di multicast utilizzato per la ricerca degli altri nodi server        |    224.2.2.3 |
| discoveryMulticastPort|  Il numero di porta del gruppo di multicast utilizzato per la ricerca degli altri nodi server       |    54327 |
| discoveryTcpMembers|In alternativa al multicast è possibile configurare direttamente gli indirizzi i tcp ai quali il nodo deve collegarsi. Esempio host1 (in questo caso il nodo tenterà l'accesso a host1 dalla porta 5701 fino alla 5801), host1:7895, 192.168.1.0-9 (range di ip address)|
| logging.path|  E' il path dove scrivere il file di log spring.log      |    /tmp |
| localexecutors|  E' possibile definire i nomi dei thread pool locali e il loro pool size. Il formato è nome:poolsize oppure nome (in questo caso prende il pool size della macchina). E' possibile definire più threadpool locali che devono essere separati da ,       |    local:Numero Thread |
|clientPoolSize| E' il numero massimo di Thread, per client, che il server rende disponibili|16
|sslEnabled|Se true abilita la comunicazione ssl tra i nodi e i client. Se abilitato è necessario configurare anche le  properties contenute nell'esempio| sslKeyStore (nome keystore), sslKeyStorePassword (password keystore), sslKeyManagerAlgorithm (esempio SunX509), sslTrustManagerAlgorithm (esempio SunX509), sslProtocol (esempio TLS)


### Creazione Plugin Custom sul nodo Server

E' possibile definire dei servizi custom (esempio dao, servizi custom) in modo che vengano inizializzati in fase di startup del singolo nodo server. Per far ciò è necessario:

1) Creare un jar contenente il servizio desiderato che deve essere annotato come un servizio di spring (vedi https://spring.io/). Il servizio deve avere come package it.reactive.muskel.server.*

Esempio:

```java
import org.springframework.stereotype.*
import org.springframework.beans.factory.annotation.*

@Component
public class MyBean {

    @Bean
    public MyService createMyService() {
      return new MyServiceImpl();
    }

}

```

2) Unzippare il jar del server e copiare il jar contenente il servizio all'interno della cartella lib
```sh
$ unzip -q muskel-server-x.y.z.jar
$ cp /var/tmp/myplugin.jar lib/
$ java org.springframework.boot.loader.JarLauncher
```

Lato client, attraverso l'annotazione ```@SpringAware ``` e  ```@Inject``` è possibile annotare i servizi la cui istanza deve essere iniettata nel momento in cui la funzione viene eseguita sul nodo server. Di seguito un esempio

```java
import it.reactive.muskel.context.MuskelInjectAware;
import javax.inject.Inject;


@MuskelInjectAware
public class MyFunction implements SerializableFunction<String,String>{

   @Inject
   private transient MyService myService;

   public String apply(String input) {

    myService.mycustomOperation(..);

    ...
   }

}

```