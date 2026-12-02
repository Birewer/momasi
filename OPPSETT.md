# Momasi på Netlify – oppsett

Dette prosjektet er hele momasi.no: forsiden (Reisen), bestilling med bilder og Stripe-betaling, markedsplassen og en admin-side for dere.

## Hva ligger hvor

| Fil / mappe | Hva det er |
|---|---|
| `public/index.html` | Hele nettsiden |
| `public/admin.html` | Admin for Momasi: bestillinger, bilder, status og annonser (`momasi.no/admin.html`) |
| `netlify/functions/` | Serverdelen: bildeopplasting, betaling, Stripe-webhook, markedsplass og admin |
| `netlify/lib/shared.mjs` | **Prisene (fasit)** og felles kode |
| `netlify.toml` | Netlify-innstillinger |

Bestillinger, bilder og annonser lagres i **Netlify Blobs** (innebygd lagring – ingen egen database å sette opp).

---

## 1. Legg prosjektet på GitHub

1. Lag en ny, **privat** repo på github.com (f.eks. `momasi`).
2. Last opp alle filene i denne mappen (dra dem inn via «Add file → Upload files» på GitHub).

> Netlify sin «dra og slipp»-opplasting støtter ikke serverfunksjoner, derfor går vi via GitHub.

## 2. Koble til Netlify

1. Logg inn på app.netlify.com → **Add new project → Import an existing project → GitHub** → velg repoen.
2. Netlify leser innstillingene fra `netlify.toml`. Trykk **Deploy**.
3. Siden får en adresse som `noe-tilfeldig.netlify.app`. Bruk den til testing først.

## 3. Miljøvariabler (hemmeligheter)

I Netlify: **Project configuration → Environment variables → Add a variable**:

| Navn | Verdi |
|---|---|
| `STRIPE_SECRET_KEY` | Fra Stripe → Developers → API keys. Start med **testnøkkelen** (`sk_test_…`). |
| `STRIPE_WEBHOOK_SECRET` | Fra steg 4 (`whsec_…`) |
| `ADMIN_KEY` | Et langt passord dere finner på (minst 12 tegn). Brukes for å logge inn på `admin.html`. |

Etter at variablene er lagt inn: **Deploys → Trigger deploy → Deploy project**.

## 4. Stripe-webhook (så bestillingen markeres som betalt)

1. Stripe → **Developers → Webhooks → Add endpoint**.
2. URL: `https://DIN-SIDE.netlify.app/api/stripe-webhook` (senere `https://momasi.no/api/stripe-webhook`).
3. Hendelser: `checkout.session.completed` og `checkout.session.async_payment_succeeded`.
4. Kopier **Signing secret** (`whsec_…`) inn i `STRIPE_WEBHOOK_SECRET` i Netlify, og deploy på nytt.

Anbefalt i Stripe: **Settings → Customer emails → Successful payments** = på (kunden får kvittering), og **Settings → Personal details → Email notifications** for nye betalinger (dere får e-post).

## 5. Test hele flyten (testmodus)

1. Bestill på `…netlify.app` med testkortet **4242 4242 4242 4242**, en dato frem i tid og hvilken som helst CVC.
2. Sjekk at du kommer tilbake til «Takk, …!».
3. Åpne `…netlify.app/admin.html`, logg inn med `ADMIN_KEY` og se at bestillingen står som **betalt** med bilder.
4. Prøv også «Avbryt» hos Stripe – du skal komme tilbake til siste steg med alt utfylt.

## 6. Koble til momasi.no (Domeneshop)

1. Netlify → **Domain management → Add a domain** → `momasi.no` (legg også til `www.momasi.no`).
2. Domeneshop → **Mine domener → momasi.no → DNS-pekere**. Fjern de gamle Base44-pekerne og legg inn:
   - **A**, vert `@` (tom) → `75.2.60.5`
   - **CNAME**, vert `www` → `DIN-SIDE.netlify.app`
3. Vent (opptil et døgn). Netlify lager HTTPS-sertifikat automatisk.
4. Oppdater webhook-URL-en i Stripe til `https://momasi.no/api/stripe-webhook` (og nytt `whsec_…` hvis Stripe lager et nytt).

## 7. Gå live med ekte betaling

Når alt virker i testmodus: bytt `STRIPE_SECRET_KEY` til **live-nøkkelen** (`sk_live_…`), lag en webhook i **live-modus** også, oppdater `STRIPE_WEBHOOK_SECRET`, og deploy på nytt.

---

## Endre priser

Prisene står **to steder** og må være like:

1. `netlify/lib/shared.mjs` – fasiten serveren tar betalt etter (`PACKS`, `EXTRAS`, `UNFURNISHED`, `COND`).
2. `public/index.html` – det kunden ser (søk etter `prices: { hybel:` og `const COND`).

Serveren regner alltid totalen på nytt, så en feil i nettsiden kan aldri gi feil beløp hos Stripe – men kunden kan se en annen pris enn den som trekkes hvis de to ikke er like.

**Fortsatt plassholdere:** 1-roms og 2-roms-prisene, og tillegget for «Skittent» (300 kr) og «Veldig skittent» (700 kr).

## Admin (`/admin.html`)

- **Bestillinger:** kommende, ikke betalt, utført og alle. Trykk på en bestilling for kunde, adresser, pris og bilder. Endre status (betalt → planlagt → utført).
- «Ikke betalt» er kunder som gikk til Stripe men ikke fullførte – de kan ignoreres eller følges opp.
- **Annonser:** se og fjerne annonser på markedsplassen.

## Verdt å vite

- **Markedsplassen er åpen:** hvem som helst kan legge ut annonser. Det er en enkel spam-felle, men følg med i admin og fjern det som ikke hører hjemme der.
- **Personvern:** dere lagrer navn, adresser, telefon, e-post og bilder fra boliger. Lag en personvernerklæring (hva lagres, hvorfor, hvor lenge, hvem som har tilgang) og lenk til den fra siden før dere går live.
- **Bilder:** inntil 8 per rom, krympes automatisk i nettleseren før opplasting.
- **Store boliger og privatboliger** betales ikke på nett – kunden sender e-post til hei@momasi.no og får pris manuelt.
