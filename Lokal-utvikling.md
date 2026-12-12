# Kjør Nordly lokalt

Du trenger .NET 10 SDK og Docker.

## Start databasen

Kjør fra hovedmappen i repoet:

```bash
docker compose up -d
```

## Lagre databaseadressen

Lagre tilkoblingen som en User Secret for webappen:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=nordly;Username=postgres;Password=postgres" --project Nordly.Web
```

## Lag tabellene i databasen

Installer EF Core-verktøyet hvis du ikke har det:

```bash
dotnet tool install --global dotnet-ef --version 10.0.16
```

Kjør databasemigreringene:

```bash
ConnectionStrings__DefaultConnection="Host=localhost;Port=5432;Database=nordly;Username=postgres;Password=postgres" dotnet ef database update --project Nordly.Infrastructure --startup-project Nordly.Web
```

## Start appen

```bash
dotnet run --project Nordly.Web
```

## Stripe og e-post

Nordly starter også uten Stripe og Brevo. Da kan du ikke betale, logge inn med kode eller bruke nyhetsbrevet.

For å prøve disse funksjonene, lagre verdiene som User Secrets:

- `Stripe:SecretKey`: bruk bare en testnøkkel som starter med `sk_test_`.
- `Stripe:WebhookSecret`: hemmeligheten som Stripe bruker for å signere betalingsbekreftelser.
- `Email:BrevoApiKey` og `Email:FromAddress`: brukes til å sende e-post med Brevo.

Ikke legg nøkler i koden, Wiki-en eller commits. Utenfor Development må begge Stripe-verdiene være satt.

## Kjør testene

```bash
dotnet test
```

Noen tester trenger PostgreSQL eller Chromium. De hoppes over hvis du ikke har satt dem opp. Følg [testguiden](https://github.com/Khhashi/Nordly/blob/main/docs/TESTING.md) for å kjøre alle testene.

Lag en egen testdatabase. Bruk aldri produksjonsdatabasen til testing.

Tilbake til [[Home]].