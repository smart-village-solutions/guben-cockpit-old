# Content Gateway API

Stand: 12. November 2026; abgeglichen mit `content-gateway/src/app.ts` und den Shared Contracts.

Diese Referenz beschreibt die oeffentliche Content-API
des Guben Cockpits. Sie ist fuer das Web-Frontend und fuer externe Anwendungen
gedacht, die dieselben veroeffentlichten Inhalte abrufen moechten.

Die API ist kein Schreib- oder Verwaltungszugang. Insbesondere sind die
PostgREST-, SVA-Mainserver-GraphQL- und OAuth-Schnittstellen interne Upstreams
und duerfen nicht direkt verwendet werden.

## Basis und Zugriff

Produktive Basis-URL:

```
https://cockpit-api.guben.de
```

Im Produktionspfad nimmt der Webserver unter dieser Adresse die Anfragen entgegen und leitet `/api/content/*` an das interne Content-Gateway weiter. Der Gateway-Container hat im Produktions-Compose keinen veroeffentlichten Host-Port.

Alle Content-Endpunkte beginnen mit `/api/content`. Inhaltsabrufe verwenden
`GET`; die Uebersetzungsfunktion verwendet `POST /api/content/translate`.
Browser duerfen `OPTIONS` fuer CORS-Preflights verwenden. Aktuell ist
keine Authentifizierung vorgesehen und der Gateway-CORS-Handler laesst
browserseitige Aufrufe von beliebigen Origins zu.

Die Schnittstelle liefert ausschliesslich veroeffentlichte oeffentliche
Inhalte. Sie ist nicht als Ersatz fuer eine Admin- oder Import-API geeignet.
Es gibt derzeit weder eine zugesicherte API-Version im URL-Pfad noch ein
Rate-Limit im Gateway. Anwendungen sollen deshalb nur dokumentierte Felder
auswerten, Timeouts setzen und bei Bedarf ihre Abrufe selbst drosseln.

Beispiel:

```bash
curl --fail --silent \
  'https://cockpit-api.guben.de/api/content/public?lang=de'
```

## Gemeinsame Regeln

### Sprache

Die sprachabhaengigen Endpunkte akzeptieren `lang` als zweistelligen
Sprachcode, zum Beispiel `de`, `en` oder `pl`. Fehlt der Parameter, verwendet
das Gateway zuerst die erste Sprache aus `Accept-Language`, anschliessend die
Server-Standardsprache (derzeit `de`). Ungueltige Sprachwerte fallen ebenfalls
auf diese Standardsprache zurueck.

### Paginierung

`pageNumber` und `pageSize` sind positive ganze Zahlen. Nicht angegebene Werte
werden pro Endpunkt vorbelegt. `pageSize` darf hoechstens `100` sein.

### Antworten und Vertraege

Erfolgreiche Antworten sind JSON. Die maschinenlesbare Referenz der
Response-Felder ist die gemeinsam von Frontend und Gateway verwendete
[Zod-Vertragsdatei](../shared/public-content/contracts.ts). Die dort
exportierten `*Schema`-Definitionen sind normativ; die folgende Tabelle ordnet
sie den Endpunkten zu.

| Methode und Pfad | Zweck | Antwortvertrag |
| --- | --- | --- |
| `GET /api/content/public` | Gebuendelter Einstieg fuer lokal strukturierte Start- und Mein-Guben-Inhalte; ohne Events und Booking | `publicContentBundleSchema` |
| `GET /api/content/home` | Startseite mit SEO, Hero und Dashboard-Vorschau | `homeContentSchema` |
| `GET /api/content/dashboard` | Vollstaendige Dashboard-Dropdowns und Tabs | `dashboardContentSchema` |
| `GET /api/content/projects` | Regulare Projektliste | `projectsContentSchema` |
| `GET /api/content/featured-projects` | Hervorgehobene Projekte | `featuredProjectsContentSchema` |
| `GET /api/content/featured-projects/:id` | Detail eines hervorgehobenen Projekts | `featuredProjectDetailContentSchema` |
| `GET /api/content/events` | Terminliste | `eventsContentSchema` |
| `GET /api/content/events/:id` | Termindetail | `eventDetailContentSchema` |
| `GET /api/content/pois` | Liste oeffentlicher Orte/POIs | `poisContentSchema` |
| `GET /api/content/pois/:id` | POI-Detail | `poiDetailContentSchema` |
| `GET /api/content/map` | Karteninhalt und Seitentexte | `mapContentSchema` |
| `GET /api/content/footer` | Footer-Inhalte | `footerContentSchema` |
| `GET /api/content/booking-tenants` | Oeffentliche Booking-Tenant-IDs | `bookingTenantsContentSchema` |
| `GET /api/content/booking/faqs` | Sprachabhaengige Booking-FAQs | `bookingFaqsContentSchema` |

