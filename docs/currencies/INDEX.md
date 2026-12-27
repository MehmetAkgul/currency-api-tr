---
name: currencies-index
description: TR döviz + altın + cross-rate para birimi domain doc router. Göreve göre hangi dosyaya bakacağını söyler.
---

# Currencies Domain — Doc Index

> Last verified against code: 2026-07-13

Bir görev geldiğinde buradan başla — hangi doc'u açacağını bul, sadece onu oku.

Bu domain `scripts/fetch-rates.js` + `scripts/parse-tcmb.js` üzerinden `v1/currencies/try-full.json` + `v1/currencies/try.json` üretir. Web sunucusu DEĞİL — statik JSON + git commit + jsDelivr CDN. Sınır tanımı için [01-architecture.md](01-architecture.md).

## Görev → Dosya Router

| Soru / Görev | Dosya |
|---|---|
| Domain ne yapar, kaynak→parse→çıktı akışı, kaynak/fallback matrisi | [01-architecture.md](01-architecture.md) |
| Agent disiplini, KIRMIZI ÇİZGİLER, is_stale sözleşmesi, sub-agent akışı | [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md) |
| Geçmiş bug / risk: git yan etkisi, concurrent race, coin premium tahmin, iki truncgil map | [10-gotchas.md](10-gotchas.md) |
| Yeni TCMB para birimi ekleme | [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md) KIRMIZI ÇİZGİ #7 + [01-architecture.md](01-architecture.md) "Kaynak Matrisi" |
| Yeni cross-rate merkez bankası (GEL/BYN/UZS/HUF gibi) ekleme | [01-architecture.md](01-architecture.md) "Cross-Rate Kaynakları" |
| Altın coin premium / türetme formülü | [10-gotchas.md](10-gotchas.md) #4 + `fetch-rates.js:404-408` |
| `try.json` sade format / `1/ask` dönüşümü | [01-architecture.md](01-architecture.md) "Çıktı Formatları" |
| Türkçe sayı parse (`45.823,50` → `45823.50`) | `scripts/fetch-rates.js:11` (`parseTR`) + `tests/parseTR.test.js` |
| bigpara sanity check (%5 sapma uyarısı) | `scripts/fetch-rates.js:143` (`validateWithBigpara`) + `tests/validateWithBigpara.test.js` |
| git commit / push race, workflow cron, test kapısı | [../pipeline/AGENT_INSTRUCTIONS.md](../pipeline/AGENT_INSTRUCTIONS.md) |

## Dosya Listesi

| Dosya | İçerik |
|---|---|
| `AGENT_INSTRUCTIONS.md` | Domain-spesifik agent disiplini, KIRMIZI ÇİZGİLER (file:line), is_stale sözleşmesi, sub-agent akış tablosu |
| `INDEX.md` | Bu dosya — görev router |
| `01-architecture.md` | Kaynak→parse→withMeta→çıktı akışı, kaynak/fallback matrisi, çıktı formatları, katman haritası |
| `10-gotchas.md` | Living bug + risk kataloğu — git yan etkisi, concurrent Actions race, coin premium, iki truncgil map |

## Kaynak Dosyaları (kod)

| Dosya | Rol |
|---|---|
| `scripts/fetch-rates.js` | Ana orkestratör — tüm kaynakları çeker, birleştirir, JSON yazar, git commit/push eder |
| `scripts/parse-tcmb.js` | TCMB `today.xml` parse — `{USD:{bid,ask},...}` döner |
| `tests/parseTR.test.js` | `parseTR` Türkçe sayı format testi |
| `tests/maps.test.js` | `TCMB_KEY_MAP`/`GOLD_KEY_MAP`/`CORE_FOREX_KEYS`/`ESSENTIAL_FOREX` testi |
| `tests/isStale.test.js` | `computeIsStale` bileşim testi |
| `tests/validateWithBigpara.test.js` | bigpara %5 sapma uyarısı testi |
| `.github/workflows/update.yml` | Cron `*/5 * * * *` — npm test kapısı + fetch-rates.js |
| `v1/currencies/try-full.json` | Zengin çıktı (bid/ask + altın + meta) |
| `v1/currencies/try.json` | Sade çıktı (1/ask, altın hariç) |

## Kırmızı Çizgiler (özet — detay AGENT_INSTRUCTIONS.md)

1. `fetch-rates.js` `main()` git commit + push yapar — test'te `main()` çağırma, saf export'ları kullan.
2. Resmi kaynak önce, fawaz yalnız fallback (`fetch-rates.js:31`).
3. `try.json` altın hariç (`!k.startsWith('x')` filtresi) — yeni currency anahtarını `x` ile başlatma.
4. Altın coin: truncgil'de doğrudan, bigpara fallback'te türetilmiş (premium tahmin).
5. truncgil `rejectUnauthorized:false` yalnız truncgil'e ait — başka fetch'e taşıma.
6. `is_stale` tek fonksiyonda (`computeIsStale`) — dağıtık atama yapma.
7. TCMB currency ve truncgil-fallback currency **iki ayrı map** — yeni currency'de ikisini de güncelle.
