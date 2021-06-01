Jax 2021:

jaxworkshop2021@ewolff.com
eberhard.wolff@innoq.com

MicroService Wortkshop:

- MicroServices sind seperat deploybar und enkoppelt.
- Ubiquitous Language, gemeinsame Sprache für team,developer, domain experts und andere Teilnehmer, die einem bounded context gilt
- Bounded context: fachliche Grenze, besteht aus Model (code) und Ubiquitous Language

- ReplicaSet kümmert sich ein Pod neu zu starten.
- Deployment: Cluster/Yaml


Custer-API:


- Long-Term Support für Java 17.
- JUnit-Test mit AssertJ schreiben (assertThat), wie man gute Tests schreibt

- Single Point of Failure (monolite)

//  \u000d  hebt ein Kommentar aus....

JPA & Hibernate:

Hibernate wird als ein Blackbox bezeichnet (man würde nicht sehen was bei Hibernate intern passiert) und Performance Problemen.
Falsche Statement, zu viele Statement. Statistic Komponente (bremst die Anwendung), die bietet diese Informationen gesammelt und aggregiert (am Ende einer Transaktion)
hibernate.generate.statistics (generate_statistics) nur in der Entwicklung einschalten.
 Sortierung von Entity Eigenschaften im Java Code ist gut wie immer langsamer als auf Datenbankseitig
 Die Datenbanken sind seit zig Jahren optimiert worden.

SQL-Funktionen in Hibernate get mit function('name der Funktion', parameter), die Funktion muss im Dialikt rigestriert worden.
Hibernate interpritiert es den Rückgabetyp in Where-Clausel nicht select Clausel (hibernate 6 sollte es dann unterstützen)

Hibernate jpamodelgen (Meta-Model-Generator) typsichere Eigenschaft (JPA-Eigenschaft)
-typsicher
- refactoring ist einfacher

log4j.logger.org.hibernate.sql= true
log4j.logger.org.hibernate.stat= true (JPQL Statement, wie lange es gedauert hat, wieviele Zeilen zurück gekommen sind?)
 würde mehrere Zeilen zurück kommen, kann man Pagination mit Hibernate verwenden. (limit und Offsets close in SQL)
 das geht aber nicht im JPQL sonst den Query Interface setMaxResult und setFirstResult


Beziehungen in JPA und Hibernate:



- Tenant: Benutzergruppe (Hibernate händelt multitenant auf connectionsebene)
- View (Read-onlay) mit @Immutable und Setter-Methoden entfernen
- @Id @GeneratedValue UUID (primärschlüsel)
- Auditing (Dokumentieren wer wann was geändert hat), Hibernate-envers mit @Audited der Entitäten
envers klinkt sich in hibernate ein. envers bietet eine Api, wie man Daten (Zeitscheiben) holen kann 
- Schema Generierung reviewen und in Produktion bringen

Daten-Pattern: 
Problem: verteilte Transaktion über mehrere MicroServices, lieber eine locale Transaktion

Kafka Vorteile:
wenn MicroServices nicht da sind, dann ist UserInterface (UI) nicht komplett down
wenn man 30 MicroServices hat und würde ein neues hinzufügen, dan müssen nicht alle 
angepasst werden


- Jeder MicroService erhält ihre eigene Datenbank
- Problem: Daten müssen zwischen Services getauscht werden? 

(Read-Pattern)
- View Database
Es gibt ein OrderInfoService, was als Kafka-Consumer deklariert wird. liest aus zwei Kafka-Topics die Informationen (asynchron messagen wie Queue)
OrderInfoService ist es egal, wann, wie und von wem die Daten bereitgestellt werden. OrderInfoService hat keine Abhängigkeit zum anderen Datenbanken.


(Write-Pattern) debezium (message relay server) schreibt eine einem Kafka-Topic 
- Outbox-Pattern

- Saga-Pattern (nachteil ist Fehlerbahndlungen sollen gemacht werden)

