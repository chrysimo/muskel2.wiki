# Modalità esecuzione test
All'interno del progetto examples/Prime sono presenti alcuni junit test di esempio che, utilizzando un algoritmo di complessità quadratica, calcolano i numeri primi all'interno di un determinato range.
L'obiettivo del test non è quello di verificare la bontà dell'algoritmo bensì quella di calcolare quanto riesce a scalare il singolo programma aumentando la concorrenza.

Sono stati selezionati due tipi di programmi e, per ognuno di essi, è stato realizzato un jmeter test eseguito 10 volte con la seguente configurazione: single thread e 2,4,8,16 thread.

 
### Programma 1

Il primo metodo ```range``` genera lo stream di numeri e, per ognuno di essi la ```flatMap``` calcola se divisibile per uno dei primi n/2 numeri e genera un nuovo Stream vuoto o di un solo elemento. La funzione  ```flatMap``` di solito si usa per emettere un nuovo stream di dati; in questo caso ne emette 0 oppure 1.

La versione parallela differisce nella sola chiamata al metodo ```flatMap``` aggiungendo come parametro  ```MuskelExecutor.DEFAULT_LOCAL```

```java
long numbers = range(FROM, COUNT)
		.withContext(MuskelContext.builder().local().build())
	         .flatMap(i -> range(2, i / 2)
		// La computazione si ferma al primo numero per cui i % k == 0
		// -> quindi non primo
			.takeFirst(k -> i % k == 0)
		// defaultIfEmpty ritorna i se precedentemente non è
		// arrivato nulla. In questo caso quando il numero è primo
			.defaultIfEmpty(i)
	// Se alla flatMap arriva i vuol dire che era prima e
	// quindi lo elette usando just() altrimenti genera uno stream vuoto
			.flatMap(x -> x.equals(i) ? just(i) : empty()))
				// La count conta il numero di elementi presenti
		.count()).toBlocking().getFirst();
assertEquals(TOTAL, numbers);
```

La versione parallela è la seguente:

```java
long numbers = range(FROM, COUNT)
   .withContext(MuskelContext.builder().local().defaultPoolSize(POOLSIZE).build())
    .flatMap(i -> range(2, i / 2)
	   .takeFirst(k -> i % k == 0)
	   .defaultIfEmpty(i)
	   .flatMap(x -> x.equals(i) ? just(i) : empty()),MuskelExecutor.DEFAULT_LOCAL)
	.count().toBlocking().getFirst();
assertEquals(TOTAL, numbers);
```

Il calcolo parallelo non avviene su tutto il programma per per tutto ciò che è contenuto all'interno della prima ```flatMap```

### Programma 2 

Il primo metodo ```range``` genera lo stream di numeri e, per ognuno di essi la ```map``` calcola se divisibile per uno dei primi n/2 numeri generando null se non primo ed i viceversa. Il valore nullo viene cancellato dalla lista risultate attraverso la ```filter```.

La versione parallela differisce nella sola chiamata al metodo ```map``` aggiungendo come parametro  ```MuskelExecutor.DEFAULT_LOCAL```
```java
long numbers = range(FROM, COUNT)
		.withContext(MuskelContext.builder().local().build())
		.map(i -> range(2, i / 2)
		// La computazione si ferma al primo numero per cui i % k == 0
		// -> quindi non primo
			.takeFirst(k -> i % k == 0)
			// defaultIfEmpty ritorna i se precedentemente non è
			// arrivato nulla. In questo caso quando il numero è
			// primo
			.defaultIfEmpty(i)
			// Se alla map arriva i vuol dire che era prima e
			// quindi lo restituisce altrimenti ritorna null
			.map(k -> k.equals(i) ? k : null)
			.toBlocking().getFirst())
		// La filter rimuove tutti gli elementi = null	
		.filter(i -> i != null)
assertEquals(TOTAL, numbers);
```
La versione parallela è la seguente:

```java
long numbers = range(FROM, COUNT)
		.withContext(MuskelContext.builder().local().defaultPoolSize(POOLSIZE).build())
		.map(i -> range(2, i / 2)
			.takeFirst(k -> i % k == 0)
			.defaultIfEmpty(i)
			.map(k -> k.equals(i) ? k : null)
			.toBlocking().getFirst(),MuskelExecutor.DEFAULT_LOCAL)
		.filter(i -> i != null)
assertEquals(TOTAL, numbers);
```
# Test1

Calcolo dei numeri primi da 2 a 100000 con Programma 1

**Versione sequenziale (metodo ```sequentialFlatMapOnly()```)**
```sh
1444171399661,114304,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444171513985,112246,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444171626231,113233,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444171739465,113177,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444171852642,113477,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444171966120,113117,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172079238,113448,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172192689,113884,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172306573,113213,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172419787,113252,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```

**Risultato versione sequenziale**:
```sh
Avg: 113335 Min: 112246 Max: 114304
```
**Versione parallela (metodo ```parallelFlatMapOnly()```) con Thread pool = 2**

