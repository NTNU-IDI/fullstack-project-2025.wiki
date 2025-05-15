# Arkitektur

Applikasjonen benytter en **lagdelt arkitektur (n-layered architecture)** som deler systemet inn i logiske lag med klare ansvarsområder.  
Dette gir en strukturert, vedlikeholdbar og skalerbar løsning der hvert lag håndterer sitt domene.

## Oversikt over arkitektur

Systemet er bygget opp med følgende hovedlag:

### 1. API-lag (Controller)
Dette laget håndterer alle innkommende HTTP-forespørsler via REST API-er.  
Controller-klasser tar imot forespørselen, validerer input, og videresender den til service-laget.

- **Ansvar**: API-endepunkter og inputvalidering.
- **Pakke**: `controller`

### 2. Service-lag
Her ligger forretningslogikken.  
Service-laget behandler forespørsler fra controller-laget, utfører validering og koordinasjon, og kaller repository-laget for datatilgang.

- **Ansvar**: Forretningsregler, datavalidering, transaksjonskontroll.
- **Pakke**: `service`

### 3. Repository-lag
Repository-laget (Data Access Layer) har ansvar for å kommunisere med databasen gjennom JPA-repositories.

- **Ansvar**: Datatilgang og persistering.
- **Pakke**: `repository`

### 4. Modell-lag (Entity)
Modell-laget består av domenemodeller og JPA-entiteter som representerer tabellene i databasen.

- **Ansvar**: Datamodeller brukt i databasen.
- **Pakke**: `model`

## Støttelag og hjelpeklasser

I tillegg til hovedlagene benyttes følgende støttelag:

| Lag                               | Beskrivelse                                                  |
|------------------------------------|--------------------------------------------------------------|
| **DTO (Data Transfer Objects)**    | Brukt for overføring av data mellom API og service.          |
| **Exception-håndtering**           | Sentralisert håndtering av applikasjonsfeil.                 |
| **Config**                         | Konfigurasjon av sikkerhet, databaser, API-dokumentasjon osv. |
| **Util / Helpers**                 | Diverse hjelpeklasser og verktøyfunksjoner.                 |

---
