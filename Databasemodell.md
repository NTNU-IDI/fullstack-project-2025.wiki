## Databasemodell
- Prosjektet benytter en relasjonsdatabase som datalagringsløsnig
- **Hovedidentiteter:** Databasens hovedidentiteter og relasjoenr kan sees i ER-diagrammet under.

## Design
- **Relasjonell modell** Bruker MYSQL med klassisk relasjonsmodell
- **Entitet-relasjon (ER) modell:** Databasemodellen er basert på en ER-modell hvor hovedentiteter og relasjoner mellom disse er tydelig definert.
- **Dataintegritet:** Bruk av fremmednøkler, constraints og datatyper for å sikre integritet og validitet.
- **Flyway migrering:** Endringer i databasemodellen håndteres gjennom versjonerte migrasjonsskript (Flyway).
- **Hovedidentiteter:** Databasens hovedidentiteter og relasjoenr kan sees i ER-diagrammet under.

## Migrasjonskontroll og versjonskontroll

- Bruker Flyway for databaseversjonering.
- Alle endringer og 'fixtures' i databasen defineres som SQL-skript/schemas under `src/main/resources/db/migration`.

## ER-diagram
ER-diagrammet viser kun tabller som er brukt i prosjektet. Ikke-ferdige/ubrukte tabeller vises ikke.


![ER-diagram](https://github.com/user-attachments/assets/bb7b48d2-29d8-4d7c-aa54-4f1e1d0d1d5b)
