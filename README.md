# Stapsgewijze inleiding tot het Angular-framework

📖 **Lees de tutorial: [https://stahe.github.io/nl-angular-etape-par-etape-sept-2026/](https://stahe.github.io/nl-angular-etape-par-etape-sept-2026/)**

Deze cursus leert u hoe u met het framework [Angular](https://angular.dev) 22 een webapplicatie bouwt: een **single-page-applicatie** (SPA), waarvan de pagina's **in de browser** worden gerenderd op basis van JSON-gegevens van een server.

Hij sluit aan op de cursus [Stapsgewijze inleiding tot het webframework NestJS](https://stahe.github.io/nl-nestjs-html-sept-2026/), biedt een ander perspectief en volgt de structuur van de [Stapsgewijze inleiding tot het framework Vue.js](https://stahe.github.io/nl-vuejs-etape-par-etape-sept-2026/): dezelfde server, dezelfde pagina's, geschreven in de Angular-stijl.

| NestJS-cursus | Angular-cursus |
|---|---|
| de server genereert de HTML-pagina's (Handlebars) | de browser genereert de pagina's (Angular) |
| de browser toont wat hij ontvangt | de server levert alleen JSON |
| controllers, views, `res.render` | componenten, router, services |
| guards `JwtAuthGuard`, `RolesGuard` | router-guards (de server houdt zijn eigen bij) |
| woordenboeken gelezen door de server | woordenboeken aan de clientzijde (ngx-translate); de server levert alleen sleutels |
| flashbericht in een cookie | flashbericht in een signal-service |

De pagina's zelf blijven echter ongewijzigd: het zijn dezelfde als die van de applicatie **RdvMedecins**, die al met de andere frameworks is gepresenteerd.

## De aanpak: veel korte voorbeelden, daarna een casus

Omdat Angular uitgebreider is dan Vue.js, is de cursus opgebouwd rond **25 korte voorbeelden**, elk gericht op één enkel concept. Ze vormen samen één Angular-workspace: één enkele opdracht `npm install`, gevolgd door `npm start <voorbeeld>` om er een uit te voeren.

| Hoofdstuk | Inhoud | Voorbeelden |
|---|---|---|
| Aan de slag | een Angular-workspace, signals (`signal`, `computed`, `effect`, `linkedSignal`), templates (`@if`, `@for`, `@let`), gebeurtenissen, `ngModel`, door signals gestuurde formulieren, validatie, reactieve formulieren, pipes | 01–09 |
| Componenten | `input()`, `output()`, `model()`, content projection, levenscyclus, services en dependency injection, directives, bevestigingsvenster | 10–16 |
| Routing | de router, parameters, query, lazy loading, navigatie-guards | 17–18 |
| Observables en gedeelde toestand | RxJS (`debounceTime`, `switchMap`, `toSignal`), signal-services, `localStorage` | 19–20 |
| Internationalisering | ngx-translate: parameters, meervouden, datums, bedragen | 21 |
| De server: een blackbox | installatie van de JSON-server, zijn API, 48 voorbeelden met `curl` | – |
| Communiceren met de server | `HttpClient`, proxy van `ng serve`, `httpOnly`-cookie, interceptor, API-toegangslaag, `httpResource`, servergegenereerde fouten gekoppeld aan velden | 22–25 |

Elk voorbeeld wordt gepresenteerd met zijn volledige code, regel voor regel toegelicht, en een schermafbeelding van de uitvoering.

## De server: een blackbox

De server is de NestJS-server uit de vorige les, waarvan de controllers **JSON** teruggeven – dezelfde als voor de Vue.js-client. Deze les behandelt hem als een **blackbox**: we installeren hem, bestuderen zijn API en bevragen hem met `curl` – maar we hoeven zijn code niet te lezen (die is meegeleverd en toegelicht voor wie nieuwsgierig is).

- Alle fouten hebben hetzelfde formaat: `{ "statusCode": 409, "cle": "ERRORS. LOGIN_TAKEN", "params": {...}, "champs": {...} }` — vertaal**sleutels**, nooit echte tekst;
- authenticatie via een JWT-token in een `httpOnly` / `sameSite=strict`-cookie: het JavaScript aan de clientzijde ziet het token nooit;
- CSRF-bescherming: `sameSite`-cookie, en alle POST-verzoeken moeten in JSON zijn;
- een „testmodus" voor de CAPTCHA, zodat de API met `curl` kan worden bevraagd.


## De casus: de Angular-client van RdvMedecins

Een complete applicatie voor het **maken van afspraken bij een medische praktijk**, met **alle** bestanden (ongeveer 50) opgesomd en toegelicht.

- **Modern Angular**: standalone componenten, signals, change detection zonder zone.js, door signals gestuurde formulieren met eigen controls (`FormValueControl`), op aanvraag geladen pagina's.
- **Drie rollen**: `ADMIN` (beheert artsen en cliënten), `DOCTOR` (plant afspraken in en annuleert ze), `USER` (de patiënt: maakt afspraken voor zichzelf, beheert zijn account).
- **Privacy**: een patiënt ontvangt nooit de namen van andere patiënten – de server stuurt ze niet mee.
- **Volledige paginatoestand in de URL**: `/agenda?idMedecin=1&jour=2026-10-05&reserver=7` opent het boekingsvenster opnieuw na F5; de knoppen Vorige/Volgende werken.
- **Validatie aan de serverzijde**: formulieren tonen de door de API teruggegeven fouten onder elk veld; optimistische vergrendeling, dubbele namen, reeds gebruikte login, enz.
- **Sessie**: hersteld na F5 (`GET /api/auth/moi`); verlopen wordt op één plaats afgehandeld (een HTTP-interceptor, antwoord 401).
- **Frans / Engels**, vertaalde tabbladtitels, met het toetsenbord bedienbaar bevestigingsvenster, Bootstrap 5.
- **Uitrol**: de gecompileerde client wordt door de JSON-server zelf geserveerd (dezelfde origin, geen CORS).

## Technologieën

Angular 22.2 (standalone componenten, signals, door signals gestuurde formulieren, zoneless) · TypeScript 6.0 · Angular CLI · RxJS 7.8 · ngx-translate 18 · Bootstrap 5.3 · aan de serverzijde: NestJS 10 · TypeORM · MySQL 8 / MariaDB · Passport JWT · svg-captcha

## Vereisten

- Basiskennis van JavaScript (of TypeScript), HTML en het HTTP-protocol.
- Node.js 24 (of minstens 22.22.3), Visual Studio Code met de extensie Angular Language Service en een MySQL-server (bijv. Laragon onder Windows) voor de JSON-server. Installatie-instructies staan in de bijlagen van de cursus.

## Auteur

Deze cursus, de voorbeelden, de JSON-server en de casus zijn geschreven door **Claude**, de AI van [Anthropic](https://www.anthropic.com) (september 2026), in opdracht van **Serge Tahé**
