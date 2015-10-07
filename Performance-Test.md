# Modalità esecuzione test
All'interno del progetto examples/Prime sono presenti alcuni junit test di esempio che, utilizzando un algoritmo di complessità quadratica, calcolano i numeri primi all'interno di un determinato range.
L'obiettivo del test non è quello di verificare la bontà dell'algoritmo bensì quella di calcolare quanto riesce a scalare il singolo programma aumentando la concorrenza.

Sono stati selezionati due tipi di programmi e, per ognuna di essi è stato realizzato un jmeter test eseguito 10 volte per le seguenti modalità: single thread e 2,4,8,16 e 24 thread.

 
### Programma 1

Il primo metodo ```range``` genera lo stream di numeri e, per ognuno di essi calcola se divisibile per uno dei primi n/2 numeri utilizzando la funzione ```flatMap``` e genera un nuovo MuskelProcessor di un solo elemento o vuoto. La funzione  ```flatMap``` di solito si usa per emettere un nuovo stream di dati; in questo caso ne emetterà 0 oppure 1.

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

Il primo metodo ```range``` genera lo stream di numeri e, per ognuno di essi la ```map``` calcola se divisibile per uno dei primi n/2 numeri. 

Se si il numero viene escluso dalla lista risultante grazie all'uso della ```filter```.

La versione parallela differisce nella sola chiamata al metodo ```map``` aggiungendo come parametro  ```MuskelExecutor.DEFAULT_LOCAL```
```java
long numbers = range(FROM, COUNT)
		.withContext(MuskelContext.builder().local().build())
		.map(i -> range(2, i / 2)
			.takeFirst(k -> i % k == 0)
			.defaultIfEmpty(i)
			.map(k -> k.equals(i) ? k : null)
			.toBlocking().getFirst()).filter(i -> i != null)
		.count().toBlocking().getFirst();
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
**Versione parallela (metodo ```parallelFlatMapOnly()```) con Thread pool di 22**

```sh
1444172613867,8179,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172622070,7138,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172629214,7183,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172636401,7390,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172643797,7108,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172650908,7225,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172658135,7026,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172665167,6942,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172672114,7045,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444172679159,7073,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg:  7230 Min:  6942 Max:  8179
```

**Rapporto Avg Sequenziale/Parallelo = 15.67**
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
**Versione parallela (metodo ```parallelMap()```) con Thread pool di 22**

```sh
1444164271825,6250,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164278104,5546,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164283651,5729,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164289391,5665,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164295057,5589,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164300654,5490,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164306149,5601,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164311751,5736,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164317489,5684,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444164323175,5802,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg:  5709 Min:  5490 Max:  6250
```

**Rapporto Avg Sequenziale/Parallelo = 12.40**