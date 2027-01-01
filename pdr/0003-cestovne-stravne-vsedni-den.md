# 0003 – Cestovné, stravné a náhrada za všední den

- **Status:** Accepted
- **Datum:** 2026-10-14
- **Související:** [PDR 0002](0002-odmeny-rozhodcich.md), [ADR 0008](../adr/0008-ucty-google-oauth-schvalovani.md), [history/20261014-scaffold-cbf-ingestu.md](../history/20261014-scaffold-cbf-ingestu.md)

## Problém / příležitost

K odměnám za řízení patří náhrady: cestovné, stravné a příplatek za všední den. Zadání uživatele:

- **Průvodce cestou pro každý den se zápasy:** kde vyzvedne kolegu a kde ho vysadí, a to se často mění.
- **Vzdálenosti:** adresa haly ze systému, kilometry spočítat.
- **Cestovné:** sám 4,50 Kč/km, s kolegou 5 Kč/km.
- **Stravné:** 155 Kč nad 5 h. Délka cesty = cesta + cca 3 h 30 min na zápas.
- **Všední den:** za zápasy soutěží ČBF mimo víkendy a svátky +300 Kč.

## Rozhodnutí

1. **Jednotkou je herní den.** Všechny delegace osoby v jeden den (rozhodčí i komisař) tvoří jednu cestu, uloženou v `app.trip` (unikátní uživatel + datum). Cesta se skládá ze zastávek:
   - **domov** (z profilu),
   - **vyzvednutí** a **vysazení** kolegy (adresa, jméno kolegy),
   - **přesednutí** u kolegy: do jeho auta (`ride`) nebo zpět do svého (`drive`), s adresou a jménem kolegy,
   - **haly** zápasů v pořadí, po sobě jdoucí zápasy v jedné hale se slučují.

   Haly a domov doplňuje server, klient posílá jen vyzvednutí, vysazení a přesednutí.
2. **Způsob cesty:**
   - **autem:** cestovné je km × sazba za úseky, které osoba řídí (sama nebo s kolegou). Za úseky v autě kolegy ho bere řidič, stravné se počítá z délky celé trasy.
   - **veřejná doprava:** jízdenky podle dokladů,
   - **bez cesty**.

   K tomu parkovné a jiné doklady.

   **Přesednutí** (doplněno 2026-11-17 na žádost uživatele): několikrát za sezónu jede rozhodčí ke kolegovi domů a dál jedou kolegovým autem, takže cestovné berou oba, každý za svůj úsek.
   - Dřívější volby „autem, řídil jsem“ a „autem jako spolujezdec“ jsou sloučené do volby **Autem** s přepínačem **Z domova: řídím já / veze mě kolega**. V datech zůstává `mode` `car` a `passenger`, takže staré cesty spolujezdce se počítají stejně.
   - Bloky „Přesedám ke kolegovi“ (`ride`, dál jako spolujezdec) a „Přesedám do svého auta“ (`drive`, dál řídí) přepínají, kdo řídí od dané zastávky.
   - Kdo řídí který úsek, se počítá při čtení ze zastávek a režimu (`drivingByLeg`), takže změna nepotřebuje migraci a přepočet tras při opravě polohy haly (bod 3) ji zachová.
   - Průvodce ukazuje pod každou zastávkou, jak se pokračuje (řídím sám / řídím, s kolegou / spolujezdec). Přesednutí zpět se předvyplní kolegou a adresou prvního přesednutí.
   - Náhrady za den ukazují kilometry jako spolujezdec zvlášť (0 Kč, cestovné bere řidič) a Vyúčtování je uvádí u cestovného.
3. **Kilometry:**
   - Každý úsek se routuje zvlášť přes Mapy.com (`car_fast`). Podle rozpisu rozhoduje spory nejrychlejší trasa na mapy.cz.
   - Úseky, kdy je v autě kolega (mezi vyzvednutím a vysazením), jdou za sazbu „s kolegou“, ostatní za sazbu „sám“.
   - Trasy a geokódování se cachují v `app.route_cache` a `app.geo_cache` pro všechny uživatele.
   - Bez API klíče nebo při výpadku se počítá vzdušná čára × 1,3 při 60 km/h. Výsledek je označený jako odhad a při další příležitosti se zkusí znovu.
   - **Poloha haly** (doplněno 2026-11-09):
     - Bere se z GPS od ČBF. Když chybí (ČBF posílá nuly, ADR 0004), hala se hledá podle adresy.
     - Protože GPS ČBF u některých hal nesedí, průvodce cestou má sekci „Poloha hal“. U každé haly dne ukazuje, odkud poloha je (GPS z ČBF / podle adresy / opravená ručně), a dává odkaz na mapy.com.
     - **Opravit polohu může jen správce** (`ADMIN_EMAILS`), protože oprava platí pro všechny.
       - Opravuje zadáním adresy (s našeptávačem Mapy.com), a to buď v průvodci cestou u svého dne, nebo kteroukoli halu v menu **Správa → Haly** (`/admin/venues`), když mu ji někdo nahlásí.
       - Na stránce Haly je hledání podle názvu, ulice nebo obce bez diakritiky a filtr Všechny / Bez GPS z ČBF / Opravené. Haly jsou seřazené podle posledního zápasu a u každé je počet zápasů, zdroj polohy, odkaz na mapu a kdo a kdy ji opravil.
       - Ostatní vidí v průvodci zdroj polohy a odkaz na mapu a chybu nahlásí správci. Server akce bez role správce odmítne.
     - Oprava je v `app.venue_fix` (migrace `0006_venue_fix`). Má přednost před GPS z ČBF ve výpočtu cest i v kalendáři (PDR 0006) a synchronizace ČBF ji nepřepíše.
     - **Přepočet cest:** oprava i vrácení na ČBF hned přepočítají všechny cesty všech uživatelů, které mají zastávku u zápasu v té hale, automatické i potvrzené. Zachová se stav, způsob cesty, kolegové, doklady i poznámka, mění se jen poloha haly a trasy. Cesta, kterou nejde spočítat, zůstane původní a správce vidí jejich počet.
