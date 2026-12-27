# Currency Domain — Agent Instructions

**Bu domain'e dokunacak agent ilk burayı okur. Sonra `INDEX.md`'den ilgili dosyaya git.**

## Bu domain nedir?

Türkiye odaklı döviz + değerli metal feed'i. Ana kaynak **TCMB** resmi bid/ask kurları (22 döviz),
altın **truncgil** (gram + çeyrek/yarım/tam/cumhuriyet), gümüş/platin **fawaz** (fallback-only kaynak).
Ek dövizler doğrudan merkez bankası API'lerinden **cross-rate** ile türetilir:
GEL (NBG), BYN (NBRB), UZS (CBU), HUF (Frankfurter/ECB), IQD (fawaz).

Script cron ile (her 5 dk) çalışır, iki JSON üretir:
- `v1/currencies/try-full.json` — zengin format, her para için `{ bid, ask, source, updated_at, stale }`
- `v1/currencies/try.json` — fawaz-uyumlu tek-oran format (`1 / ask`), sadece dövizler (`x` ile başlayan metal key'leri hariç)

## Kırmızı çizgiler (taviz yok)

- **Kaynak önceliği (RULE — koddaki yorum):** Her zaman önce resmi merkez bankası API'si; **fawaz asla tek kaynak değil**, yalnız fallback. Bir döviz sadece fawaz'dan geliyorsa bu tasarım hatasıdır (IQD istisna — güvenilir resmi ücretsiz kaynak yok, açıkça belgeli).
- **Cross-rate formülü:** `1 CURRENCY = (TCMB USD/EUR ask) / (foreign_bank USD/EUR per CURRENCY)`. Referans olarak TCMB ask; TCMB düşerse truncgil ask fallback.
- **Gold fallback zinciri:** `truncgil → bigpara (gram + katsayılı türetme) → önceki JSON (is_stale)`. bigpara coin türetmesi sabit ağırlık + `COIN_PREMIUM` katsayıları kullanır; bu katsayılar piyasa kalibrasyonu, keyfi değiştirilmez.
- **Forex fallback:** TCMB düşerse truncgil currency map devreye girer (GitHub Actions IP block senaryosu). İkisi de düşerse `CORE_FOREX_KEYS` önceki JSON'dan restore + `usedStaleForex`.
- **`is_stale` doğruluğu:** `computeIsStale({ truncgilOk, bigparaGoldOk, usedStaleGold, usedStaleForex, forexMissing })` — mantık test ile korunur (`tests/isStale.test.js`); değiştirirsen testi güncelle.
- **`parseTR` dokunma tehlikesi:** Türkçe format `"45.823,50" → 45823.50`. Binlik nokta silinir, ondalık virgül noktaya çevrilir. `tests/parseTR.test.js` bunu kilitler.
- **JSON şema geriye uyumluluğu:** `try-full.json` / `try.json` şeması **public API**. kurpanel.com bunu tüketir. Alan eklemek OK; `bid`/`ask`/`try`/`date`/`is_stale` silmek/yeniden adlandırmak **kırıcı**.
- **SSL istisnası:** truncgil self-signed sertifika kullanır → `undici Agent({ connect: { rejectUnauthorized: false } })` yalnız truncgil host'u için. Bu istisnayı başka host'a genişletme.
- **Sanity check korunur:** `validateWithBigpara` USD sapması >%5 ise uyarır (fail etmez). Sessizce kaldırma.
- **CORS notu:** TCMB tarayıcıda CORS-blocked — bu script server-side (Actions) çalışır, tarayıcıdan değil.
- **İçerik Türkçe, identifier İngilizce.**

## Kaynak yapısı

```
scripts/
  ├─ fetch-rates.js    Ana orchestrator: tüm kaynakları Promise.all ile çeker,
  │                    normalize eder, fallback uygular, iki JSON yazar, git commit+push
  │   exports: parseTR, validateWithBigpara, computeIsStale,
  │            TCMB_KEY_MAP, GOLD_KEY_MAP, CORE_FOREX_KEYS, ESSENTIAL_FOREX
  └─ parse-tcmb.js     TCMB today.xml → { USD: {bid,ask}, ... } (xml2js), boş ForexBuying/Selling atlar
                       export: parseTCMB

tests/
  ├─ parseTR.test.js              Türkçe sayı parse
  ├─ maps.test.js                 TCMB_KEY_MAP / GOLD_KEY_MAP / CORE_FOREX_KEYS / ESSENTIAL_FOREX
  ├─ isStale.test.js              computeIsStale mantığı
  └─ validateWithBigpara.test.js  bigpara sapma uyarısı

v1/currencies/
  ├─ try-full.json   zengin bid/ask + metal (yazılır, commit edilir)
  └─ try.json        fawaz-uyumlu (yazılır, commit edilir)
```

## Veri kaynakları

| Kaynak | Veri | Rol |
|---|---|---|
| TCMB `today.xml` | 22 döviz resmi bid/ask | Birincil forex |
| truncgil `today.json` | Gram + çeyrek/yarım/tam/cumhuriyet altın; TCMB down ise döviz fallback | Birincil gold |
| bigpara (Hürriyet) | Gram altın (truncgil down fallback) + sanity check | Gold fallback + doğrulama |
| NBG / NBRB / CBU / Frankfurter | GEL / BYN / UZS / HUF cross-rate (USD veya EUR üzerinden) | Ek döviz |
| fawaz (jsDelivr) | XAG (gümüş), XPT (platin), IQD + GEL/BYN/UZS/HUF fallback | **Fallback-only** |

## Desteklenen çıktı key'leri

- **Forex (TCMB):** `usd eur gbp chf jpy sar aed azn cny kzt krw qar rub cad aud sek nok dkk ron pkr kwd xdr`
- **Ek (cross-rate):** `gel byn uzs huf iqd`
- **Metal:** `xau_gram xau_ceyrek xau_yarim xau_tam xau_cumhuriyet xag_gram xpt_gram`

## Test gereksinimleri

- `npm test` (= `node --test tests/*.test.js`) — GitHub Actions `update.yml`'de fetch'ten **önce** çalışır, kırmızıysa fetch olmaz.
- Yeni parse mantığı / yeni kaynak → ilgili `tests/*.test.js` güncellenir veya eklenir.
- Dış test framework (jest/vitest) **yok** — Node built-in `node:test` + `node:assert/strict` kullan.

## Gotcha'lar / öğrenmeler (keşiften)

- **TCMB IP block:** GitHub Actions runner IP'si bazen TCMB tarafından bloklanır → `fetchTCMBWithRetry(3)` + truncgil currency fallback bu yüzden var.
- **XDR boş alan:** TCMB bazı para birimleri için boş `ForexBuying/ForexSelling` döner → `parse-tcmb.js` bunları atlar.
- **Troy ons → gram:** XAG/XPT için `1 troy oz = 31.1035 g` sabiti; fawaz troy-oz cinsinden verir.
- **Git race:** 5 dk cron eşzamanlı çakışabilir → yazımdan önce `git pull --rebase`, push 3 kez retry.
- **`try.json` filtresi:** `x` ile başlayan (metal) key'ler compat formatta hariç tutulur; `1/ask` dönüşümü uygulanır.

## Cross-cutting bağımlılıklar

- **fuel / religious** — aynı fetch→normalize→fallback→stale→commit felsefesini paylaşır, ayrı script/cron.
- **kurpanel.com** — birincil tüketici; şema değişikliğinden önce kurpanel etkisini düşün.
