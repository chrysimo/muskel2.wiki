All'interno dei Junit Test presenti nella classe LocalPrimeTest (examples/Prime) vi sono diversi esempi per il calcolo dei numeri primi che utilizzano Muskel2. Sono stati prese due versioni, ognuna in versione sequenziale e parallela; 


Programma 1 

Il primo metodo ```range``` genera lo stream di numeri e, per ognuno di essi la ```map``` calcola se divisibile per uno dei primi n/2 numeri. Se si il numero viene escluso dalla lista risultante grazie all'uso della ```filter```.

La versione parallela differisce nella sola chiamata al metodo map aggiungendo come parametro  ```MuskelExecutor.DEFAULT_LOCAL```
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


Modalità esecuzione test

Per ogni test eseguito è stato realizzato un jmeter test che avvia uno specifico metodo del junit test per 10 volte.

Test1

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

**Rapporto = 12.40**


Di questi esempi sono state presi due tipologie sequenziali e due parallele e, sono state messe a confronto
E' quindi stato realizzato uno script Jmeter che esegue i singoli metodi 10 volte 






contiene due versioni sequenziali e due versioni parallele, ho realizzato uno script jmeter che viene eseguito 10 volte per test