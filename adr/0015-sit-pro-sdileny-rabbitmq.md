# 0015 – Samostatná síť pro sdílený RabbitMQ

- **Status:** Accepted
- **Datum:** 2027-01-01
- **Související:** [ADR 0003](0003-sync-fronta-rabbitmq.md), [ADR 0007](0007-nasazeni-docker-vps.md), [ADR 0009](0009-logovani-graylog.md)

## Kontext

RabbitMQ bude používat i jiná aplikace na stejném VPS. Kdyby se připojila do výchozí sítě stacku, dostala by se i k Postgresu, MongoDB a hlavně k OpenSearch, který běží bez přihlášení (ADR 0009). Tam leží všechny logy.

## Rozhodnutí

1. **Externí síť `cbf-ref-amqp`** (`AMQP_NETWORK` v `.env`), ve které je ze stacku **jen RabbitMQ** (alias `cbf-ref-rabbitmq`). Jiná aplikace se připojí jen do ní a vidí `cbf-ref-rabbitmq:5672`. Postgres, MongoDB, OpenSearch, Graylog ani aplikace v síti nejsou.
2. **`deploy.sh` síť založí**, když chybí, s `--internal`: bez výchozí brány, nic z ní nevede ven.
3. Síť je `external: true`, takže ji `docker compose down` nesmaže a jiná aplikace ji má ve svém compose jako externí.

## Dopad na produkci

- Při prvním deployi `deploy.sh` síť vytvoří a compose přidá RabbitMQ druhé síťové rozhraní, což znamená jeden restart RabbitMQ. Worker a scheduler se znovu připojí (AMQP klient má reconnect), úlohy ve frontě jsou trvalé.
- Aplikace, Postgres ani logovací stack se nemění.

## Ruční kroky pro jinou aplikaci

- Vlastní vhost a uživatel, ne `cbf`:

  ```sh
  docker compose exec rabbitmq rabbitmqctl add_vhost other
  docker compose exec rabbitmq rabbitmqctl add_user other '<heslo>'
  docker compose exec rabbitmq rabbitmqctl set_permissions -p other other '.*' '.*' '.*'
  ```

- V compose jiné aplikace: `networks: { cbf-ref-amqp: { external: true } }` a služba v ní. Připojuje se na `amqp://other:<heslo>@cbf-ref-rabbitmq:5672/other`.

## Návrat

1. V `compose.yaml` u `rabbitmq` odebrat síť `amqp` (a blok `networks.amqp`), nasadit.
2. `docker network rm cbf-ref-amqp` (Docker ji nesmaže, dokud je v ní některý kontejner).

Návrat odpojí jinou aplikaci, data ve frontách zůstanou.

## Zvažované alternativy

- **Jiná aplikace ve výchozí síti stacku:** přístup k OpenSearch bez hesla, MongoDB i Postgresu.
- **Port 5672 na hostu:** zbytečně otevírá AMQP na rozhraní hostu (nebo na loopbacku, kam se kontejnery jiné aplikace nedostanou bez `host.docker.internal`).
- **Zabezpečit OpenSearch:** vhodné i tak, ale security plugin znamená certifikáty a přestavbu Graylogu (ADR 0009). Samostatná síť problém řeší hned.

## Důsledky

- \+ Jiná aplikace vidí jen RabbitMQ.
- − Přes síť `cbf-ref-amqp` je dosažitelný i management (15672, s heslem) a port metrik 15692 (bez přihlášení, jen čísla o frontách).
- − Oddělení v RabbitMQ zajišťují vhost a oprávnění. Uživatel `cbf` má přístup ke všemu ve vhostu `/`, jeho heslo nepatří jiné aplikaci.