`/api/content/public` ist die beste Wahl, wenn eine Anwendung nur die
gebuendelten lokalen Inhalte benoetigt. Die darin enthaltenen Dashboard-Karten
sind unter `home.cards` flach strukturiert. Fuer die vollstaendige Dropdown-
und Tab-Navigation sind `/home` und `/dashboard` zu verwenden.

## Content-Endpunkte

### Gebuendelte, Seiten- und Layout-Inhalte

| Endpoint | Query-Parameter | Hinweise |
| --- | --- | --- |
| `GET /api/content/public` | `lang` optional | Ein Request fuer das lokale Content-Bundle; keine Events oder Booking-Daten. |
| `GET /api/content/home` | `lang` optional | Startseiteninhalt einschliesslich SEO-Metadaten. |
| `GET /api/content/dashboard` | `lang` optional | Dropdowns, Tabs und Informationskarten. |
| `GET /api/content/map` | `lang` optional | Kartenbezogene Inhalte. |
| `GET /api/content/footer` | `lang` optional | Sprachabhaengige Footer-Inhalte. |
| `GET /api/content/booking-tenants` | keine | Liefert nur die fuer die Buchungsintegration benoetigten oeffentlichen Tenant-IDs. |
| `GET /api/content/booking/faqs` | `lang` optional | FAQ-Eintraege fuer die angeforderte Sprache. |

### Projekte

`GET /api/content/projects` akzeptiert:

| Parameter | Typ | Standard | Beschreibung |
| --- | --- | --- | --- |
| `lang` | Sprachcode | Sprachregel oben | Sprache der Inhalte. |
| `pageNumber` | positive Ganzzahl | `1` | Einsbasierte Seitennummer. |
| `pageSize` | positive Ganzzahl, max. `100` | `12` | Eintraege pro Seite. |

Beispiel:

```bash
curl --fail --silent \
  'https://cockpit-api.guben.de/api/content/projects?lang=de&pageNumber=1&pageSize=12'
```

Hervorgehobene Projekte sind eine separate, nicht paginierte Sammlung:

```text
GET /api/content/featured-projects?lang=de
GET /api/content/featured-projects/{id}?lang=de
```

`{id}` muss eine nicht leere ID sein. IDs aus der Listenantwort sollen
unveraendert und URL-kodiert in der Detail-URL eingesetzt werden.

### Termine

`GET /api/content/events` akzeptiert folgende Parameter:

| Parameter | Typ | Standard | Beschreibung |
| --- | --- | --- | --- |
| `lang` | Sprachcode | Sprachregel oben | Sprache der Inhalte. |
| `pageNumber` | positive Ganzzahl | `1` | Einsbasierte Seitennummer. |
| `pageSize` | positive Ganzzahl, max. `100` | `25` | Eintraege pro Seite. |
| `title` | String | — | Titel-Such- bzw. Filterwert. |
| `category` | String | — | Kategorie-Filterwert. |
| `startDate` | String | — | Startdatum-Filter; das Format wird an den Content-Upstream weitergegeben. |
| `endDate` | String | — | Enddatum-Filter; das Format wird an den Content-Upstream weitergegeben. |
| `sortBy` | String | — | Sortierfeld des Event-Upstreams. |
| `ordering` | String | — | Sortierrichtung des Event-Upstreams. |
| `distance` | Zahl | — | Distanz-Filterwert des Event-Upstreams. |

