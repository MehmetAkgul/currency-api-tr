---
name: currencies-gotchas
description: Currencies domain'inin living bug + risk kataloğu — git yan etkisi test'te, concurrent Actions race, coin premium tahmini, iki ayrı truncgil map, SSL insecure agent.
---

# Currencies — Gotchas (Living Bug Catalog)

> Last verified against code: 2026-07-13

Bu domain'e dokunmadan önce oku. Her madde gerçek `file:line` taşır. Uydurma yok; kanıtlanamayan risk "doldurulacak" olarak işaretlidir.

---

## #1 — `fetch-rates.js` import'unda git yan etkisi riski (RİSK)

`main()` yalnız `process.argv[1] === fileURLToPath(import.meta.url)` guard'ı ile çalışır (`fetch-rates.js:524`) — bu doğru pattern. Ama `main()` içinde `execSync('git add v1/')` (`:494`), `git commit` (`:500`), `git push origin main` (`:505`) ve `git pull --rebase` (`:485`) **gerçek repo mutasyonu** yapar.

**Risk:** Bir test veya araç yanlışlıkla `main()`'i çağırırsa lokal repo'ya commit/push girişimi olur. Ayrıca script çalışırken CWD repo kökü varsayılır (`v1/currencies/...` göreli path, `:421`, `:490`).
**Doğru çözüm:** Fonksiyon test/import ederken `main()` çağırma. Saf, ağ/git'siz export'ları kullan: `parseTR` (`:11`), `computeIsStale` (`:189`), `validateWithBigpara` (`:143`), `TCMB_KEY_MAP`/`GOLD_KEY_MAP`/`CORE_FOREX_KEYS`/`ESSENTIAL_FOREX`. Mevcut testler (`tests/*.test.js`) doğru şekilde yalnız bunları import eder.

---

## #2 — Concurrent GitHub Actions push race (kısmen MİTİGE EDİLDİ)

`update.yml` her 5 dakikada bir çalışır ve `concurrency: group: rates-update, cancel-in-progress: false` (`update.yml:8-10`) ile serileştirilmeye çalışılır. Buna ek olarak script yazımdan **önce** `git pull --rebase` (`:485`) ve push'ta 3 denemeli retry + her denemeden sonra `pull --rebase` (`:503-521`) yapar.

**Risk:** `concurrency` kuyruğu + rebase-retry çoğu durumu kapatır; ama manuel `workflow_dispatch` + zamanlı çalışma çakışırsa yine de nadir push reddi olabilir. 3 deneme sonrası `process.exit(1)` (`:510`) — Actions run kırmızı olur.
**Doğru çözüm:** Var olan pattern korunsun. Push retry sayısını/rebase'i kaldırma. Cross-cutting detay: [../pipeline/10-gotchas.md](../pipeline/10-gotchas.md).

---

## #3 — TCMB IP bloğu → sessizce truncgil currency fallback'e düşer (BİLİNEN DAVRANIŞ)

`fetchTCMBWithRetry(3)` 3 deneme sonrası `null` döner (`fetch-rates.js:193-204`); yorumda "IP block in GitHub Actions" olası neden olarak yazılı (`:264`). TCMB null olunca currency `TRUNCGIL_CURRENCY_MAP`'ten gelir (`:266-292`) — bid/ask artık resmi değil, truncgil piyasa değeri.

**Risk:** Çıktı `sources`'ta `tcmb` yoksa değerler resmi değil ama `is_stale` **bu durumda otomatik true olmaz** (truncgil taze veri sağladı). Downstream "resmi TCMB" varsayarsa yanılır.
**Doğru çözüm:** Kaynak ayrımı `try-full.json`'daki her entry'nin `source` alanında görünür (`withMeta`, `:206`). Tüketici resmiyet gerekiyorsa `source === 'tcmb'` kontrol etmeli. Yeni kod bunu bozmamalı.

---

## #4 — Altın coin fiyatı bigpara fallback'te TÜRETİLMİŞ (tahmin) (BİLİNEN SINIRLAMA)

truncgil çalışırken çeyrek/yarım/tam/cumhuriyet gerçek piyasa değeri (`:253-261`). truncgil düşüp bigpara devreye girince coin fiyatları **gram fiyatından hesaplanır**: `bid × weight × purity(0.916) × COIN_PREMIUM` (`:404-408`), sabit katsayılar `COIN_PREMIUM = {ceyrek:1.0410, yarim:1.0400, tam:1.0337, cumhuriyet:1.0133}` (`:404`).

