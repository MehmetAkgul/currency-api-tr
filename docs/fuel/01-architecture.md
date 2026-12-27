---
name: fuel-architecture
description: Fuel domain'inin EU + BDT akış şeması, buildOutput haritaları, çıktı şeması, is_stale iki-anlam ve git yayın disiplini.
---

# Fuel Domain — Mimari Genel Bakış

> Last verified against code: 2026-07-13

## NE: Tek Cümlede

İki bağımsız script dizel/benzin fiyatı üretir — EU canlı API'den (EuroOilWatch), BDT/Orta Doğu kod içi manuel baseline'dan — normalize eder, `is_stale` bayrağı ekler, `v1/fuel/*.json` yazar ve git ile jsDelivr CDN'e yayınlar.

## Katman Şeması — EU (`fetch-fuel-eu.js`)

```
GitHub Actions cron (update-fuel.yml, Per 12:00 + Paz 08:00 UTC)
        │  → npm ci → node scripts/fetch-fuel-eu.js      (npm test YOK)
        ▼
  main()  (fetch-fuel-eu.js:54)
        │
        ├── try: fetchEuroOilWatch()  (:8-15)  — GET eurooilwatch.com/api/v1/prices, 15s timeout
        │       └─ buildOutput(data, false)  (:17-37)
        │            └─ her ülke: dieselPrice != null ise countries[CC]={name,diesel,petrol??null}
        │
        └── catch: mevcut eu-diesel.json oku → {...existing, updated_at:now, is_stale:true}  (:65-68)
                   fallback dosyası da yoksa → process.exit(1)  (:71)
        ▼
  writeFile v1/fuel/eu-diesel.json → gitCommit(bulletin_date)  (:75-76)
        └─ git add + commit + PUSH  (:39-52)
```

## Katman Şeması — BDT (`fetch-fuel-bdt.js`)

```
GitHub Actions cron (update-fuel-bdt.yml, ayın 1'i 10:00 UTC)
        │  → npm ci → node scripts/fetch-fuel-bdt.js     (npm test YOK)
        ▼
  main()  (fetch-fuel-bdt.js:124)
        │
        ├── dosya yok → BASELINE_DATA yaz + is_stale hesapla  (:129-134)
        ├── dosya var → parse → {...existing, updated_at:now, is_stale:isStale(manually_updated)}  (:135-158)
        │       └─ stale && !existing.is_stale → console.warn "guncelleme gerekiyor"  (:152-154)
        └── parse hata → BASELINE_DATA'dan yeniden yaz  (:140-146)
        ▼
  writeFile v1/fuel/bdt-diesel.json → gitCommit()  (:161)
        └─ git add + commit  (PUSH YOK, :107-122)
        ▼
  Workflow adımı: is_stale true ise ::warning:: bas  (update-fuel-bdt.yml:41-46)
```

## SINIR: İki Alt-Domain Farkı (KARIŞTIRMA)

| Boyut | EU | BDT |
|---|---|---|
| Veri kaynağı | Canlı API (EuroOilWatch → EC bulletin) | Kod içi `BASELINE_DATA` (manuel) |
| Otomatik güncelleme | Evet (fetch) | **Hayır** (insan) |
| `is_stale` anlamı | API ulaşılamadı | `manually_updated` 30+ gün eski |
| git push | **Var** (`:47`) | **Yok** (yalnız commit, `:117`) |
| Cron | Per + Paz | Ayın 1'i |
| Çıktı kök anahtar | `countries` | `regions` (turkey/bdt/middle_east) |

## Çıktı Şeması

### `eu-diesel.json` (`buildOutput`, `fetch-fuel-eu.js:28-37`)
```
{ date, updated_at, bulletin_date, is_stale, source, source_url,
  countries: { <CC>: { name, diesel_eur_per_liter, petrol_eur_per_liter } } }
```

### `bdt-diesel.json` (`buildOutput`, `fetch-fuel-bdt.js:95-105` + `BASELINE_DATA` `:9-83`)
```
{ updated_at, manually_updated, is_stale, source, source_url, update_note,
  regions: {
    turkey:     { TR: { name, diesel_try_per_liter, currency:'TRY', note } },
    bdt:        { RU,KZ,AZ,UZ,GE,BY: { name, diesel_<ccy>_per_liter, diesel_eur_per_liter, currency } },
    middle_east:{ IQ,IR,SY: { name, diesel_eur_per_liter, currency, note } }
  } }
```
Ülke başına yerel para birimi alanı (`diesel_try_per_liter` / `diesel_rub_per_liter` ...) + normalize `diesel_eur_per_liter`. Yeni ülke eklerken bu iki-alan pattern'ini koru.

## Kaynak Matrisi

| Çıktı | Birincil kaynak | Fallback | Kod |
|---|---|---|---|
| `eu-diesel.json` ülkeleri | EuroOilWatch API | önceki JSON (`is_stale:true`); yoksa exit 1 | `fetch-fuel-eu.js:58-73` |
| `bdt-diesel.json` bölgeleri | Kod içi `BASELINE_DATA` (GlobalPetrolPrices.com referans) | mevcut dosya korunur, yalnız stale bayrağı güncellenir | `fetch-fuel-bdt.js:129-158` |

## warehouse/tenant

Yok — public, kimliksiz statik veri. Multi-tenancy disiplini bu domain'de geçersiz.

## Referanslar

- KIRMIZI ÇİZGİLER + is_stale iki-anlam: [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md)
- Bug/risk: [10-gotchas.md](10-gotchas.md)
- git/push/cron: [../pipeline/01-architecture.md](../pipeline/01-architecture.md)