4. **Sazby** (`src/lib/server/travel/rates.ts`, s platností a původem jako v PDR 0002):
   - **Cestovné** podle sezóny: 4,50 Kč/km sám, 5,00 Kč/km s kolegou a 6,30 Kč/km s kolegou v NBL, ŽBL, 1. lize mužů a Českém poháru (poznámka v přehledech). Přehledy 2023/24–2026/27, před 2023/24 předpoklad.
   - **Stravné** podle vyhlášky MPSV platné v den cesty (přehledy uvádějí stav „v době vydání“). Platí minimum pro podnikatelskou sféru (§ 163 ZP), stejně jako v přehledech. Stupně jsou ≥ 5 h / > 12 h / > 18 h (přesně 12 h je ještě první stupeň), vše v Kč:

     | Od | Sazby | Vyhláška |
     | --- | --- | --- |
     | 2017 | 72 / 109 / 171 | 440/2016 Sb. |
     | 2018 | 78 / 119 / 186 | 463/2017 Sb. |
     | 2019 | 82 / 124 / 195 | 333/2018 Sb. |
     | 2020 | 87 / 131 / 206 | 358/2019 Sb. |
     | 2021 | 91 / 138 / 217 | 589/2020 Sb. |
     | 2022 | 99 / 151 / 237 | 511/2021 Sb. |
     | 20. 8. 2022 | 120 / 181 / 284 | 237/2022 Sb. |
     | 2023 | 129 / 196 / 307 | přehled 2023/24 |
     | 2024 | 140 / 212 / 333 | 398/2023 Sb. |
     | 2025 | 148 / 225 / 353 | přehled 2025/26 |
     | 2026 | 155 / 236 / 370 | přehled 2026/27, 573/2025 Sb. |
     | 2027 | 162 / 245 / 385 | přehled 2026/27 v4, e-mail ČABR o zvýšení od 1. 1. 2027 |

     Historické sazby jsou doplněné na žádost uživatele 2026-10-14. Stránky MPSV nebyly ze sandboxu dostupné, hodnoty jsou z textů vyhlášek citovaných ve výsledcích vyhledávání (MPSV, ucetniportal.cz, sagit.cz, finance.cz).

   - **Délka cesty** = doba jízdy podle tras + 3 h 30 min na každý zápas dne.
   - **V obci bydliště stravné není:** když jsou všechny zápasy dne v obci bydliště, nejde o pracovní cestu (§ 152 ZP). Doplněno 2026-10-20 na žádost uživatele.
5. **Náhrada za všední den** (300 Kč za den) platí pro celostátní soutěže ČBF (oblast 0), Český pohár má 650 Kč od 2025/26. Nevyplácí se:
   - o víkendu,
   - o státním svátku (český kalendář včetně Velkého pátku a Velikonočního pondělí),
   - když je obec bydliště stejná jako obec hal těchto zápasů (pravidlo „s bydlištěm v místě konání“).

   Obec se porovnává bez městských částí: „Praha 8 - Bohnice“ i „Praha 9“ je Praha. Stejně se porovnává i u stravného.

   Pražské soutěže příplatek nemají, ostatní oblasti zatím nejsou pokryté.
6. **Výchozí cesta** (`auto`) = sám autem z domova přes haly domů. Tlačítko „Spočítat nevyplněné dny“ ji doplní pro sezónu, nejvýš 40 dnů na jeden request. Dny, které nejde spočítat (chybí poloha), limit nečerpají, takže nezablokují ostatní. Změna bydliště smaže automatické cesty, potvrzené dostanou nový domov při dalším uložení v průvodci (průvodce vždy začíná a končí doma). Díky cache se API volá zhruba jednou na halu. Uložení v průvodci cestu potvrdí (`confirmed`). „Stejně jako jindy“ převezme vyzvednutí a vysazení z jiného potvrzeného dne a adresy kolegů se ukládají jako místa (`app.place`) pro příště.
7. **Částky se počítají při čtení** z uložených zastávek a úseků, takže změna sazeb platí zpětně bez přepočtu tras. Dashboard ukazuje součty náhrad celkem, za aktuální sezónu a ve sloupci tabulky sezón.

## Zvažované alternativy

- **Jedna trasa s waypointy místo úseků:** méně volání, ale nedá se rozdělit na část sám / s kolegou.
- **Počítat náhrady ve workeru:** zbytečné. Request s cache trvá sekundy a uživatel hned vidí výsledek.
- **Stravné podle sezóny:** přehledy uvádějí jen sazby platné v době vydání. Vyhláška se mění k 1. 1., proto se stravné řídí kalendářním rokem.

## Důsledky

- \+ Náhrady po dnech s rozpisem (km × sazba, doba cesty, důvod chybějícího příplatku), dohledatelné při sporu.
- − Bez `MAPY_API_KEY` jen odhady. Klíč je potřeba nastavit na serveru.
- − Bydliště je osobní údaj v `app.user`. V souladu s rozhodnutím uživatele ukládat osobní údaje.

## Otevřené otázky

- Ověřit Mapy.com API na produkci (odpovědi jsou implementované podle dokumentace a otestované proti mocku).
- NBL/ŽBL: platí pro ně příplatek za všední den stejně?
- Náhrady pro ostatní oblasti (příplatky 150–250 Kč, jiné podmínky).
- Export pro vyúčtování (CSV/PDF po měsících).