**Risk:** Premium katsayıları piyasa anlık değil, sabit tahmin — gerçek coin fiyatından sapabilir. Ağırlıklar (1.75/3.5/7/7.216 g) ve saflık (0.916 = 22k) sabit.
**Doğru çözüm:** Katsayı değişimi CRITICAL akış (investigator → planner → builder → reviewer). Fallback yolunun `source: 'bigpara'` olduğunu koru — tüketici türetilmiş fiyatı ayırt edebilsin. Kalıcı çözüm gerekirse ikinci gerçek coin kaynağı → ADR aday.

---

## #5 — truncgil için `rejectUnauthorized:false` (KABUL EDİLMİŞ RİSK)

`insecureAgent = new Agent({ connect: { rejectUnauthorized: false } })` (`fetch-rates.js:8`), yalnız `fetchTruncgil` dispatcher'ında kullanılır (`:20`). Yorum: "bypass truncgil's self-signed SSL certificate".

**Risk:** truncgil'e giden trafikte TLS doğrulaması yok → teorik MITM (public fiyat verisi, secret taşımaz — etki düşük).
**Doğru çözüm:** Bu agent'ı **başka hiçbir fetch'e taşıma**. TCMB/fawaz/cross-bank normal `fetch` (doğrulanmış TLS) kullanır. truncgil geçerli sertifikaya geçerse agent kaldırılabilir.

---

## #6 — İki ayrı truncgil currency map senkronsuzluğu (RİSK)

Para birimi map'leri iki yerde ve farklı: `TCMB_KEY_MAP` (22 currency, `:165-171`) ve `TRUNCGIL_CURRENCY_MAP` (TCMB fallback, `:266-278`). İkincisinde `ZAR`/`BHD` **var ama** `TCMB_KEY_MAP`'te yok; `CORE_FOREX_KEYS` (`:182-186`) sadece 22'yi listeler.

**Risk:** Yeni TCMB currency `TCMB_KEY_MAP`'e eklenip `TRUNCGIL_CURRENCY_MAP`'e eklenmezse, TCMB düştüğünde o currency **kaybolur** (fallback yok). Tersi: truncgil fallback'te olup `CORE_FOREX_KEYS`'te olmayan currency (ZAR/BHD) önceki-JSON restore'una dahil edilmez (`:439`).
**Doğru çözüm:** Yeni currency eklerken üç yeri birlikte gözden geçir: `TCMB_KEY_MAP`, `TRUNCGIL_CURRENCY_MAP`, `CORE_FOREX_KEYS`. `maps.test.js`'e assertion ekle.

---

## #7 — `try.json` `x` prefix filtresi currency'yi sessizce düşürebilir (RİSK)

Sade format `Object.entries(tryObj).filter(([k]) => !k.startsWith('x'))` (`:467`) ile altın/metal'i (`xau_*`, `xag_*`, `xpt_*`) dışlar.

**Risk:** İleride `x` ile başlayan bir **para birimi** anahtarı eklenirse (örn. teorik bir `xcd`), sade formattan sessizce düşer. Şu an gerçek currency `x` ile başlamıyor — risk potansiyel.
**Doğru çözüm:** Yeni currency anahtarını `x` ile başlatma; filtre altın/metal niyetli, currency değil.

---

## #8 — `git push origin main` hardcoded branch (BİLİNEN DAVRANIŞ)

`main()` doğrudan `git push origin main` (`:505`) ve `git pull --rebase origin main` (`:485`) yapar. Branch adı sabit.

**Risk:** Repo default branch `main` değilse (örn. `master`) pipeline kırılır. Şu an `main` (README.md CDN URL'leri `@main` kullanır) — tutarlı.
**Doğru çözüm:** Default branch değişirse bu iki satırı güncelle. Fuel/hac scriptleri sade `git push` (branch'siz) kullanır — asimetri (bkz. [../pipeline/10-gotchas.md](../pipeline/10-gotchas.md)).

---

## Gotcha Ekleme Disiplini

Yeni bug bulunca: numara ver, durum (OPEN/RESOLVED/RİSK/BİLİNEN DAVRANIŞ), gerçek `file:line`, risk + doğru çözüm yaz. Çıktı formatını/is_stale'i etkiliyorsa AGENT_INSTRUCTIONS.md KIRMIZI ÇİZGİLER'e de ekle. Kanıtlayamadığın riski "doldurulacak" bırak — UYDURMA.
