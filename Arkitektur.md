# Hvordan Nordly er bygget

Nordly har tre .NET-prosjekter. Reglene for nettbutikken kan testes uten database, Stripe eller webserver.

| Prosjekt | Hva det gjør | Bruker |
|---|---|---|
| Nordly.Domain | Produkter, ordre, fraktregler og grensesnitt | Ingen andre Nordly-prosjekter |
| Nordly.Infrastructure | Lagring i PostgreSQL med Entity Framework Core | Nordly.Domain |
| Nordly.Web | Nettsider, handlekurv, innlogging, betaling og e-post | Nordly.Domain og Nordly.Infrastructure |

## Betaling og ordre

1. Nettsiden lager en Stripe Checkout-økt fra varene i handlekurven.
2. Stripe sender kunden tilbake til Nordly og sender en signert melding til appen.
3. Begge deler bruker samme ordrebehandler: `CheckoutOrderProcessor`.
4. En ordre lagres bare når betalingen er godkjent, og ordren ikke finnes fra før.
5. En unik databaseindeks hindrer at samme Stripe-økt lager flere ordre, også hvis to meldinger kommer samtidig.

Nordly bruker bare Stripe-testnøkler. Hvis lagringen feiler, får Stripe beskjed om å prøve igjen.

## Data og kundekonto

- PostgreSQL lagrer produkter, ordre og nyhetsbrevabonnementer.
- Entity Framework Core brukes til å endre databasetabellene.
- Innloggingskoder lagres som hash. De virker i 10 minutter og har et begrenset antall forsøk.
- Kunden kan bare se ordre som hører til den bekreftede e-postadressen.
- Demo-data, kontoer og ordre slettes etter 30 dager.

## Sikkerhet og drift

- Nøkler og passord lagres som miljøvariabler eller User Secrets, aldri i koden.
- Stripe kontrollerer at betalingsmeldingene er ekte.
- Content-Security-Policy begrenser hva nettleseren kan laste inn. Appen kan ikke vises inne i en annen nettside.
- Data Protection-nøkler lagres i PostgreSQL. Derfor virker innlogging og skjemaer også etter omstart.
- `/health` sjekker databasen. `/ping` svarer uten å koble til databasen.

Les [detaljert arkitekturdokumentasjon](https://github.com/Khhashi/Nordly/blob/main/docs/ARCHITECTURE.md) for diagrammer, data og hele flytene.

Tilbake til [[Home]].