# Nordly

Velkommen til wikien for Nordly. Her finner du hjelp til å starte appen, forstå hvordan den er bygget og bidra til prosjektet.

> Nordly er en demo. Betalinger bruker bare Stripe testmodus. Ikke bruk ekte person- eller kortopplysninger.

## Start her

- [[Lokal utvikling|Lokal-utvikling]] – start appen på din maskin
- [[Arkitektur|Arkitektur]] – se hvordan appen er bygget
- [[Utrulling og bidrag|Utrulling-og-bidrag]] – legg ut appen eller bidra med endringer

## Hva gjør Nordly?

Nordly er en nettbutikk. Kunder kan se varer, bruke handlekurven og betale med Stripe Checkout. Nordly lagrer ikke samme ordre flere ganger hvis Stripe sender flere betalingsmeldinger. Kunder logger inn med en kode på e-post.

| Del | Teknologi |
|---|---|
| Nettside | ASP.NET Core 10 og Razor Pages |
| Regler for nettbutikken | C# i Nordly.Domain |
| Database | PostgreSQL og Entity Framework Core |
| Betaling | Stripe Checkout i testmodus |
| E-post | Brevo API |
| Tester | NUnit og Playwright |
| Drift | Docker, Render og Neon |

## Flere guider

- [README og oppstart](https://github.com/Khhashi/Nordly#kjør-lokalt)
- [Hvordan appen er bygget](https://github.com/Khhashi/Nordly/blob/main/docs/ARCHITECTURE.md)
- [Kjør testene](https://github.com/Khhashi/Nordly/blob/main/docs/TESTING.md)
- [Legg ut en ny versjon](https://github.com/Khhashi/Nordly/blob/main/docs/DEPLOYMENT.md)
- [Bidra til prosjektet](https://github.com/Khhashi/Nordly/blob/main/CONTRIBUTING.md)
- [Sikkerhet](https://github.com/Khhashi/Nordly/blob/main/SECURITY.md)

## Husk

- Bruk bare Stripe-testnøkler som starter med `sk_test_`.
- Lagre hemmeligheter i User Secrets eller miljøvariabler. Ikke legg dem i Git.
- Bruk en egen testdatabase når du tester.
- Nordly har ikke adminside eller lagerstyring.

Se [[Lokal utvikling|Lokal-utvikling]] for å starte appen.