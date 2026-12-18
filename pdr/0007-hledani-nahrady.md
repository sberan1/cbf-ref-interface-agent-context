# 0007 – Hledání náhrady (předání utkání)

- **Status:** Accepted
- **Datum:** 2026-12-18
- **Související:** [PDR 0001](0001-prihlaseni-a-dashboard-rozhodciho.md), [PDR 0003](0003-cestovne-stravne-vsedni-den.md), [ADR 0005](../adr/0005-rozsah-a-setrnost-stahovani.md)

## Problém / příležitost

V Praze jde utkání takzvaně předat. Rozhodčí, který na zápas nemůže, ho předá kolegovi, který souhlasí a sám v tu dobu nepíská. Předání se potvrzuje v ČABR.

Uživatel chce, aby mu aplikace nabídla kolegy, kteří by zápas mohli převzít (požadavek z 2026-12-18):

- nahoře kolegové, kteří daný den v týdnu běžně pískají;
- nikdo, kdo v tu dobu píská jinde;
- zápas v Praze se počítá na 1,5 h;
- „červeně“ ti, kdo ten den už pískají, ale stihnou to (třeba zápas od 17:00 a převzetí od 20:00).

## Rozhodnutí

Uživatel zvolil červenou sekci nahoře zvlášť a okruh „aktivní v oblasti“.

1. **Vstup:** odkaz „Nemůžu – najít náhradu“ u delegací ČBF v seznamu „Nejbližší zápasy“ na přehledu. Vede na stránku `/replacement/<id zápasu>`, jen pro vlastní nadcházející delegaci (jinak 404).
2. **Okruh kolegů:**
   - Rozhodčí (u komisaře komisaři), kteří za posledních 365 dní odpískali v oblasti zápasu aspoň 3 zápasy.
   - Záznamy jedné osoby se slučují (`official.group_id`).
   - Vynechá se uživatel a kdo už na zápase je.
3. **Pořadí:** kolik zápasů pískal ve stejný den v týdnu, pak kolik v soutěži stejného jména, celkem v oblasti a spolu s uživatelem.
   - U každého je vidět: „čtvrtky 14× · 42 zápasů za rok · Přebor A 6× · spolu 3× · naposledy …“.
   - Jméno vede na společné zápasy, pokud nějaké jsou.
4. **Zápasy ten den** (zveřejněné delegace, jakákoli soutěž a role):
   - **Délka zápasu:** v Praze (obec haly začíná „Praha“) 90 min, jinde 120 min.
   - **Podmínka:** jejich dřívější zápas skončí, přejedou mezi halami (trasa Mapy.com z cache, bez polohy haly odhad 30 min) a jsou na místě 30 min před pozdějším zápasem.
   - **Stihnou to:** sekce **„Ten den už pískají a stihnou to“** nahoře, červeně. U zápasu je jeho čas, hala, konec, přejezd a rezerva.
   - **Kryje se:** kolega se vynechá a dole je jen jejich počet.
   - **Neznámý čas** (zápas bez času): samostatná sekce „Ten den pískají, čas nevím“.
   - **Bez zápasu ten den:** sekce „Volní kolegové“, prvních 20 a zbytek rozbalovací.
   - Trasa se hledá, jen když zápasy nejsou v kolizi už bez přejezdu, takže stránka volá Mapy.com málo.
5. **Zpráva pro kolegu:** tlačítko zkopíruje text „Ahoj, nemohl bys za mě převzít zápas … ? Díky, …“. Kontakty kolegů aplikace nemá.

## Zvažované alternativy

- **Jen kdo pískal tutéž soutěž:** kratší seznam, ale vypadnou použitelní kolegové. Soutěž je proto jen pomocné řazení a údaj u kolegy.
- **Jeden seznam s červeným štítkem:** uživatel zvolil samostatnou sekci nahoře.
- **Kontakty a odeslání žádosti z aplikace:** ČBF kontakty rozhodčích nezveřejňuje a předání se stejně potvrzuje v ČABR.

## Dopady

- \+ Rychlý přehled, koho oslovit, bez ručního procházení rozpisů.
- − Delegace, které ČBF ještě nezveřejnilo, aplikace nevidí („Delegováno“, ADR 0004/0005), takže kolega může mít zápas, o kterém nevíme. Stránka to říká a doporučuje se zeptat.
- − Licence a kvalifikace rozhodčích nejsou v datech. Vhodnost se odhaduje jen podle toho, co kdo pískal.

## Metriky / jak poznáme úspěch

- Uživatel najde náhradu z prvních pár nabídnutých kolegů.
