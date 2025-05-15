# Arkitektur

Strukturen i dette prosjektet følger en lagdelt arkitektur hvor hvert lag har et tydelig ansvarsområde. Pakke-strukturen er organisert under navneområdet  
`edu.ntnu.idatt2106.gr6.backend`, som følger vanlig konvensjon for Kotlin-baserte Spring Boot-prosjekter.

---

## 📂 Kildekode

Ligger under:  
`src/main/kotlin`

Prosjektets hovedlogikk er delt opp i følgende pakker:

- **`controller`**  
  Inneholder REST-kontrollere som håndterer innkommende API-forespørsler.

- **`service`**  
  Inneholder forretningslogikken til applikasjonen.

- **`repository`**  
  Inneholder grensesnitt og klasser for databasetilgang.

- **`model`**  
  Inneholder datamodeller og entiteter brukt i applikasjonen.

- **`DTOs`**  
  Inneholder "Data Transfer Objects" som benyttes for dataoverføring mellom lag.

- **`exception`**  
  Inneholder klasser for håndtering av unntak (exceptions).

- **`config`**  
  Inneholder konfigurasjonsklasser for applikasjonen.

- **`util`**  
  Inneholder ulike hjelpeklasser.

---

## 🚀 Applikasjonsstart

- **`BackendApplication.kt`**  
  Tjener som hovedinngangspunkt (entry point) for Spring Boot-applikasjonen.

---

## ⚙️ Ressurser

Ligger under:  
`src/main/resources`

- Inneholder konfigurasjonsfiler som **`application.properties`**.
- Database-migrasjonsskript ligger i egen mappe, for eksempel **`migrations`**.

---

## 🧪 Testklasser

Ligger under:  
`src/test/kotlin`

- Følger samme pakkestruktur som kildekoden for å sikre konsistens i testing.

---

## 📦 Byggeartefakter

- Output fra bygging og testing av prosjektet lagres i **`target`**-mappen.

---

## 🛠 Bygg og utrulling

- **Maven (`pom.xml`)** brukes til avhengighetsstyring og byggautomatisering.
- **Docker** er konfigurert med **`Dockerfile`** og **`docker-compose.yml`** for containerisering av applikasjonen og dens avhengigheter.
- **Makefile** er inkludert for å forenkle vanlige bygge- og utrullingstasks.
