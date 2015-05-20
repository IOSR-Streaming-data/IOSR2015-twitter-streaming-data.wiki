# 18.03.2015
### Zarys działania aplikacji
* analiza danych z Tweetera
* moduł ściąga tweety i je buforuje
* następny moduł odczytuje tweety z bufora, uruchamia map-reduce w celu obliczenia TFIDF,
* termy wraz ze wskaźnikiem TFIDF są zapisywane do bazy danych
* (istnieje prosta webaplikacja do odczytu tych danych)
* aplikacja napisana w scali

### Narzędzia ułatwiające prowadzenie projektu
* CI: Travis
* bug tracking: Huboard
* CD: CodeShip

### TODO (25.03.2015)
* zastanowić się i określić co system będzie robił (szczegółowo)
* zastanowić się jakie elementy (moduły) będą występowały w systemie, jak będzie wyglądała współpraca pomiędzy nimi, jakich technologii użyjemy
* jakie narzędzia zostaną wykorzystane w projekcie (testy, code review, CI itd.)

# 25.03.2015
### Przebieg spotkania
Źródło danych: Twitter
Przedstawienie koncepcji technologii:
* Akka
* Apache Kafka
* Apache Spark
* Apache Cassandra

Projekt ma aspekt typowo badawczy.


### TODO (15.04.2015)
 * poprawić dokumentację: spisać architekturę, wszystkie przypadki użycia!

# 29.04
Prezentacja prostej aplikacji, pobierającej Tweety i wykonująca na niej proste operacje

### TODO:
TODO:
* liczenie statystyki TF-IFD
* deployment na maszynie cyfronetu
* zapisywanie statystyki w bazie danych
* napisać testy jednostkowe i wydajnościowe


# 11.05 [SIUS]
Dostarczyć:
* diagram architektury, dokumentacja techniczna
* mini podrędznik uzytkownika
* dokumentacja procesowa: wymagania funkcjonalne, niefunkcjonalne, stos technologiczny
* link do repozytorium dla prowadzącego

Następne spotkanie 22.05, godz. 16.45

# 20.05 [IOSR]
Agenda:
 - przedstawienie postępu na podstawie diagramu
 - sprawdzić spark + cassandra dla liczby node'ów 1+1


TODO:
- integracja wszystkich części
- dokumentacja