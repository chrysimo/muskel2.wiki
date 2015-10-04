# Muskel2

Muskel2 è una libreria Java per il calcolo distribuito che implementa le specifiche  Reactive Streams (http://www.reactive-streams.org/). 

Requisiti:
* Java 1.8+
* Maven (per la sola compilazione)

[[Build]]



<code>getDataFromLocalMemory()		
.skip(10)		
.take(5)		
.map({ s -> return s + " transformed" })		
.forEach({ println "next => " + it })</code></pre></td>		
<td><pre><code>getDataFromNetwork()		
.skip(10)		
.take(5)		
.map({ s -> return s + " transformed" })		
.subscribe({ println "onNext => " + it })</code>