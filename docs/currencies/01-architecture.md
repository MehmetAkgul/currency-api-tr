---
name: currencies-architecture
description: Currencies domain'inin katman şeması, kaynak→parse→çıktı akışı, kaynak/fallback matrisi, çıktı formatları ve is_stale bileşimi.
---

# Currencies Domain — Mimari Genel Bakış

> Last verified against code: 2026-07-13

## NE: Tek Cümlede

Çoklu resmi + üçüncü-parti kaynaktan TR döviz + altın + metal fiyatını çeker, `withMeta` ile kaynak/timestamp/stale meta ekler, iki JSON'a yazar (`try-full.json` zengin, `try.json` sade) ve git commit + push ile jsDelivr CDN'e yayınlar.

## Katman Şeması

```
GitHub Actions cron (update.yml, */5 * * * *)
        │  → npm ci → npm test (KAPI) → node scripts/fetch-rates.js
        ▼
  main()  (fetch-rates.js:210)
        │
        │  Promise.all — 8 kaynak paralel (fetch-rates.js:214-223)
        ├── fetchTCMBWithRetry(3)   → parse-tcmb.js:parseTCMB()  (resmi bid/ask, 22 currency)
        ├── fetchTruncgil()          → altın (primary) + currency fallback  [SSL insecure agent]
        ├── fetchFawaz()             → XAG/XPT/IQD + cross-rate fallback
        ├── fetchBigpara()           → validation + altın fallback (truncgil down ise)
        ├── fetchNBG()   → 1 USD=X GEL
        ├── fetchNBRB()  → 1 USD=X BYN
        ├── fetchCBU()   → 1 USD=X UZS
        └── fetchFrankfurter() → 1 EUR=X HUF
        ▼
  Birleştirme (öncelik sırası)
   1. TCMB forex → tryObj[key] = withMeta(...)          (fetch-rates.js:236-244)
   2. truncgil altın (+ TCMB düştüyse currency fallback) (:247-292)
   3. cross-rate: GEL/BYN/UZS/HUF = TCMB ask / (foreign USD/EUR)  (:294-350)
      IQD = fawaz only (:353);  XAG/XPT = fawaz troy-oz→gram (:360-381)
   4. bigpara altın fallback (truncgil down ise, coin türetme) (:394-416)
   5. son çare: önceki try-full.json'dan restore → stale:true (:418-447)
        ▼
  computeIsStale(...)  (fetch-rates.js:451)
        ▼
  tryFull (:454) + tryCompat (:463)
        ▼
  git pull --rebase → writeFile → git add/commit → push (retry x3)  (:477-521)
        ▼
  v1/currencies/try-full.json + try.json  →  jsDelivr CDN (CORS *)
```

## SINIR: Katman Sorumlulukları

| Katman | Sorumluluk | Konum |
|---|---|---|
| **parse-tcmb** | TCMB `today.xml` çek + xml2js parse → `{CODE:{bid,ask}}`; boş `ForexBuying/Selling` atla | `scripts/parse-tcmb.js` |
| **fetch-rates (orkestratör)** | Tüm kaynakları çek, öncelik/fallback ile birleştir, meta ekle, iki formata yaz, git yayınla | `scripts/fetch-rates.js` |
| **withMeta** | Her entry'e `{source, updated_at, stale}` ekle | `scripts/fetch-rates.js:206` |
| **computeIsStale** | Tazelik bayrağını tek noktadan hesapla | `scripts/fetch-rates.js:189` |

## Kaynak Matrisi (NASIL — hangi veri nereden)

| Çıktı anahtarı | Birincil kaynak | Fallback | Kod |
|---|---|---|---|
| `usd..xdr` (22 forex, bid/ask) | TCMB (`TCMB_KEY_MAP`) | truncgil (`TRUNCGIL_CURRENCY_MAP`, yalnız TCMB düşerse) | `:236-292` |
| `xau_gram/ceyrek/yarim/tam/cumhuriyet` | truncgil (`GOLD_KEY_MAP`, doğrudan Alış/Satış) | bigpara (gram + coin türetme) → önceki JSON | `:253-261`, `:394-416` |
| `gel` | NBG + TCMB USD ask cross-rate | fawaz (`1/try.gel`) | `:300-311` |
| `byn` | NBRB + TCMB USD ask | fawaz | `:313-324` |
| `uzs` | CBU + TCMB USD ask | fawaz | `:326-337` |
| `huf` | Frankfurter (ECB) + TCMB EUR ask | fawaz | `:339-350` |
| `iqd` | fawaz only (güvenilir resmi kaynak yok) | — | `:353-357` |
| `xag_gram`, `xpt_gram` | fawaz troy-oz → gram (÷31.1035) | — | `:360-381` |

**Cross-rate formülü** (`:295`): `1 CURRENCY = (referans USD/EUR ask) / (yabancı bankanın USD/EUR başına CURRENCY değeri)`. Referans önce TCMB ask, TCMB düşerse `tryObj['usd'/'eur'].ask` (truncgil fallback değeri) (`:297-298`).

## Cross-Rate Kaynakları (yeni banka eklerken pattern)

Her cross-rate fetch fonksiyonu aynı iskeleti izler (`fetchNBG` kanonik, `:50-68`):
1. `fetch(url, {timeout 8s})`, `!res.ok → throw`.
2. Yanıttan USD (veya EUR) satırını bul, `rate/quantity` normalize et.
3. `isNaN || <= 0 → throw` (fail-fast doğrulama).
4. `catch → console.warn + return null` (asla exception yükseltmez — Promise.all bozulmaz).
5. `main()` içinde: banka değeri VE TCMB ask varsa cross-rate, yoksa fawaz fallback.
6. Başarılıysa `sources.push('<bank>')` (`:387-390`).

Yeni banka: fetch fonksiyonu ekle → `Promise.all`'a ekle → `main` içinde cross-rate + fawaz-fallback bloğu ekle → `sources.push`.

## Çıktı Formatları

### `try-full.json` (zengin — `fetch-rates.js:454`)
```
{ date, updated_at, is_stale, sources:[...], try: { usd:{bid,ask,source,updated_at,stale}, xau_gram:{...}, ... } }
```
Downstream tüketici kurpanel.com bunu okur (README.md:140). Anahtar silme/rename = breaking change.

### `try.json` (sade, fawaz-uyumlu — `fetch-rates.js:463`)
```
{ date, try: { usd: 0.021775, eur: 0.018699, ... } }   // değer = 1/ask
```
Filtre `!k.startsWith('x')` (`:467`) → altın/metal HARİÇ; yalnız `.ask` olan entry'ler `1/ask`'a çevrilir (`:469`).

## warehouse/tenant

Yok — bu tek-tenant, kimliksiz public veri API'si. Multi-tenancy disiplini bu domain'de **geçersiz**.

## Referanslar

- KIRMIZI ÇİZGİLER + is_stale sözleşmesi: [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md)
- Bug/risk: [10-gotchas.md](10-gotchas.md)
- git/push/cron pipeline: [../pipeline/01-architecture.md](../pipeline/01-architecture.md)
