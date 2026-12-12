# Utrulling og bidrag

## Utrulling

Nordly kjører som Docker-container på Render og bruker PostgreSQL hos Neon. Appen kjører ikke migreringer automatisk ved oppstart; databasen må være oppdatert før den nye appversjonen startes.

Før en produksjonssetting som endrer databasen:

1. Gå til GitHub Actions og kjør workflowen Production database migrations fra main.
2. Bruk GitHub-miljøet production og bekreft jobben når den ber om godkjenning.
3. Workflowen bygger valgt main-commit og kjører EF Core-migreringene. Den ruller ikke ut appen.
4. Når migreringene er ferdige, rull ut samme commit i Render.

Ikke legg tilkoblingsstrengen i repoet, logger eller chat. Se [utrullingsdokumentet](https://github.com/Khhashi/Nordly/blob/main/docs/DEPLOYMENT.md) for detaljer og første gangs oppsett.

## Bidra

1. Finn en eksisterende issue eller opprett en som beskriver endringen.
2. Lag en gren med et kort, beskrivende navn.
3. Gjør endringen og legg til tester for ny funksjonalitet.
4. Kjør relevante tester. Bruk bare en dedikert testdatabase.
5. Åpne en pull request som lenker til issuen.

Hold pull requests små og forklar hva som er endret og hvorfor. Oppdater dokumentasjonen når oppførselen endres. Alle GitHub Actions-sjekkene skal være grønne.

Forretningsregler hører hjemme i Nordly.Domain. Ikke legg hemmeligheter i Git. Betalingsflyt testes bare med Stripe testmodus. Se [bidragsguiden](https://github.com/Khhashi/Nordly/blob/main/CONTRIBUTING.md) og [testguiden](https://github.com/Khhashi/Nordly/blob/main/docs/TESTING.md) før du åpner en pull request.

## Rapportere sikkerhetsfeil

Ikke opprett en offentlig issue med detaljer om en sårbarhet. Følg [sikkerhetspolicyen](https://github.com/Khhashi/Nordly/blob/main/SECURITY.md).

Tilbake til [[Home]].