
## CI
CI-pipelinen inkluderer automatiserte tester som kjører ved hver pull request.

**Frontend:**
- Checkout: Henter nyeste versjon av koden.
- Node.js og pnpm-oppsett: Klargjør Node.js versjon 18.x og installerer pnpm.
- Cache: Gjenoppretter tidligere cachet dependencies basert på pnpm-lock.yaml.
- Installering av avhengigheter: Installerer frontend-avhengigheter uten å endre lock-filen.
- Enhetstester (Vitest): Kjører automatiserte enhetstester med Vitest.
- Resultathåndtering: Renser testresultatene for fargekoder og genererer en ren test-rapport.
- Rapportopplasting: Laster opp den rensede testrapporten som et artefakt for enklere gjennomgang.

**Backend**
- Setter env. variabler fra GitHub
- Installerer siste versjonen av JDK 21
- Bygger prosjektet med maven
- Kjører tester med maven
- Lagrer dependencies i cache

## TESTING
Prosjektets teststrategi var tredelt: enhets- og integrasjonstesting av backend, komponenttesting av frontend, samt ende-til-ende-testing med Cypress. 

I frontend ble det utviklet komponenttester med en total statement coverage (stmts) på 79,8%. Likevel ble ikke alle planlagte komponenttester ferdigstilt. Samtidig gir ikke tallene et helt nøyaktig bilde av faktisk testdekning. Flere filer og komponenter ble rapportert med 100 % dekning, til tross for at de ikke var inkludert i noen tester. Dette skyldes nok en svakhet i testoppsettet, hvor testverktøyet feilaktig inkluderte enkelte filer i coverage-rapporten uten at de faktisk ble kjørt i en test. 

Komponenttester som faktisk ble gjennomført:  
App.test.js  
EventCard.test.js  
EventForm.test.js  
EventView.test.js  
MarkerForm.test.js  
ProfileView.test.js  

Når det gjelder ende-til-ende-testing, ble Cypress brukt for å automatisere kritiske user stories, som for eksempel registrering, innlogging og å sjekke at vanlige brukere ikke får seg inn på admin/moderator sider. Det ble imidlertid ikke dekket alle planlagte Cypress-test scenarioer i løpet av utviklingen.
Det som ble dekt:
- Bruker kan kun logge inn med gyldig data
- Admin kan logge inn
- Vanlig bruker får seg ikke inn på admin sidene

### Backend

IntegrationTest
-AuthFlowTest/integrasjonstest: bruker flyten ved innlogging/registering. Den tester også beskyttede endepunkter med og uten bruker. Den tester kontroller, service og repository som trengs for å teste flyten.
-EventServiceTest/enhetstest og integrasjonstest: tester logikken i eventService klassen. I tillegg