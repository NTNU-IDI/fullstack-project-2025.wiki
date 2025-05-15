# Arkitektur

Strukturen til dette prosjektet følger en lagdelt struktur, hvor hvert lag har et spesifikt ansvarsområde. Pakke strukturen er organisert under navneområdet 'edu.ntnu.idatt2106.gr6.backend', noe som følger den valige konvensjonen for Kotlin-baserte Spring-boot prosjekter.

### Kilde filer
Lokalisert under 'src/main/kotlin'
Prosjektets kjerne logikk er organisert i pakker slik:

**controller:** Inneholder 'REST-controllers' som håndterer innkommende API forespørseler.

**service:** Inneholer business logikken til prosjektet.

**repository:** Inneholder klassene med grensesnitt til databasen.

**model:** Inneholder data modeller og entiteter brukt i prosjektet.

**DTOs:** Inneholder 'data tranfer objects' brukt til data overføring mellom lag.

**exception:** Inneholder exceptionshåndteringsklassene

**config:** Inneholder konfigurasjonsklassene.

**util:** Inneholder ulike hjelpeklasser.
