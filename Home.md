# Nordly

Velkommen til utviklerwikien for Nordly, en nettbutikk bygget med .NET 10, Razor Pages og PostgreSQL. Her finner du en rask vei inn i prosjektet og lenker til mer detaljert dokumentasjon.

> Nordly er en demo. Betalinger går kun gjennom Stripe testmodus. Ikke bruk ekte person- eller kortopplysninger.

## Kom i gang

- [[Lokal utvikling|Lokal-utvikling]] – start databasen, kjør appen og test endringer
- [[Arkitektur|Arkitektur]] – forstå lagene, ordrebehandlingen og viktige designvalg
- [[Utrulling og bidrag|Utrulling-og-bidrag]] – produksjonssetting, migreringer og pull requests

## Prosjektet kort fortalt

Kunden kan bla i varer, bruke handlekurven og betale med Stripe Checkout. En signert webhook og retur fra Stripe går gjennom samme ordrebehandler, slik at samme Checkout-økt ikke lager flere ordre. Innlogging skjer med engangskode på e-post.

| Område | Teknologi |
|---|---|
| Web | ASP.NET Core 10, Razor Pages |
| Forretningsregler | C# i Nordly.Domain |
| Lagring | PostgreSQL og Entity Framework Core |
| Betaling | Stripe Checkout, kun testmodus |
| E-post | Brevo API |
| Tester | NUnit og Playwright |
| Drift | Docker, Render og Neon |

## Dokumentasjon i kodebasen

- [README og lokal oppstart](https://github.com/Khhashi/Nordly#kjør-lokalt)
- [Arkitekturdokument](https://github.com/Khhashi/Nordly/blob/main/docs/ARCHITECTURE.md)
- [Testguide](https://github.com/Khhashi/Nordly/blob/main/docs/TESTING.md)
- [Utrullingsguide](https://github.com/Khhashi/Nordly/blob/main/docs/DEPLOYMENT.md)
- [Bidragsguide](https://github.com/Khhashi/Nordly/blob/main/CONTRIBUTING.md)
- [Sikkerhetspolicy](https://github.com/Khhashi/Nordly/blob/main/SECURITY.md)

## Viktige rammer

- Bruk kun Stripe-testnøkler (sk_test_).
- Legg hemmeligheter i User Secrets lokalt eller i miljøvariabler. Ikke legg dem i Git.
- Bruk bare en egen testdatabase til integrasjons- og nettlesertester.
- Nordly har ikke adminpanel eller lagerstyring.

Se [[Lokal utvikling|Lokal-utvikling]] for oppstart.