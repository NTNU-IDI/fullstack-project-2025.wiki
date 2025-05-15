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

***TESTING***