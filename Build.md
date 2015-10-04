### Binari

Binari e informazioni sulle dipendenze Maven, Ivy, Gradle sono disponibili all'indirizzo http://search.maven.org.

Gradle:
```json
compile 'it.reactive.muskel:muskel-core:x.y.z'
```
Maven:

```xml
<dependency>
    <groupId>it.reactive.muskel</groupId>
    <artifactId>muskel-core</artifactId>
    <version>x.y.z</version>
</dependency>

```
Ivy:

```xml
<dependency org="it.reactive.muskel" name="muskel-core" rev="x.y.z" />

```

### Building
Per effettuare il checkout dei sorgenti di Muskel ed effettuare la build, digitare i seguenti comandi:


```sh
$ git clone git@github.com:chrysimo/muskel2.git
$ mvn clean install
```
Nella directory target del progetto server è disponibile, in un unico jar, l'applicazione demone da installare sul nodo del server