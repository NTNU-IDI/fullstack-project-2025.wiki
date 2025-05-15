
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

Backend har en test coverage på 59% (av metoder). Den totale test coverage backend er noe vanskelig å regne ut ettersom testcontainere ikke lar seg kjøre sammen, men bare individuelt. Testene er sjekket for å ikke teste overlappende og da ligger backend test coverage på 59%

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


Integrasjonstester er implementert for å teste at lagene i backend-applikasjonen jobber sammen. Det inkluderer da hele flyten fra endepunkt til database og tilbake igjen. Vi fikk ikke laget så mange integrasjonstester som vi hadde ønsket.
- Autentiseringsflyt: Bruker registerer seg og logger inn
- Bruker tester beskyttede endepunkter med og uten registrert bruker.

Service-klasser med avansert logikk ble testet for å sikre at funksjonalitet fungerer som ønsket. Slike tester er en blanding mellom enhetstester og integrasjonstester i og med at repository testes indirekte gjennom service enhetstestene. Her skulle vi gjerne hatt flere tester.
- CRUD-operasjoner for hendelser
- CRUD-operasjoner for lagre.