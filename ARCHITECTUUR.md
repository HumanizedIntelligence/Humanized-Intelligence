# Architectuur en gegevensstromen

Laatst gecontroleerd: 2 januari 2027

Dit document beschrijft welke onderdelen van Humanized Intelligence statisch, lokaal of server-side werken. Het is bedoeld als onderhoudskaart; het bevat geen API-sleutels of andere geheimen.

## 1. Overzicht

| Laag | Verantwoordelijkheid | Technologie |
|---|---|---|
| Publieke kennisbank | Onderwerppagina's, dossiersamenvattingen, statische informatie | GitHub Pages |
| Hoofdpagina | Navigatie, intake-interface, lokale hulpmiddelen en Supabase-client | `index.html` |
| Navigatiegegevens | Categorieën en verwijzingen naar onderwerppagina's | `navigation/*.json` |
| Accounts en rollen | Aanmelden, eigen profiel en beheerdersrollen | Supabase Auth + `public.profiles` |
| Meldingen | Intake, status en dossiergegevens | `public.dossiers` |
| Artikelen | Beheer en publicatie van analyses | `public.articles` |
| Site-instellingen | Operatorstatus en voorbereidingsmodus | `public.site_config` |
| Akkoordregistratie | Serverwaargenomen IP, tijdstip, browser en verklaringversie | `public.access_consents` |
| Bewijsbestanden | Afgeschermde uploads en tijdelijke toegangslinks | Private Supabase Storage-bucket `evidence` |

Statische kennisbankpagina's horen in GitHub Pages. Ze hoeven niet naar Supabase te worden gekopieerd. Supabase is bedoeld voor gegevens die wijzigen, accounts, toegangscontrole, dossiers, artikelen, configuratie en private bestanden.

## 2. Databasetabellen

- **`profiles`** — koppelt een Supabase Auth-gebruiker aan een rol. Rollen worden server-side gecontroleerd; alleen de OWNER mag rolwijzigingen uitvoeren.
- **`dossiers`** — bevat meldingen, dossierstatus, metadata, accountkoppeling en verwijzingen naar bijlagen.
- **`articles`** — bevat concepten en gepubliceerde artikelen. Anonieme bezoekers kunnen uitsluitend gepubliceerde artikelen lezen.
- **`site_config`** — bevat `net_active` en `under_construction`. De operatorstatus is een handmatige indicator, geen echte uptime-meting.
- **`access_consents`** — bevat akkoordbewijzen. De tabel is niet rechtstreeks toegankelijk voor anonieme bezoekers of gewone accounts; de serverfunctie schrijft de registratie.
- **Storage `evidence`** — private opslag voor bijlagen. De bucket is niet publiek.
- **Storage `quarantine`** — private gereserveerde opslag. De huidige bestandscontrole verplaatst geen bestanden naar deze bucket.

Row Level Security staat aan op de applicatietabellen. De rechten zijn beperkt tot de handelingen die de website nodig heeft. De helpers `private.is_admin()` en `private.is_owner()` staan buiten de publiek bereikbare API.

## 3. Serverfuncties

### `register-access-consent`

- Accepteert de akkoordhandeling van een bezoeker zonder account; daarom staat JWT-verificatie voor deze functie uit.
- Controleert de toegestane website-origin, methode, akkoordactie en verklaringversie.
- Bepaalt het IP-adres aan de serverkant uit proxyheaders; een IP-adres uit de JSON-body wordt niet vertrouwd.
- Schrijft tijdstip, IP, user-agent, origin, verklaringversie, URL, teksthash en ontvangstnummer naar `public.access_consents`.
- Beperkt herhaalde verzoeken per IP.
- De database verwijdert akkoordregistraties ouder dan 24 maanden via een dagelijkse taak.

### `admin-dossiers`

- Vereist een geldige Supabase-gebruikerssessie.
- Controleert de rol in `public.profiles` voordat de serverfunctie met de service-role sleutel werkt.
- De service-role sleutel blijft uitsluitend in Supabase Edge Function secrets; hij staat niet in de browsercode.
- CORS is beperkt tot de officiële website en lokale ontwikkeladressen.
- Verwijderen en bulkacties zijn OWNER-only.

### `scan-evidence`

- Vereist een geldige ingelogde gebruikerssessie.
- Controleert dat het bestandspad bij de ingelogde gebruiker hoort.
- Haalt het bestand server-side op en vergelijkt de SHA-256-hash.
- Verplaatst of verwijdert geen bestanden.
- De functie voert **geen antiviruscontrole** uit. Een geslaagde hashcontrole betekent niet dat een bestand virusvrij is.

### `verify-pin`

Deze oude PIN-controle wordt niet meer door de website gebruikt. Het scherm-logboek staat alleen in de huidige browsersessie; wissen daarvan vereist nu een ingelogde beheerderssessie en een expliciete bevestiging. De oude functie geeft daarom HTTP 410 terug.

## 4. Rollen en toegangsmodel

