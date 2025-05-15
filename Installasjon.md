
kopier lenken og klon prosjektet i ønsket mappe på følgenede måte
***

`git clone https://github.com/NTNU-IDI/scrum-project-2025-idatt2106_2025_06.git`

***
### Starte Backend-applikasjonen
1. Naviger til backend mappen fra prosjektroten. 

     `cd backend`  

2. Opprett database med Docker (to alternativer)

   For å sette opp databasen må du ha **Docker Desktop installert og kjørende**.<br>
   Du kan deretter velge **én av følgende metoder**: 

   _Alternativ 1:_ Bruke Make

   - Oppretter databasen på nytt og fjerner eventuell gammel instans:<br>
   `make fresh`

   _Alternativ 2:_ Bruke Docker Compose manuelt

   - Starte databasen:<br>
   `docker compose up -d mysql`

   - Stoppe og fjerne databasen:<br>
   `docker compose down`

3. Bygg prosjektet med maven. ('-DskipTests' flagget hopper over å kjøre testene. Dette er grunnet en container feil som oppstår når flere testklasser kjøres. Hvis man likevel vil kjøre testene se steg 5.)

     `mvn clean install -DskipTests`


4. Kjør backend-applikajsonen med følgende kommando. 

     `mvn spring-boot:run`

5. Kjør backend-tester

Grunnet den tidligere nevnte container feilen må man kjøre testklassene hver for seg. Man kan kjøre de enkeltstående testklassene ved å bruke maven '-Dtest' flagget slik:
- `mvn test -Dtest=NavnPåTestKlasse`

Eksempel med en av prosjektets testklasser:
- `mvn test -Dtest=EventServiceTest`


### Starte Frontend-applikasjonen
1. Naviger tilbake til hovedmappa 

     `cd ..`  

2. Last ned dependencies
     
     `pnpm i`  


2. Kjør prosjektet på localhost

     `pnpm dev`