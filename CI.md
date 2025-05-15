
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
Prosjektets teststrategi var tredelt: enhets- og integrasjonstesting av backend, komponenttesting av frontend, samt ende-til-ende-testing med Cypress. I frontend ble det utviklet komponenttester med en total statement coverage (stmts) på 79,8%. Dette indikerer at majoriteten av applikasjonens logiske flyt i komponentene ble testet gjennom enhetstester, særlig for brukergrensesnittets kjernelogikk. Likevel ble ikke alle planlagte komponenttester ferdigstilt.

Når det gjelder ende-til-ende-testing, ble Cypress brukt for å automatisere kritiske user stories, som for eksempel registrering, innlogging og å sjekke at vanlige brukere ikke får seg inn på admin/moderator sider. Det ble imidlertid ikke dekket alle planlagte Cypress-test scenarioer i løpet av utviklingen.
Det som ble dekt:
- Bruker kan kun logge inn med gyldig data
- Admin kan logge inn
- Vanlig bruker får seg ikke inn på admin sidene

### Backend

IntegrationTest
-AuthFlowTest/integrasjonstest: bruker flyten ved innlogging/registering. Den tester også beskyttede endepunkter med og uten bruker. Den tester kontroller, service og repository som trengs for å teste flyten.
-EventServiceTest/enhetstest og integrasjonstest: tester logikken i eventService klassen. I tillegg