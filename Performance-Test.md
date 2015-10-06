# Modalità esecuzione test

All'interno dei Junit Test presenti nella classe LocalPrimeTest (examples/Prime) vi sono diversi esempi per il calcolo dei numeri primi che utilizzano Muskel2. Sono stati prese due versioni, ognuna in versione sequenziale e parallela;

Per ogni metodo junit è stato realizzato un jmeter test che viene eseguito 10 volte.

 


### Programma 1 

Il primo metodo ```range``` genera lo stream di numeri e, per ognuno di essi la ```map``` calcola se divisibile per uno dei primi n/2 numeri. Se si il numero viene escluso dalla lista risultante grazie all'uso della ```filter```.

La versione parallela differisce nella sola chiamata al metodo ```map``` aggiungendo come parametro  ```MuskelExecutor.DEFAULT_LOCAL```
```java
try (MuskelProcessor<Long> muskelProcessor = range(FROM, COUNT)
				.withContext(MuskelContext.builder().local().build())
				.map(i -> range(2, i / 2)
						.takeFirst(k -> i % k == 0)
						.defaultIfEmpty(i)
						.map(k -> k.equals(i) ? k : null)
						.toBlocking().getFirst()).filter(i -> i != null)
				.count()) {

			long numbers = muskelProcessor.toBlocking().getFirst();
			assertEquals(TOTAL, numbers);
			System.out.println(numbers);
		}
```

### Programma 2

Il primo metodo ```range``` genera lo stream di numeri e, per ognuno di essi la ```flatMap``` calcola se divisibile per uno dei primi n/2 numeri e genera un nuovo MuskelProcessor di un solo element

La versione parallela differisce nella sola chiamata al metodo ```flatMap``` aggiungendo come parametro  ```MuskelExecutor.DEFAULT_LOCAL```

```java
try (MuskelProcessor<Long> muskelProcessor = range(FROM, COUNT)
				.withContext(MuskelContext.builder().local().build())
				.flatMap(
						i -> range(2, i / 2)
                                                                .takeFirst(k -> i % k == 0)
								.defaultIfEmpty(i)
								.map(x -> x.equals(i) ? x : null))
				.filter(i -> i != null).count()) {

			long numbers = muskelProcessor.toBlocking().getFirst();
			assertEquals(TOTAL, numbers);
			System.out.println(numbers);

		}
```



# Test1

Calcolo dei numeri primi da 2 a 100000 con Programma 1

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


# Test2

Calcolo dei numeri primi da 2 a 100000 con Programma 2

**Versione sequenziale (metodo ```sequentialFlatMapAndMap()```)**
```sh
1444167070561,118335,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444167188916,115958,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444167304876,112771,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444167417648,112826,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444167530474,112456,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444167642932,112806,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444167755739,112588,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444167868329,112400,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444167980730,112733,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168093462,112072,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```

**Risultato versione sequenziale**:
```sh
Avg: 113494 Min: 112072 Max: 118335
```
**Versione parallela (metodo ```parallelFlatMapAndMap()```) con Thread pool di 22**

```sh
1444168431564,8248,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168439834,7265,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168447103,7199,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168454307,7295,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168461603,7204,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168468811,7012,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168475830,7027,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168482858,6984,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168489845,7038,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
1444168496884,7187,JUnit Request,1000,Test successful,Thread Group 1-1,text,true,0,1,1,0
```
**Risultato versione parallela**:
```sh
Avg:  7245 Min:  6984 Max:  8248
```

**Rapporto Avg Sequenziale/Parallelo = 14.35**

