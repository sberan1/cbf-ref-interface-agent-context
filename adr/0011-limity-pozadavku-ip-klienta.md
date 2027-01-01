# 0011 – Limity požadavků a IP klienta

- **Status:** Accepted
- **Datum:** 2027-01-01
- **Související:** [ADR 0007](0007-nasazeni-docker-vps.md), [ADR 0008](0008-ucty-google-oauth-schvalovani.md), [ADR 0010](0010-kalendar-tajna-adresa.md), [ADR 0012](0012-bezpecnostni-logovani.md)

## Kontext

Aplikace je v produkci za Nginx Proxy Managerem (NPM), v jedné instanci. Žádné limity požadavků neměla. Zranitelná místa:

- začátek přihlášení a callback Googlu (zahlcení, zkoušení `state`),
- našeptávač adres `/api/geo/suggest` (každý dotaz stojí kredity Mapy.com),
- kalendářový feed `/calendar/[token].ics` (hádání tajné adresy, ADR 0010),
- zápisové akce (formuláře), zvlášť „Spočítat nevyplněné dny“, které najednou volá desítky tras Mapy.com.

IP klienta je pro limity i bezpečnostní logy klíčová. Za proxy ji adapter-node čte z hlavičky, kterou ale může klient podvrhnout, pokud se čte špatná pozice.

## Rozhodnutí

1. **Limiter v paměti aplikace** (rozhodl uživatel): token bucket na pravidlo a klíč (`src/lib/server/security/rate-limit.ts`), kontrola v `handle` dřív, než se spustí route. Restart nebo deploy limity vynuluje. To nevadí, limity mají zastavit záplavy a hádání, ne měřit využití. Paměť omezuje úklid naplněných bucketů jednou za minutu a strop 50 000 klíčů (nejdéle nepoužité jdou pryč).
2. **Pravidla** (burst, doplnění za okno):

   | Pravidlo | Kde | Klíč | Limit |
   | --- | --- | --- | --- |
   | `login` | GET `/login/google` | IP | 10 / 10 min |
   | `callback` | GET `/login/google/callback` | IP | 10 / 10 min |
   | `geo` | GET `/api/geo/suggest` | uživatel | 60 / min |
   | `calendar-ip` | GET `/calendar/[token].ics` | IP | 120 / 15 min |
   | `calendar-token` | GET `/calendar/[token].ics` | SHA-256 tokenu (24 znaků) | 20 / 15 min |
   | `write` | každý POST (form actions) | uživatel, bez přihlášení IP | 30 / min |
   | `heavy` | POST `/trips?/autofill` | uživatel | 5 / 10 min |
   | `csp` | POST `/api/csp-report` | IP | 30 / min |

   Token kalendáře se v paměti nedrží, jen jeho krátký hash.
3. **Odpověď 429** s `Retry-After` (sekundy) a `Cache-Control: no-store`. Formulář odeslaný přes `use:enhance` dostane výsledek akce typu `error`, `/api/*` JSON, ostatní prostý text. Každé překročení se zaloguje jako `ratelimit.exceeded` (pravidlo, IP, uživatel, route, `retryAfter`) a započítá do metriky `ratelimit_exceeded_total{rule}` ([ADR 0016](0016-metriky-prometheus-grafana.md)).
4. **IP klienta** (NPM je přímo na internetu, rozhodl uživatel): image nastavuje `ADDRESS_HEADER=x-forwarded-for` a `XFF_DEPTH=1`. adapter-node tak bere **nejpravější** adresu v `X-Forwarded-For`, tu, kterou připojil NPM (`$proxy_add_x_forwarded_for`). Cokoli klient do hlavičky napíše sám, stojí vlevo a nepoužije se. Další proxy před NPM (např. Cloudflare) = o jeden hop víc: `XFF_DEPTH=2` v `.env`.
5. Bez hlavičky (Docker healthcheck, přímý request na port kontejneru) adapter-node vyhodí výjimku. `clientIp` z toho udělá `unknown`, aby request nespadl.

## Zvažované alternativy

- **Limity v NPM/nginx (`limit_req`):** nepozná uživatele ani akci formuláře a konfigurace NPM není v repu.
- **Redis nebo tabulka v Postgresu:** sdílené limity pro víc instancí, tady zbytečná služba nebo zápis do DB při každém requestu. Při škálování na víc instancí je potřeba tohle rozhodnutí přehodnotit.
- **`XFF_DEPTH` větší nebo levá adresa:** levou adresu může klient podvrhnout a obejít tak limit i zfalšovat IP v logu.

## Důsledky

- \+ Hádání tokenu kalendáře: nejvýš 120 pokusů za 15 minut z jedné IP.
- \+ Kredity Mapy.com jsou chráněné proti zaseknutému klientovi i zneužití.
- − Lidé za jednou IP (NAT, firemní síť) sdílejí limity `login`, `callback` a `calendar-ip`. Limity jsou proto velkorysé.
- − Kdyby proxy přestala posílat `X-Forwarded-For`, spadnou všichni do jednoho klíče `ip:unknown` a sdílejí limit přihlášení. Projeví se to v Graylogu jako `app_ip:unknown` u běžných requestů.
- − Po restartu se limity vynulují.

## Otevřené otázky

- Limity doladit podle `ratelimit.exceeded` v Graylogu po prvních týdnech provozu.
