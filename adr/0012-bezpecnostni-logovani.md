# 0012 – Bezpečnostní logování

- **Status:** Accepted
- **Datum:** 2027-01-01
- **Související:** [ADR 0009](0009-logovani-graylog.md), [ADR 0010](0010-kalendar-tajna-adresa.md), [ADR 0011](0011-limity-pozadavku-ip-klienta.md), [ADR 0013](0013-session-max-delka-odhlaseni-vsude.md), [ADR 0016](0016-metriky-prometheus-grafana.md)

## Kontext

ADR 0009 zavedl JSON logy do Graylogu. Chyběly bezpečnostní události: odhlášení, odepřený přístup, překročené limity, změny profilu, míst a kalendáře, mazání vlastních dat. Na události šlo těžko nastavit alert, protože neměly stálý název ani IP. Neošetřená chyba z Drizzle navíc vypisovala do logu parametry dotazu, a v nich může být token kalendáře, adresa nebo e-mail.

## Rozhodnutí

1. **`log.audit(event, fields)`** v `src/lib/server/log.ts`. Vedle `msg` zapisuje pole `event` se stálým názvem z pevného seznamu `AUDIT_EVENTS` (překlep neprojde typovou kontrolou). Přidá `ip`, `userId` a `route` z kontextu requestu (AsyncLocalStorage, nastavuje `handle`). V Graylogu: `app_event`, `app_ip`, `app_userId`, `app_route`.
2. **Události:**

   | Událost | Kdy | Pole navíc |
   | --- | --- | --- |
   | `auth.login` | přihlášení přes Google | `provider` |
   | `auth.login_failed` | neúspěšný callback | `reason`: `bad_state`, `google`, `email`, `conflict`; `err` bez tokenů |
   | `auth.logout` | odhlášení | |
   | `auth.logout_all` | „Odhlásit ze všech zařízení“ | `sessions` |
   | `authz.denied` | guard odmítl přístup | `guard`, `reason`: `anonymous`, `pending`, `rejected`, `unpaired`, `not_admin` |
   | `ratelimit.exceeded` | 429 | `rule`, `method`, `path`, `retryAfter` |
   | `pairing.requested` | žádost o spárování | `officialId` |
   | `account.reviewed` | rozhodnutí správce | `adminId`, `accountId`, `decision`, `officialId` |
   | `profile.home_changed` | nové bydliště | `autoTripsDropped` |
   | `profile.place_saved` / `profile.place_deleted` | uložené místo | `placeId`, `deleted` |
   | `calendar.enabled` / `calendar.rotated` / `calendar.disabled` | kalendářový feed | |
   | `calendar.token_invalid` | neznámá adresa feedu | |
   | `own_game.saved` / `own_game.deleted` | vlastní zápas | `created`; `ownGameId`, `deleted` |
   | `trip.saved` / `trip.reset` | cesta dne | `date`, `mode`, `stops`; `deleted` |
   | `venue.fixed` / `venue.fix_removed` | oprava polohy haly | `venueId` |
   | `session.cleanup` | hodinový úklid session | `deleted`, `sessions` |
   | `csp.violation` | hlášení CSP z prohlížeče | `directive`, `blocked` (jen origin), `page` |
   | `error.unhandled` | neošetřená výjimka | `method`, `path`, `err`, `stack` |

   `authz.denied` se zapíše jednou za request (guard se může volat v `load` i v akci). Starší události si nechaly svůj `msg` (`signed in`, `account review`…), takže dřívější hledání funguje dál.
3. **Co se nikdy neloguje:** tokeny (session i kalendáře), cookies, OAuth `code` a `state`, adresy bydliště a míst, obsah formulářů, query stringy.
   - Pole s podezřelým názvem (`token`, `cookie`, `password`, `secret`, `authorization`, `api_key`, `address`, `email`, `code`, `state`, `form`, `body`…) logger nahradí `[redacted]`, i kdyby se tam dostalo omylem.
   - Cesta feedu se loguje jako `/calendar/…`.
4. **Chyby bez parametrů:** `errorMessage` a `errorStack` u `DrizzleQueryError` nechají jen SQL s placeholdery (`$1`). U chyby Postgresu nechají kód, tabulku, sloupec a constraint, zprávu bez hodnot v uvozovkách a nikdy `detail` (ten opakuje hodnoty: `Key (email)=(…)`). Ze stacku berou jen rámce `at …`, ne řádky se zprávou. Platí pro `error.unhandled` i chyby workeru.

## Zvažované alternativy

- **Zvláštní audit tabulka v DB:** trvalá historie, ale další zápis do DB a retence mimo Graylog. Graylog stačí a alerty na něm už uživatel má.
- **Logovat celé payloady a maskovat v Graylogu:** osobní údaje by ležely v OpenSearch, maskování až po uložení nic neřeší.

## Důsledky

- \+ Alerty v Graylogu jdou na stálé názvy: `app_event:"authz.denied" AND app_reason:not_admin`.
- \+ Stejné události se počítají v metrice `audit_events_total{event,reason}` pro Grafanu ([ADR 0016](0016-metriky-prometheus-grafana.md)).
- − IP adresa je osobní údaj. Drží se jen v Graylogu s jeho retencí (ADR 0009).
- − Nový druh události = doplnit `AUDIT_EVENTS` (a případně `AUDIT_REASONS`).

## Otevřené otázky

- Notifikace z Graylogu (e-mail, Slack) nastaví uživatel v UI. Dotazy jsou v PR a v `deploy/README.md`.