| Rol | Toegang |
|---|---|
| Anonieme bezoeker | Kan, wanneer de voorbereidingsmodus uit staat, een melding indienen en een bijlage uploaden. Kan geen dossiers, profielen, akkoordregistraties of bewijsbestanden uitlezen. Kan gepubliceerde artikelen en openbare site-instellingen lezen. |
| Ingelogde gebruiker | Kan eigen profiel, eigen dossiers en eigen bestanden bekijken. Kan meldingen indienen. |
| ADMIN | Kan beheerfuncties gebruiken, dossiers beoordelen en artikelen beheren. Kan geen OWNER-only verwijder- of rolacties uitvoeren. |
| OWNER | Heeft OWNER-only beheeracties, waaronder verwijderen en het wijzigen van de voorbereidingsmodus zodra de juridische afronding gereed is. |
| `service_role` | Alleen server-side in Edge Functions; nooit in de browser. |

Storage-beleid beperkt lezen tot de eigenaar van een gekoppeld account en bevoegde beheerders. Opruimen van een mislukte upload is beperkt tot recente bestanden in de eigen accountmap of een willekeurige intake-map met een niet-raadbare dossiercode.

## 5. Gegevensstromen

1. **Akkoord:** browser → `register-access-consent` → `access_consents` → maximaal 24 maanden bewaren.
2. **Melding:** browserformulier → RLS-beveiligde dossierinsert → private bestandsopslag → dossierverwijzingen.
3. **Ingelogde bijlage:** browserupload → `scan-evidence` → server-side SHA-256-vergelijking → status `PENDING_AV`.
4. **Anonieme bijlage:** browserupload → lokale bestandstype-/grootte-/hashcontroles → status `PENDING_AV`; geen server-side antiviruscontrole.
5. **Beheer:** browser → `admin-dossiers` → JWT- en rolcontrole → server-side database-/Storage-actie.
6. **Artikelen:** beheerinterface → `articles` onder RLS → gepubliceerde artikelen zijn openbaar leesbaar.
7. **Site-instellingen:** browser leest `site_config`; beheerders kunnen de operatorstatus opslaan. De OWNER beheert de voorbereidingsmodus.

## 6. Wat bewust lokaal of statisch blijft

- De 50 ingebouwde hulpmiddelen verwerken invoer lokaal in de browser. Ze zijn geen live VirusTotal-, Shodan-, HIBP-, Maltego- of WHOIS-koppelingen.
- De grote kennisbank en openbare informatiepagina's blijven statische GitHub Pages-bestanden.
- TikTok-embeds worden pas geladen nadat een bezoeker daarvoor kiest. Externe RSS-links worden pas geopend na een klik.

Deze scheiding voorkomt dat iedere lokale analyse onnodig naar een server of externe aanbieder wordt gestuurd.

## 7. Huidige voorbereidingsstatus

De database-instelling `under_construction` staat aan. Daarom:

- is de openbare intake tijdelijk uitgeschakeld;
- zijn nieuwe accountregistratie en Google-accountkoppeling uitgeschakeld;
- blijft aanmelden bij bestaande accounts mogelijk;
- blijven openbare informatiepagina's en lokale hulpmiddelen beschikbaar;
- is de voorbereidingsmodus in de beheerinterface vergrendeld totdat de juridische afronding is gecontroleerd.

Dit is bewust: de juridische identiteit en het privacycontact van de verwerkingsverantwoordelijke ontbreken nog. Ook moeten de rechtsgronden en bewaartermijnen voor dossiers, accounts en bijlagen worden vastgesteld. De 24-maandentermijn geldt alleen voor akkoordregistraties.

## 8. Nog nodig vóór publieke ingebruikname

1. Vul de volledige juridische identiteit, het postadres en een rechtstreeks privacycontact in.
2. Leg de rechtsgrond en belangenafweging vast voor elke gegevenscategorie; beoordeel ook eventuele gegevens onder AVG-artikel 9 en 10.
3. Stel bewaartermijnen en verwijderprocedures vast voor dossiers, accounts en bewijsbestanden.
4. Controleer verwerkersovereenkomsten en eventuele internationale doorgiften.
5. Schakel in Supabase Auth de controle op gelekte wachtwoorden in als het projectplan dit ondersteunt.
6. Voer in een echte browser een volledige test uit van akkoord, bestaande login, accountregistratie na lancering, intake, upload, eigen dossierweergave en OWNER-beheer.
7. Configureer een echte antivirusdienst voordat bijlagen als malwarevrij mogen worden beschouwd. Tot die tijd blijft de status `PENDING_AV`.

## 9. Beveiligingsregels voor onderhoud

- Plaats nooit de Supabase service-role sleutel in `index.html`, JSON, README of andere clientbestanden.
- Geef nieuwe tabellen niet automatisch brede rechten aan `anon` of `authenticated`; begin met geen rechten en voeg alleen noodzakelijke grants en RLS-policies toe.
- Verander geen bestaande RLS-policy zonder de eigenaar-, beheerder- en anonieme toegang opnieuw te testen.
- Gebruik voor echte externe OSINT-integraties server-side Edge Functions en bewaar API-sleutels uitsluitend als Supabase secrets.
- Test destructieve wijzigingen eerst met een transactie of op een aparte omgeving.