`events.categories` enthaelt die aktiven Kategorien des TMB-Veranstaltungskalenders
aus dem Mainserver-Katalog auch dann, wenn aktuell kein sichtbares Event zugeordnet
ist. Kategorien sichtbarer Events ausserhalb dieses Katalogs bleiben ebenfalls
auswaehlbar. Die Auswahl verwendet die Katalog-ID; beim Filtern werden
quellbedingte Unterschiede der Kategorie-IDs ueber den Kategorienamen
abgeglichen. `events.totalCount` zaehlt alle Treffer vor der Pagination,
`events.results` nur die aktuelle Seite.

Beispiel:

```bash
curl --fail --silent \
  'https://cockpit-api.guben.de/api/content/events?lang=de&pageNumber=1&pageSize=25'
```

Ein Detail wird ueber die ID aus dem Listenresultat abgefragt:

```text
GET /api/content/events/{id}?lang=de
```

### Event-Bilder und optionale Metadaten

`event.images` bleibt ein Array (ohne Bilder: `[]`). Der SVA-Mainserver-Mapper
übernimmt `mediaContents` in Quellreihenfolge und verwirft Einträge ohne valide,
absolute HTTP(S)-Bild-URL. `thumbnailUrl`, `previewUrl` und `originalUrl` verwenden
aktuell dieselbe Quell-URL. Die optionale `description` übernimmt die getrimmte
`sourceUrl.description`; ältere Payloads ohne dieses Feld bleiben gültig.
Karte und Detailseite verwenden die Beschreibung als Alternativtext, sonst den
Eventtitel. Die Detailgalerie zeigt eine vorhandene Beschreibung zusätzlich als
Bildbeschriftung. Beschreibung und Beschriftung werden als Text ausgegeben.

Leere Ortsangaben erzeugen keinen Standortblock; der Mapper ersetzt einen
fehlenden Ortsnamen nicht durch den Eventtitel. Leere Kategorien und optionale
Teilnahme-, Veranstalter-, Kontakt-, Preis- oder Quellenangaben erzeugen keine
entsprechenden Detailblöcke. Ticket- und Kontakt-Weblinks werden im Mapper auf
absolute HTTP(S)-URLs beschränkt.

### Orte (POIs)

`GET /api/content/pois` akzeptiert ausschliesslich die folgenden Parameter;
unbekannte Parameter werden mit `400` abgewiesen.

| Parameter | Typ | Standard | Beschreibung |
| --- | --- | --- | --- |
| `lang` | Sprachcode | Sprachregel oben | Sprache der Inhalte. |
| `search` | String, max. 200 Zeichen | — | Freitextsuche. |
| `categoryIds` | String oder mehrfacher Parameter | leer | Kategorie-IDs, zum Beispiel `categoryIds=1,2` oder `categoryIds=1&categoryIds=2`. |
| `location` | String, max. 200 Zeichen | — | Ortsfilter. |
| `radius` | positive Zahl, max. `500` | — | Suchradius. |
| `sort` | `name` oder `updatedAt` | `name` | Sortierfeld. |
| `direction` | `asc` oder `desc` | `asc` | Sortierrichtung. |
| `pageNumber` | positive Ganzzahl | `1` | Einsbasierte Seitennummer. |
| `pageSize` | positive Ganzzahl, max. `100` | `12` | Eintraege pro Seite. |

Beispiel:

```bash
curl --fail --silent \
  'https://cockpit-api.guben.de/api/content/pois?lang=de&categoryIds=6186,6187&sort=updatedAt&direction=desc&pageNumber=1&pageSize=12'
```

Ein POI-Detail wird ueber die ID aus dem Listenresultat abgefragt:

```text
GET /api/content/pois/{id}?lang=de
```

## Uebersetzungsfunktion

