# 0016 – Metriky pro existující Prometheus a Grafanu

- **Status:** Accepted
- **Datum:** 2027-01-01
- **Související:** [ADR 0005](0005-rozsah-a-setrnost-stahovani.md), [ADR 0009](0009-logovani-graylog.md), [ADR 0011](0011-limity-pozadavku-ip-klienta.md), [ADR 0012](0012-bezpecnostni-logovani.md), [ADR 0015](0015-sit-pro-sdileny-rabbitmq.md)

## Kontext

Uživatel chce „monitoring pro Grafanu na co nejvíc míst“. Prometheus a Grafanu už na VPS provozuje, stack jim má jen dát data. Logy (ADR 0009) odpovídají na otázku „co se stalo“. Metriky mají ukázat trendy a spouštět alerty: chyby, odezvu, bezpečnostní události, stav synchronizace s ČBF a frontu.

## Rozhodnutí

1. **Metriky v procesech** přes `prom-client` (`src/lib/server/metrics.ts`). App, worker a scheduler mají `/metrics` na **zvláštním portu** `METRICS_PORT=9464`, který reverse proxy nevidí (forwarduje jen 3000). Veřejně tak nejsou.
2. **Co se měří:**
   - **Web:**
     - `http_requests_total{method,route,status}`: route je ID route SvelteKitu, ne cesta, takže bez tokenů a s omezeným počtem hodnot,
     - `http_request_duration_seconds`,
     - `ratelimit_exceeded_total{rule}`, `ratelimit_tracked_keys`.
   - **Bezpečnost:** `audit_events_total{event,reason}` počítá každou událost z [ADR 0012](0012-bezpecnostni-logovani.md), i když ji `LOG_LEVEL` skryje. `log_messages_total{level}`.
   - **Externí služby:** `external_requests_total{service,operation,outcome}` a `external_request_duration_seconds` pro Mapy.com a výměnu tokenu u Googlu.
   - **Sync:**
     - úlohy: `cbf_tasks_total{role,endpoint,outcome}`, `cbf_task_duration_seconds`,
     - dotazy na ČBF: `cbf_api_requests_total{endpoint,outcome}` (včetně `blocked`), `cbf_api_request_duration_seconds`, `cbf_api_response_bytes_total`,
     - scheduler: `cbf_scheduler_runs_total{schedule,outcome}`, `cbf_scheduler_last_success_timestamp_seconds`, `cbf_scheduler_enqueued_tasks_total`.

     Štítek se jmenuje `schedule`, ne `job`, aby nekolidoval se štítkem Promethea.
   - **Stav:** `app_accounts{status}`, `app_sessions_active`, `app_calendar_feeds_enabled`. Plní je hodinová úloha scheduleru ([ADR 0013](0013-session-max-delka-odhlaseni-vsude.md)), proto v dashboardech `max()`.
   - Výchozí metriky Node.js (paměť, event loop, GC).
3. **Známé kombinace štítků jsou předvyplněné nulou.** `increase()` jinak první událost nové řady nevidí a alert na první chybu by nevystřelil.
4. **RabbitMQ** má vestavěný plugin `rabbitmq_prometheus` (port 15692): `/metrics` pro celý uzel a `/metrics/detailed` pro zprávy a konzumenty po frontách (dead-letter). **Postgres** přes `postgres-exporter` s rolí `cbf_monitor` (`pg_monitor`, bez přístupu k tabulkám). Spustí se jen s `POSTGRES_MONITOR_PASSWORD`.
5. **Síť `cbf-ref-metrics`** (`METRICS_NETWORK`, externí, `deploy.sh` ji založí s `--internal`). Jsou v ní app, worker, scheduler, RabbitMQ a postgres-exporter s aliasy `cbf-ref-*`. Nic dalšího ze stacku (DB, OpenSearch, MongoDB) v ní není. Prometheus uživatele běží v Dockeru (potvrdil uživatel 2027-01-01) a do sítě se připojí jako externí síť ve svém compose. Porty metrik se proto na host nepublikují.
6. **Soubory pro uživatele** v `deploy/monitoring/` (na VPS se nenahrávají):
   - `prometheus-scrape.yml`: úryvek `scrape_configs` s joby `cbf-ref-*`,
   - `prometheus-rules.yml`: 13 alertů ve formátu Promethea. Jdou do Prometheus/Alertmanageru, nebo importem do Grafana-managed alertů.
   - `grafana/cbf-ref-app.json` a `grafana/cbf-ref-sync.json`: dashboardy k importu, datasource se vybírá při importu (`${DS_PROMETHEUS}`).

   Všechny dotazy jsou omezené na `job=~"cbf-ref-.*"`, protože stejné názvy metrik může ve sdíleném Prometheu posílat i jiná aplikace.

## Ověřeno lokálně

- Celý stack se zkušebním Prometheem připojeným jen do `cbf-ref-metrics`: všech 6 cílů `up`, 13 pravidel zdravých.
- 61 dotazů z dashboardů a pravidel bez chyby.
- Import dashboardů i pravidel do čisté Grafany 13.0.2 přes API prošel, panely ukazují data.
- Port 9464 v image není publikovaný (smoke test).

## Zvažované alternativy

- **Vlastní Prometheus a Grafana ve stacku:** původní varianta, ověřená. Uživatel je ale už provozuje a dvojí instance by na malém VPS jen brala paměť (Grafana 13 v limitu 384 MB nestíhala).
- **Metriky na hlavním portu (`/metrics`):** byly by přes proxy veřejné, nebo by potřebovaly výjimku v NPM.
- **Pushgateway pro scheduler:** scheduler běží trvale, scrape stačí.

## Důsledky

- \+ Alerty na chyby, výpadky syncu, blokaci ČBF, dead-letter, útoky na přihlášení a kalendář.
- \+ Metriky nenesou osobní údaje: štítky jsou route, pravidla, názvy událostí a endpointů.
- − Prometheus v síti `cbf-ref-metrics` vidí i port 3000 aplikace a management RabbitMQ (s heslem).
- − Prometheus mimo Docker by se do `--internal` sítě nedostal. Při přesunu Promethea na host by bylo potřeba publikovat porty metrik na `127.0.0.1`.
