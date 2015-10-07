## Esempi

I seguenti esempi mostrano come utilizzare la libreria Muskel2 per scrivere programmi in cui tutta o parte dell'elaborazione viene eseguita sul server.

E' possibile trovare ulteriori esempi nella directory examples del progetto

### Hello World 
Tutti gli esempi mostrati in questo paragrafo sono disponibili nella directory examples/HelloWorld

Il seguente esempio trasforma uno stream di numeri in ingresso in un nuovo stream di stringhe come concatenazione del numero con una stringa statica "Hello World"

```java
MuskelProcessor.from(1, 2, 3, 4, 5, 6)
	.map(i -> "Hello World " + i);
```
Il codice sopra descritto non viene eseguito fino a che non viene introdotto un elemento terminatore che è il metodo```subscribe```

```java
MuskelProcessor.from(1, 2, 3, 4, 5, 6)
	.map(i -> "Hello World " + i)
	.subscribe(s -> System.out.println(s));
```
In questo caso il risultato è:

```sh
Hello World 1
Hello World 2
Hello World 3
Hello World 4
Hello World 5
Hello World 6
```

E' possibile collezionare il risultato in una lista:

```java
MuskelProcessor.from(1, 2, 3, 4, 5, 6)
	.map(i -> "Hello World " + i)
	.toList()
	.subscribe(s -> System.out.println(s));
```
In questo caso il risultato un elemento solo contenente una lista di stringhe:

```sh
[Hello World 1, Hello World 2, Hello World 3, Hello World 4, Hello World 5, Hello World 6]

```

Per ottenere il risultato all'interno di una variabile bisogna modificare il programma nel seguente modo:

```java
List<String> all = MuskelProcessor.from(1, 2, 3, 4, 5, 6)
	.map(i -> "Hello World " + i)
	.toList()
	.toBlocking()
	.getFirst();
```

Tutti gli esempi visti fino a ora erano eseguiti dallo stesso thread (main). E' possibile parallelizzare il programma spostando parte del programma su un altro thread:

```java
MuskelProcessor.from(1, 2, 3, 4, 5, 6)
       //MuskelContext definisce i Thread pool disponibili per il contesto di esecuzione locale
	.withContext(MuskelContext.builder().local().build())
 //executeOn causa l'esecuzione del frammento di programma successivo su un altro Thread
	.executeOn(MuskelExecutor.DEFAULT_LOCAL)
	.map(i -> Thread.currentThread().getName() +  " Hello World " + i).toList()
	.subscribe(s -> System.out.println(s));
		
System.out.println("Passato");
```
Avendo eseguito parte del programma su un altro Thread, la scritta "Passato" viene stampata prima dei messaggi "Hello World "
```sh
Passato
[[default]-0 Hello World 1, [default]-0 Hello World 2, [default]-0 Hello World 3, [default]-0 Hello World 4, [default]-0 Hello World 5, [default]-0 Hello World 6]
```

Lo stesso programma può essere eseguito in remoto modificando il context:

```java
List<String> all = MuskelProcessor
		      .from(1, 2, 3, 4, 5, 6)
		      .withContext(
		      // Le credenziali devono essere le stesse del server
			 MuskelContext.builder().client()
			.addAddress("localhost:5701").name("muskel")
			.password("password").build())
			// Il parametro DEFAULT_REMOTE è uno shortcut che indica di
			// eseguire il comando in uno qualunque dei server remoti
			.executeOn(MuskelExecutor.DEFAULT_REMOTE)
			.map(i -> Thread.currentThread().getName() + " Hello World "
						+ i)
			// Il comando doOnNext funge da sonda e viene utilizzato in
			// questo caso per far vedere che il programma viene eseguito
			// sul nodo server
			.doOnNext(i -> System.out.println("On Server: " + i)).toList()
			.toLocal()
                        .toBlocking()
                        .getFirst();

		System.out.println(all);
```

Sul server viene loggato:
```sh
On Server: QueuePoolEmiter-2 Hello World 1
On Server: QueuePoolEmiter-2 Hello World 2
On Server: QueuePoolEmiter-2 Hello World 3
On Server: QueuePoolEmiter-2 Hello World 4
On Server: QueuePoolEmiter-2 Hello World 5
On Server: QueuePoolEmiter-2 Hello World 6

```
Mentre sul client:
```sh
[QueuePoolEmiter-2 Hello World 1, QueuePoolEmiter-2 Hello World 2, QueuePoolEmiter-2 Hello World 3, QueuePoolEmiter-2 Hello World 4, QueuePoolEmiter-2 Hello World 5, QueuePoolEmiter-2 Hello World 6]

```

E' possibile eseguire anche le singole funzioni map e flatMap in maniera concorrente sia in locale che in remoto:

