# 0013 – Session: nejvýš 30 dní, odhlášení ze všech zařízení, úklid

- **Status:** Accepted
- **Datum:** 2027-01-01
- **Související:** [ADR 0006](0006-session-a-parovani-uctu.md) (doplňuje), [ADR 0012](0012-bezpecnostni-logovani.md)

## Kontext

Session z ADR 0006 platí 30 dní a klouzavě se prodlužuje, takže při pravidelném používání nevyprší nikdy. Ukradený cookie by tak platil neomezeně. Uživatel se nemohl odhlásit z jiného zařízení. `deleteExpiredSessions` existovala, ale nikdo ji nevolal.

## Rozhodnutí

1. **Nejvýš 30 dní od přihlášení** (rozhodl uživatel): `SESSION_MAX_AGE_MS`.
   - `validateSessionToken` odmítne a smaže session starší než 30 dní od `created_at`, i když se mezitím prodlužovala.
   - Prodloužení nikdy nepřekročí `created_at + 30 dní`.
   - Pak následuje nové přihlášení přes Google, které je pro přihlášeného uživatele Googlu jeden klik.
2. **„Odhlásit ze všech zařízení“** v Profilu (akce `?/logoutAll`): smaže všechny session účtu, i aktuální, smaže cookie a přesměruje na `/login`. Loguje `auth.logout_all` s počtem session.
3. **Hodinový úklid:** scheduler má úlohu `sessions` (každou hodinu a hned po startu). Maže session po `expires_at` i po maximální délce a loguje `session.cleanup`. Při té příležitosti nastaví metriky účtů, session a kalendářů ([ADR 0016](0016-metriky-prometheus-grafana.md)).
4. Oprava chyby: `deleteExpiredSessions` předávala `Date` do syrového `sql` šablony, což postgres.js odmítne. Teď používá `lte()`.

## Zvažované alternativy

- **Kratší klouzavá platnost bez stropu:** ukradený cookie by se dál dal prodlužovat navždy.
- **Strop 7 nebo 14 dní:** bezpečnější, ale častější přihlašování. Uživatel zvolil 30.
- **Úklid ve webu (`setInterval`):** scheduler už hodinové úlohy plánuje a běží v jedné instanci.

## Důsledky

- \+ Ukradená session platí nejvýš 30 dní. Podezřelé zařízení jde odhlásit jedním tlačítkem.
- \+ Tabulka `app.session` neroste.
- − Session starší než 30 dní se při nasazení zneplatní a dotyčný se musí znovu přihlásit.
- − Odhlášení ze všech zařízení odhlásí i aktuální prohlížeč (záměr: jednoduché a jednoznačné).