```sh
1444229643195,59453,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444229702666,57890,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444229760558,57823,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444229818384,57822,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444229876206,57807,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444229934015,57830,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444229991847,57880,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230049728,57698,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230107428,57660,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230165090,57324,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg: 57918 Min: 57324 Max: 59453
```
**Rapporto Avg Sequenziale/Parallelo = 1.95**


**Versione parallela (metodo ```parallelFlatMapOnly()```) con Thread pool = 4**
```sh
1444234085150,31840,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234117013,30615,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234147632,30424,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234178059,30558,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234208618,29927,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234238549,29726,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234268280,29841,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234298124,29826,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234327950,30044,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234357997,29724,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg: 30252 Min: 29724 Max: 31840
```
**Rapporto Avg Sequenziale/Parallelo = 3.75**


**Versione parallela (metodo ```parallelFlatMapOnly()```) con Thread pool = 8**
```sh
1444234711320,17432,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234728774,16220,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234745002,16517,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234761524,16542,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234778068,16547,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234794621,16681,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234811307,16477,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234827788,16737,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234844529,16737,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444234861271,16686,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg: 16657 Min: 16220 Max: 17432
```
**Rapporto Avg Sequenziale/Parallelo = 6.80**

**Versione parallela (metodo ```parallelFlatMapOnly()```) con Thread pool = 16**
```sh
1444236897677,10004,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236908501,9939,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236918512,9942,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236928459,9857,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236938536,9782,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236948325,9989,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236958315,9788,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236968105,9698,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236977805,9670,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236987477,9644,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg:  9831 Min:  9644 Max: 10004
```
**Rapporto Avg Sequenziale/Parallelo = 11.53**

# Test2

Calcolo dei numeri primi da 2 a 100000 con Programma 2

**Versione sequenziale (metodo ```sequentialMap()```)**
```sh
1444169981727,69177,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170050922,68982,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170119905,71208,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170191113,71177,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170262290,71373,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170333667,71259,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170404927,71128,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170476056,71135,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170547191,71461,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444170618652,71149,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```

**Risultato versione sequenziale**:
```sh
Avg: 70804 Min: 68982 Max: 71461
```
**Versione parallela (metodo ```parallelMap()```) con Thread pool = 2**

```sh
1444230351925,36972,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230388915,36312,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230425235,36335,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230461571,36323,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230497898,36560,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230534460,36262,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230570727,36315,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230607044,36378,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230643424,36464,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444230679889,36204,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg: 36412 Min: 36204 Max: 36972
```
**Rapporto Avg Sequenziale/Parallelo = 1.94**


**Versione parallela (metodo ```parallelMap()```) con Thread pool = 4**

```sh
1444233504337,19185,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233523542,18865,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233542421,18707,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233561130,18804,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233579938,18911,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233598852,19009,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233617866,18869,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233636737,18931,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233655670,18877,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444233674549,18814,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg: 18897 Min: 18707 Max: 19185 
```
**Rapporto Avg Sequenziale/Parallelo = 3.74**

**Versione parallela (metodo ```parallelMap()```) con Thread pool = 8**

```sh
1444236044906,10926,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236055855,10519,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236066376,10543,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236076921,10595,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236087518,10624,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236098147,10536,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236108686,10460,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236119150,10594,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236129749,10506,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444236140255,10527,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg: 10583 Min: 10460 Max: 10926 
```
**Rapporto Avg Sequenziale/Parallelo = 6.69**

**Versione parallela (metodo ```parallelMap()```) con Thread pool = 16**

```sh
1444237091008,7047,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237098376,6479,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237105160,6645,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237112114,6317,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237118735,6360,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237125504,6740,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237132647,6268,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237139217,6646,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237146164,6672,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444237153140,6609,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg:  6578 Min:  6268 Max:  7047
```
**Rapporto Avg Sequenziale/Parallelo = 10.76**


### Conclusioni
Prima di tutto è necessario ricordare che il tempo per calcolare un numero primo "basso" può avere un costo maggiore in modalità multithread che su single thread.

Come si può vedere dai risultati dei due programmi, il secondo ha prestazioni decisamente migliori ma un rapporto Avg Sequenziale/Parallelo peggiore rispetto al primo.

Il motivo è che la funzione ```flatMap``` ha un costo di gestione più elevato perché fatta per gestire n Stream asincroni che inviano i loro dati ad altrettanti ringbuffer. Tutto ciò ha un costo elevato per gestire, in questo caso, stream di 0 oppure 1 elemento. La ```flatMap```  non garantisce risultati ordinati e per questo scala meglio.

Dovendo tornare un solo risultato la ```map``` è probabilmente più indicata in questi esempi ed infatti ottiene prestazioni migliori ma paga in sincronizzazione per via dei risultati ordinati.

Ovviamente, essendo il risultato finale una count, non c'era bisogno di avere risultati ordinati...