`POST /api/content/translate` ergaenzt fehlende Uebersetzungen oeffentlicher Buchungstexte. Der Endpunkt veraendert keine Inhalte im Mainserver.

```json
{"q": ["Oeffnungszeiten"], "target": "en"}
```

`target` ist `de`, `en` oder `pl`. Das Gateway akzeptiert bis zu 100 Texte mit jeweils hoechstens 20.000 Zeichen; das Frontend sendet Batches von hoechstens 20 Texten. Weitere Body-Felder werden abgewiesen. Die Antwort ist `{ "translatedText": ["..."] }` in Eingabereihenfolge. Solange eine Uebersetzung fehlt, wird der Originaltext geliefert und die Uebersetzung im Hintergrund vorbereitet. Ungueltige Bodies erhalten `400` mit `{ "error": "Invalid translation request" }`, abweichend vom Fehlervertrag der Content-Abrufe. Details: [automatische Inhaltsuebersetzung](automatic-content-translation.md).

Content-Antworten tragen `X-Translation-Pending: 1|0`. Bei `1` werden sie mit `Cache-Control: no-store` ausgeliefert; das Frontend wiederholt betroffene Abrufe alle 1,5 Sekunden bis `0`. Der Header ist fuer CORS-Clients freigegeben.

## Fehlerantworten

Bei Validierungsfehlern, nicht gefundenem Inhalt und Upstream-Fehlern liefert
das Gateway einen JSON-Body nach `gatewayErrorSchema`:

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "...",
    "upstream": "gateway",
    "retryable": false,
    "requestId": "..."
  }
}
```

| HTTP-Status | Bedeutung |
| --- | --- |
| `200` | Erfolgreiche Anfrage. |
| `400` | Ungueltiger Body der Uebersetzungsfunktion. |
| `404` | Ein angefordertes Detail existiert nicht oder ist nicht oeffentlich. |
| `500` | Nicht erwarteter Gateway-Fehler; derzeit auch bei einer vom Gateway abgewiesenen Query-Validierung. |
| `502` | Ein Upstream lieferte eine fachlich oder technisch nicht verwertbare Antwort. |
| `503` | Ein erforderlicher Upstream ist nicht verfuegbar oder der Upstream-Request lief in ein Timeout. |

`code` ist einer von `UPSTREAM_TIMEOUT`, `UPSTREAM_UNAVAILABLE`,
`INVALID_UPSTREAM_PAYLOAD`, `NOT_FOUND` oder `INTERNAL_ERROR`. `upstream`
identifiziert `postgrest`, `smartvillage` oder `gateway`; `requestId` sollte
bei einer Betriebsanfrage immer mitgegeben werden.

## Betriebsendpunkte

Diese Endpunkte sind fuer Monitoring und Betrieb bestimmt, nicht fuer normale
Content-Integrationen:

| Endpoint | Antwort / Zweck |
| --- | --- |
| `GET /health` | Liveness und aktiver Content-Source-Modus. |
| `GET /health/live` | Reine Liveness-Pruefung. |
| `GET /health/ready` | Readiness des Gateways einschliesslich PostgREST und SVA Mainserver; bei nicht bereitem Dienst `503`. |
| `GET /metrics` | Prometheus-Textformat mit Request-Latenzen und Upstream-Fehlerzaehlern. |

## Kompatibilitaet und Cache

Die Response-Vertraege werden im Repository durch gemeinsame Laufzeit-Schemas
validiert. Aenderungen an `shared/public-content/contracts.ts` und dieser
Referenz sollen gemeinsam reviewed werden.

SVA-Mainserver-Content wird pro Gateway-Prozess zwischengespeichert: erfolgreiche
Antworten sind vier Minuten frisch; die zusaetzlichen Event- und POI-Caches
koennen Aenderungen normalerweise nach etwa fuenf Minuten sichtbar machen. Bei
einem fehlgeschlagenen Refresh kann die letzte fachlich gueltige Antwort bis zu
24 Stunden ab ihrer letzten Validierung weiter ausgeliefert werden. Clients
sollten Inhalte daher nicht als Echtzeitdaten behandeln.
