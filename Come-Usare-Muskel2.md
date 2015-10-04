## Esempi

I seguenti esempi mostrano come utilizzare la libreria Muskel2 per scrivere programmi in cui tutta o parte dell'elaborazione viene eseguita sul server.

Puoi trovare ulteriori esempi nella directory examples del progetto

### Esempio1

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
	     MuskelContext.builder().client()
		.addAddress("localhost:5701").name("muskel")
		.password("password").build())
	.executeOn(MuskelExecutor.DEFAULT_REMOTE)
	.map(i -> Thread.currentThread().getName() + " Hello World "+ i)
        .toList()
	.toLocal()
	.toBlocking()
	.getFirst();
```

```sh
[QueuePoolEmiter-2 Hello World 1, QueuePoolEmiter-2 Hello World 2, QueuePoolEmiter-2 Hello World 3, QueuePoolEmiter-2 Hello World 4, QueuePoolEmiter-2 Hello World 5, QueuePoolEmiter-2 Hello World 6]

```