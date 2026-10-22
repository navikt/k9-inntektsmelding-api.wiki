# Hvordan komme i gang

Her finner du informasjon om Nav sitt API for sykdom i familien, som inkluderer omsorgspenger, opplæringspenger,
pleiepenger for sykt barn og pleiepenger i livets sluttfase. Her beskrives hvordan Lønns- og Personalsystemer (LPS),
også kalt SluttbrukerSystem (SBS) kan koble seg til APIet.

[1. Forespørsel om inntektsmelding](https://github.com/navikt/k9-inntektsmelding-api/wiki/1.Forespørsel-om-inntektsmelding)
beskriver hvordan forespørsler opprettes av Nav når en arbeidstaker søker om omsorgspenger, opplæringspenger,
pleiepenger for sykt barn eller pleiepenger i livets sluttfase, samt hvordan man henter og lytter på nye forespørsler
via APIet eller Altinn Events.

[2. Inntektsmeldingen](https://github.com/navikt/k9-inntektsmelding-api/wiki/2.-Inntektsmeldingen) gir en oversikt over
selve inntektsmeldingen — hva den inneholder, hvordan den sendes inn og hentes ut via APIet.

[2a. Refusjonskrav for omsorgspenger](https://github.com/navikt/k9-inntektsmelding-api/wiki/2a.-Refusjonskrav-omsorgspenger)
beskriver hvordan arbeidsgiver kan sende inn refusjonskrav for omsorgspenger uten å ha mottatt en forespørsel fra Nav.

[2b. Inntekt](https://github.com/navikt/k9-inntektsmelding-api/wiki/2b.-Inntekt) beskriver hvordan du henter inntekten
som er rapportert til A-ordningen for en forespørsel, og gjennomsnittlig månedsinntekt.

[3. Lønnsinntekter](https://github.com/navikt/k9-inntektsmelding-api/wiki/3.-Lønnsinntekter) viser hvilke inntektstyper
fra A-ordningen som skal inngå i beregningsgrunnlaget for månedsinntekt etter Folketrygdloven § 8-28.

[4. Autentisering og autorisering](https://github.com/navikt/k9-inntektsmelding-api/wiki/4.-Autentisering-og-autorisering)
beskriver hvordan du registrerer systemet ditt i Altinn, oppretter systembruker og autentiserer deg mot APIet. Hvis du
allerede har satt opp en bruker for å konsumere sykepenger sitt inntektsmelding API, vil mye av prosessen være identisk.
Det som da er viktig å endre / legge til er scope for sykdom i familien inntektsmelding.

[Swagger dokumentasjon - Api for sykdom i familien](https://k9-inntektsmelding-api.ekstern.dev.nav.no/swagger/)

[Vilkår for bruk](https://github.com/navikt/k9-inntektsmelding-api/wiki/Vilkår-for-bruk)

### Base url:

Dev: https://k9-inntektsmelding-api.ekstern.dev.nav.no

Prod: https://k9-inntektsmelding-api.nav.no