Di seguito la versione locale:

```java
List<String> all = MuskelProcessor
		    .from(1, 2, 3, 4, 5, 6)
		    .withContext(MuskelContext.builder().local().build())
		    .map(i -> Thread.currentThread().getName() + " Hello World "
						+ i, MuskelExecutor.DEFAULT_LOCAL)
		    .toList()
		    .toBlocking()
		    .getFirst();
System.out.println(all);
```

Il risultato è che il nome del thread che esegue la map cambia ad ogni invocazione:
```sh
[[default]-1 Hello World 1, [default]-2 Hello World 2, [default]-3 Hello World 3, [default]-4 Hello World 4, [default]-5 Hello World 5, [default]-6 Hello World 6]
```
La versione remota è molto simile:

```java
List<String> all = MuskelProcessor
			.from(1, 2, 3, 4, 5, 6)
			.withContext(MuskelContext.builder().client()
					.addAddress("localhost:5701").name("muskel")
					.password("password").build())
				.map(i -> Thread.currentThread().getName() + " Hello World "
						+ i, MuskelExecutor.DEFAULT_REMOTE)
			.toList()
			.toBlocking()
			.getFirst();
System.out.println(all);
```
Con il medesimo risultato ma stampando il nome dei thread remoti:
```sh
[cached11 Hello World 1, cached10 Hello World 2, cached8 Hello World 3, cached3 Hello World 4, cached13 Hello World 5, cached7 Hello World 6]
```

### Service Injection

Il seguente esempio è disponibile nella directory examples/ServiceInject e mostra come sia possibile definire dei servizi custom (esempio dao, servizi custom) in modo che vengano inizializzati in fase di startup del singolo nodo server. Per far ciò è necessario:


1) Creare un jar contenente i servizi desiderati che devono essere inizializzati con ```java @Configuration ``` di spring (vedi https://spring.io/). La classe annotata deve avere package it.reactive.muskel.server.*

La classe che implementa il servizio:

```java
public class MyCustomServiceImpl implements MyCustomService{

	@Override
	public String doExecute(String value) {
		return "Hello World " + value;
	}

}
```
La classe contenente la configurazione di spring

```java
package it.reactive.muskel.server.examples.config;

import it.reactive.muskel.examples.MyCustomService;
import it.reactive.muskel.examples.MyCustomServiceImpl;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyCustomServiceConfig {

	@Bean
	public MyCustomService createMyCustomService() {
		return new MyCustomServiceImpl();
	}
}
```

2) Unzippare il jar del server e copiare il jar contenente il servizio all'interno della cartella lib
```sh
$ unzip -q muskel-server-x.y.z.jar
$ cp /var/tmp/myplugin.jar lib/
$ java org.springframework.boot.loader.JarLauncher
```

Lato client, attraverso l'annotazione ```@MuskelInjectAware``` e  ```@Inject``` è possibile annotare i servizi la cui istanza deve essere iniettata nel momento in cui la funzione viene eseguita sul nodo server. Di seguito un esempio

```java
import it.reactive.muskel.context.MuskelInjectAware;
import javax.inject.Inject;


@MuskelInjectAware
public class MyInjectFuntion implements SerializableFunction<Integer, String> {

private static final long serialVersionUID = 1L;

@Inject
private MyCustomService myService;

@Override
public String apply(Integer t) {
      return myService.doExecute(String.valueOf(t));
}
}
```

Infine per utilizzare la funzione:
```java
List<String> results =  MuskelProcessor
			.from(1, 2, 3, 4, 5, 6)
			.withContext(
				MuskelContext.builder().client()
					.addAddress("localhost:5701").name("muskel")
					.password("password").build())
				.map(new MyInjectFuntion(), MuskelExecutor.DEFAULT_REMOTE)
				.toList()
                                .toBlocking()
                                .getFirst();
System.out.println(results);
```

Siccome è possibile che il servizio custom non sia stato configurato su tutte le istanze server, può essere necessario richiedere che la funzione venga eseguita in uno o più nodi specifici. 
Il nodo server può essere avviato (vedi parametri [[Configurazione Nodo Server]]) con una lista di gruppi esempio:

```sh
$ java -jar muskel-server-x.y.z.jar --groups=gruppo1,gruppo2,gruppo3
```

Lato client basta sostituire a ``` MuskelExecutor.DEFAULT_REMOTE ``` con ``` MuskelExecutor.buildRemote("gruppo1") ``` per eseguire l'operazione in un nodo qualunque fra quelli appartenenti al gruppo "gruppo1" oppure ``` MuskelExecutor.buildRemote("!gruppo1") ``` se si vuole eseguire la funzione su un nodo non appartenente al gruppo.