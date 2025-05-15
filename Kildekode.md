# Dokumentasjon av kildekode

## Backend

Backend-delen av kildekoden er skrevet i Kotlin, og viktige klasser og metoder er dokumentert med KDoc. 
Det er per nå ikke satt opp noen automatisk generering av denne dokumentasjonen.

## Frontend

Frontend er utviklet i Vue og Tailwind CSS. Det er foreløpig lite kommentarer og dokumentasjon i frontend-delen av kildekoden, grunnet teamets fokus på funksjonalitet og rask utvikling. Vue-komponentene er likevel strukturert på en enkel måte med en script-del, og en template-del der CSS-kode forekommer direkte i template-delen.

## Spring boot

Prosjektet har et REST API, i form av Spring Boot, der det brukes Swagger for å dokumentere endepunktene. Det er for øyeblikket ikke lagt inn noen metode for å hente ut denne dokumentasjonen automatisk, men dette kan enkelt fikses ved å:
Oppdatere denne dependency-en i pom.xml:

`<dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.5.0</version> <!-- Check latest version -->
        </dependency>`


til <version>2.8.6</version>, og under authorizeHttpRequest i SecurityConfig.kt legge til:

`authorize.requestMatchers(
                    "/swagger-ui/",
                    "/v3/api-docs/**",
                    "/swagger-ui.html"
                ).permitAll()`

