# Utrulling og bidrag

## Legg ut en ny versjon

Nordly kjører som en Docker-app på Render. Databasen ligger hos Neon. Appen oppdaterer ikke databasen automatisk når den starter. Oppdater databasen før du legger ut en versjon som endrer den.

Slik gjør du det:

1. Åpne GitHub Actions og start **Production database migrations** fra `main`.
2. Velg miljøet `production` og godkjenn jobben når GitHub ber om det.
3. Jobben lager appen fra valgt commit og oppdaterer databasen. Den legger ikke ut appen.
4. Når jobben er ferdig, legg ut samme commit i Render.

Ikke legg databaseadressen i GitHub, logger eller chat. Les [utrullingsguiden](https://github.com/Khhashi/Nordly/blob/main/docs/DEPLOYMENT.md) for detaljer og første oppsett.

## Bidra til prosjektet

1. Finn en issue som passer, eller lag en ny som forklarer endringen.
2. Lag en gren med et kort navn som beskriver arbeidet.
3. Gjør endringen. Legg til tester når du lager ny funksjonalitet.
4. Kjør testene du trenger. Bruk bare en egen testdatabase.
5. Lag en pull request og lenk til issuen.

Hold pull requests små. Skriv hva du har endret og hvorfor. Oppdater dokumentasjonen hvis appen oppfører seg annerledes. Alle GitHub Actions-sjekkene skal være grønne før endringen slås sammen.

Legg regler for nettbutikken i Nordly.Domain. Ikke lagre hemmeligheter i Git. Test betalinger bare med Stripe testmodus. Les [bidragsguiden](https://github.com/Khhashi/Nordly/blob/main/CONTRIBUTING.md) og [testguiden](https://github.com/Khhashi/Nordly/blob/main/docs/TESTING.md) før du lager en pull request.

## Meld fra om sikkerhetsfeil

Ikke lag en offentlig issue med detaljer om en sikkerhetsfeil. Følg [sikkerhetspolicyen](https://github.com/Khhashi/Nordly/blob/main/SECURITY.md).

Tilbake til [[Home]].