# 0014 – Bezpečnostní hlavičky a CSP

- **Status:** Accepted
- **Datum:** 2027-01-01
- **Související:** [ADR 0007](0007-nasazeni-docker-vps.md), [ADR 0010](0010-kalendar-tajna-adresa.md), [ADR 0012](0012-bezpecnostni-logovani.md)

## Kontext

Aplikace neposílala žádné bezpečnostní hlavičky. Chybělo CSP, ochrana proti vložení do rámu, `nosniff`, Referrer-Policy i HSTS. URL v Profilu přitom obsahuje tajný token kalendáře (ADR 0010), který nesmí utéct v `Referer`.

## Rozhodnutí

1. **CSP přes SvelteKit** (`kit.csp` v `vite.config.ts`, `src/lib/server/security/csp.ts`, `mode: 'auto'`). SvelteKit přidá nonce svým inline skriptům na každé vyrenderované stránce.
   - **Vynucené hned:** jen `frame-ancestors 'none'`. Aplikaci nikdo do rámu nevkládá, nic se nerozbije.
   - **Report-only:** `default-src 'self'`, `script-src 'self'` (+ nonce), `style-src 'self' 'unsafe-inline'`, `img-src 'self' data:`, `font-src 'self'`, `connect-src 'self'`, `form-action 'self'`, `base-uri 'self'`, `object-src 'none'`, `report-uri /api/csp-report`.
   - `/api/csp-report` přečte nejvýš 16 KB a zaloguje `csp.violation` (direktiva, origin blokovaného zdroje, cesta stránky bez query). Vrací 204 a má limit `csp` ([ADR 0011](0011-limity-pozadavku-ip-klienta.md)).
   - Až bude Graylog pár týdnů bez `csp.violation`, direktivy se přesunou do vynucené politiky.
2. **Ověřené zdroje:**
   - Skripty, styly a obrázky servíruje aplikace sama.
   - Avatary z Googlu se ukládají, ale nezobrazují se, takže `lh3.googleusercontent.com` v CSP není.
   - Mapy.com volá jen server (geokódování, trasy, našeptávač přes `/api/geo/suggest`), UI na ně jen odkazuje.
   - Inline atributy `style` (graf, `app.html`) potřebují `'unsafe-inline'` pro styly. SvelteKit pak styly nechá bez nonce.
3. **Další hlavičky** (`src/lib/server/security/headers.ts`) na každé odpovědi, pokud je route nenastavila:
   - `X-Content-Type-Options: nosniff`,
   - `X-Frame-Options: DENY` (pro starší prohlížeče, jinak platí `frame-ancestors`),
   - `Referrer-Policy: same-origin`: URL aplikace, včetně odkazů s tokenem kalendáře, neopustí web,
   - `Strict-Transport-Security: max-age=31536000`: jen doména aplikace, bez `includeSubDomains` a bez preloadu (rozhodl uživatel). Posílá se jen přes HTTPS podle `X-Forwarded-Proto` z proxy, takže lokální vývoj na `http://localhost` funguje dál.

## Zvažované alternativy

- **Hlavičky v NPM:** konfigurace NPM není v repu a nonce pro CSP umí jen SvelteKit.
- **CSP rovnou vynucené:** riziko rozbití produkce kvůli zapomenutému zdroji. Report-only napřed ukáže, co by se blokovalo.
- **HSTS s `includeSubDomains`/preload:** zasáhlo by další subdomény uživatele (Graylog, Grafana…) a preload je těžko vratný.

## Důsledky

- \+ Clickjacking je vyloučený hned. XSS ochrana přijde s vynucením CSP.
- − Přidání externího zdroje (font, obrázek, skript) = úprava `csp.ts`.
- − HSTS platí rok. Návrat na HTTP by prohlížeče po tu dobu odmítly.

## Otevřené otázky

- Vynutit CSP po pár týdnech bez `csp.violation` (změna `reportOnly` → `directives`).
