# Arkitektur

Nordly er delt i tre .NET-prosjekter. Retningen på avhengighetene gjør at forretningsreglene kan testes uten database, Stripe eller ASP.NET.

| Prosjekt | Ansvar | Avhenger av |
|---|---|---|
| Nordly.Domain | Produkter, ordre, fraktregler og grensesnitt | Ingen andre Nordly-prosjekter |
| Nordly.Infrastructure | PostgreSQL, Entity Framework Core og lagring | Domain |
| Nordly.Web | Razor Pages, handlekurv, innlogging, betaling og e-post | Domain og Infrastructure |

## Betalings- og ordrebehandling

1. Webappen oppretter en Stripe Checkout-økt fra handlekurvens varer.
2. Stripe sender kunden tilbake til Nordly og sender samtidig en signert webhook.
3. Begge inngangene bruker CheckoutOrderProcessor.
4. Behandleren lagrer en ordre bare hvis økten er betalt og den ikke allerede finnes.
5. En unik indeks på Stripe Checkout-økten hindrer doble ordre også ved samtidige forespørsler.

Nordly godtar bare Stripe-testnøkler. Hvis lagringen feiler, svarer webhooken med feil slik at Stripe kan prøve igjen.

## Data og kundekonto

- PostgreSQL lagrer produkter, ordre og nyhetsbrevabonnementer.
- Entity Framework Core håndterer skjemaendringer gjennom migreringer.
- Engangskoder til innlogging lagres som hash, utløper etter 10 minutter og har begrenset antall forsøk.
- Kunden ser bare ordre knyttet til den bekreftede e-postadressen sin.
- Demodata, kontoer og ordre ryddes etter 30 dager.

## Sikkerhet og drift

- Hemmeligheter kommer fra miljøvariabler eller User Secrets, ikke fra kodebasen.
- Stripe-webhooks signaturkontrolleres.
- Content-Security-Policy begrenser nettleserressurser, og appen hindrer visning i ramme.
- Data Protection-nøkler lagres i PostgreSQL slik at innlogging og skjemaer overlever omstarter.
- /health kontrollerer databasen. /ping svarer uten å vekke databasen.

Se [detaljert arkitekturdokument](https://github.com/Khhashi/Nordly/blob/main/docs/ARCHITECTURE.md) for systemdiagrammer, datamodell, fullstendige flyter og designbeslutninger.

Tilbake til [[Home]].