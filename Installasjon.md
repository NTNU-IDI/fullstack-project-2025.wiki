
kopier lenken og klon prosjektet i ønsket mappe på følgenede måte
***

`git clone https://github.com/NTNU-IDI/scrum-project-2025-idatt2106_2025_06.git`

***
### Starte Backend-applikasjonen
1. Naviger til backend mappen fra prosjektroten. 

     `cd backend`  

2. Opprett database gjennom docker
   * Make  
     setter opp database og river gammel instanse av databasen
  
     `make fresh`  

   * Docker compose  

     setter opp database  

     `docker compose up -d mysql`  

     river ned database  
     
     `docker compose down`  


2. Bygg prosjektet med maven. '-DskipTests' flagget hopper over å kjøre testene. Dette er grunnet en container feil som oppstår når flere testklasser kjøres. Hvis man likevel vil kjøre testene se steg 4.

     `mvn clean install -DskipTests`


3. Kjør backend-applikajsonen med følgende kommando. 

     `mvn spring-boot:run`

4. Kjør backend-tester


### Starte Frontend-applikasjonen
1. Naviger tilbake til hovedmappa 

     `cd ..`  

2. Last ned dependencies
     
     `pnpm i`  


2. Kjør prosjektet på localhost

     `pnpm dev`