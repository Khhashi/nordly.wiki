# Lokal utvikling

Denne siden viser hvordan du starter Nordly lokalt. Forutsetter .NET 10 SDK og Docker.

## 1. Start PostgreSQL

Kjør i rotmappen til repoet:

    docker compose up -d

## 2. Sett lokal tilkobling

Lagre tilkoblingen som User Secret for webprosjektet:

    dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=nordly;Username=postgres;Password=postgres" --project Nordly.Web

## 3. Opprett databasetabellene

Installer EF Core-verktøyet hvis du ikke har det:

    dotnet tool install --global dotnet-ef --version 10.0.16

Kjør migreringene mot den lokale databasen:

    ConnectionStrings__DefaultConnection="Host=localhost;Port=5432;Database=nordly;Username=postgres;Password=postgres" dotnet ef database update --project Nordly.Infrastructure --startup-project Nordly.Web

## 4. Start appen

    dotnet run --project Nordly.Web

## Stripe og e-post lokalt

Appen kan starte uten Stripe og Brevo. Da er betaling, passordfri innlogging og nyhetsbrev slått av. Hvis du vil prøve dem, legg disse verdiene i User Secrets:

- Stripe:SecretKey – bruk kun en testnøkkel som starter med sk_test_
- Stripe:WebhookSecret – signaturhemmeligheten fra Stripe CLI eller testoppsettet
- Email:BrevoApiKey og Email:FromAddress – e-post via Brevo

Ikke legg nøkler i kildekoden, wiki-sider eller commits. Utenfor Development kreves begge Stripe-verdiene.

## Tester

Enkle tester kan kjøres slik:

    dotnet test

Tester som trenger PostgreSQL eller Chromium hoppes over hvis testoppsettet mangler. For å kjøre hele pakken, opprett en egen testdatabase og følg [testguiden](https://github.com/Khhashi/Nordly/blob/main/docs/TESTING.md). Bruk aldri produksjonsdatabasen som testdatabase.

Tilbake til [[Home]].