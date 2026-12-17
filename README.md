# STORM 2027 · skripty webu

Skripty webu konference STORM 2027 (Webflow). Jeden soubor pro všechny stránky: každá část se spustí, jen když je její prvek na stránce, a respektuje `prefers-reduced-motion`. Vlastní kód bez knihoven; animace při scrollu a plynulý scroll jsou zvlášť v `storm-animace.min.js` s GSAP a Lenis.

| Soubor | Co to je |
|---|---|
| `storm-animace.min.js` | animace při scrollu (GSAP 3.15.1 se ScrollTrigger a SplitText, licence GSAP „no charge“) a plynulý scroll kolečkem (Lenis 1.3.30, MIT). Načte ho `storm.min.js` až při první interakci návštěvníka (myš, kolečko, dotyk, klávesa, scroll), s SRI; při omezení pohybu vůbec. Musí ležet ve stejném tagu vedle `storm.min.js`. |
| `storm.min.js` | blesky v úvodu a v závěru, světlo za kurzorem nad fotkou Gongu (WebGL), přepínač dnů programu, vodorovný posun tří částí, řečníci (náhled a vizitka), panel objednávky, úrovně partnerů, odpočet, vypínač pohybu |

Soubory vznikají sestavením z projektové složky (spojení skriptů, nahrazení cest, zmenšení přes `esbuild@0.24.0 --minify --target=es2018`) a ručně se neupravují.

## Načítání ve Webflow

Registrovaný hostovaný skript v patičce (`footer`), pevná verze a SRI:

```
https://cdn.jsdelivr.net/gh/Carsingers/procurement-storm-web@vX.Y.Z/storm.min.js
```

Webflow u registrovaných skriptů nepovolí `defer`; skript stojí na konci stránky, takže to nevadí. Nová verze = nový tag, starý tag se nikdy nemění.

## Vydání verze

1. Sestavit a zkopírovat `storm.min.js` a `storm-animace.min.js` do tohoto repa (SRI animací je zapečené v `storm.min.js`, soubory patří k sobě).
2. Commit, `git tag vX.Y.Z`, `git push origin main vX.Y.Z`.
3. **Počkat**, až `https://data.jsdelivr.com/v1/packages/gh/Carsingers/procurement-storm-web@vX.Y.Z` uvede `storm.min.js` (a `storm-animace.min.js`). Na samotný soubor se do té doby neptat: jsDelivr by si vyrobil vlastní minifikaci, uložil ji k tagu napořád a SRI by nesedělo. Takový tag už nepoužívat a vydat další.
   Když datové API dlouho vrací 503 (stalo se u v1.0.1), stačí, že CDN vydá z tagu `README.md` (`https://cdn.jsdelivr.net/gh/Carsingers/procurement-storm-web@vX.Y.Z/README.md` vrátí 200): balíček je pak načtený a `storm.min.js` v něm je. Otisk v kroku 4 to potvrdí.
4. Stáhnout soubor z CDN a spočítat otisk, porovnat s místním souborem:
   `curl -s https://cdn.jsdelivr.net/gh/Carsingers/procurement-storm-web@vX.Y.Z/storm.min.js | openssl dgst -sha384 -binary | openssl base64 -A`
5. Webflow: zaregistrovat hostovaný skript s novou verzí a `integrityHash` (`sha384-…`), pak nastavit skripty webu (celý seznam, umístění `footer`).
6. Publikovat na testovací doménu a ověřit v prohlížeči (konzole bez chyb, blesky, světlo za kurzorem, program, objednávka).

| Verze | Otisk SRI | Poznámka |
|---|---|---|
| v1.0.0 | `sha384-1X0/FHgJSdPjuy4IGxEdA+hmnRXKb6XLGQwu8NY/bRukKQBL3gmaXJSXC8LsXA15` | první vydání (2026-12-04) |
| v1.0.1 | `sha384-4wvFWQI1bAfMGPTYklGqqg2TE30A5GEtMx90IjEs7NcCjYOhnj2AiLcfVvpj1sXy` | panel objednávky vybere vstupenku ve formuláři SimpleShopu (2026-12-04) |
| v1.0.2 | `sha384-dXFxRqoeY+Dpat6hFkbqjt+GtrUrYyQ9iwri3rHFVF5+4mQsnGX0LV71e72R7WLV` | reliéf v hero bez dlouhých úloh: start při prvním pohybu myši, textura = fotka hero v AVIF, na dotyku a softwarovém vykreslování bez reliéfu (2026-12-07) |
| v1.0.3 | `sha384-RPjUx66M5lzuF2pgbNfZvZ1WitQwtzgbqSQiZlfyBCrzf1hzQJlyECiAxgI6Y7YA` | blesk v hero bez dlouhých úloh: GPU zjištěné ve workeru, bez GPU záře bez `shadowBlur`, start v klidu, rozměr přes ResizeObserver (2026-12-07) |
| v1.1.0 | `sha384-2YM7pHwNAc/c81fp1Qp9yBrKWZsIpL35OuxLZVFU0JBIS6mBC+HiJTqzAYaEshN+` | animace při scrollu (GSAP, ScrollTrigger, SplitText) a plynulý scroll (Lenis) v `storm-animace.min.js`, načtené po první interakci (2026-12-16) |
| v1.1.1 | `sha384-rmGNkb8NaZyrJalsINbsfziPSMI0vzUXvtrGgcBgKWHQSsJHN72PGELd/Iuky2HK` | animace klidnější podle pravidel (web/animace-pravidla.md v projektu): 1,4 / 1,1 s, menší posun, dojezd fotek, jen opacity a transform, telefon pod 768 px (2026-12-16) |
| v1.1.2 | `sha384-/Qbmm4cLisf4wO64r8ueRwZwzXjQcrxnO383bKasZ2EChRgNejOQJPVwKORE8+rk` | animace a Lenis jen na desktopu (myš, od 768 px), fotky řečníků bez zvětšení, řádky seznamů celé (2026-12-16) |
| v1.1.3 | `sha384-mRQTYt1RG7f0PMYQVpfWF2UiKs4LmPmr/NjfLn4sdd/N+mU5aqf+2wGLtQBpE59e` | kotvy se rozjedou hned a zpomalí do konce (power3.out místo in-out) (2026-12-16) |
| v1.1.4 | `sha384-4SN/zA0plDo6zvM7AgxSK5RF3g0IZ+PpWVT9240ahwDHl/iIuR9tAR0FMHG4r/sE` | kotvy obsluhuje jen Lenis, webflow.js je nepřebíjí (dřív se přetahovaly a kotva drhla) (2026-12-16) |
| v1.1.5 | `sha384-tKavfpxqvb6gBgkekuPJGDr2IUissF/iBUlKEYevSJuku9k4PxLU2t0DsH6qY/Ka` | objednávka: záhlaví panelu podle výběru ve formuláři (vyžaduje nový kód v SimpleShopu); vizitky řečníků vedou na konkrétní den a bod programu (2026-12-17) |
| v1.1.6 | `sha384-fe8/C45raa4sZgdsj7RW8sDK0Ov6aikGG0PtDXhfwhw9BYX5j4z/NZCzN4GzYPfx` | vizitka s více vystoupeními opravdu skryje tlačítko „Zobrazit v programu“ (2026-12-17) |
| v1.1.7 | `sha384-DVS+kFf9IpPVlytXq0TLSej8S+4h33OUch1X6zU1lytmCcj/4USs0ufmUwDsfVkX` | /partneri: animace i pro pravidla, kontakt a řádky tabulky balíčků (2026-12-17) |
