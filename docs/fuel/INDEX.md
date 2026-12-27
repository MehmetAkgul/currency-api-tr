---
name: fuel-index
description: Fuel domain (EU EuroOilWatch + BDT/Orta Doğu manuel) doc router. Göreve göre hangi dosyaya bakacağını söyler.
---

# Fuel Domain — Doc Index

> Last verified against code: 2026-07-13

Bir görev geldiğinde buradan başla — hangi doc'u açacağını bul, sadece onu oku.

İki bağımsız alt-domain: **EU** (canlı API) + **BDT** (manuel baseline). Detay için [01-architecture.md](01-architecture.md).

## Görev → Dosya Router

| Soru / Görev | Dosya |
|---|---|
| Domain ne yapar, EU vs BDT akış farkı, çıktı şeması | [01-architecture.md](01-architecture.md) |
| Agent disiplini, KIRMIZI ÇİZGİLER, is_stale iki-anlam, sub-agent akışı | [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md) |
| Geçmiş bug / risk: push asimetrisi, BDT manuel drift, EU tek kaynak, git yan etkisi | [10-gotchas.md](10-gotchas.md) |
| EU ülke ekleme / `dieselPrice` alan eşleme | [01-architecture.md](01-architecture.md) "EU akışı" + `fetch-fuel-eu.js:17-37` (`buildOutput`) |
| EU stale fallback davranışı | [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md) KIRMIZI ÇİZGİ #3 + `fetch-fuel-eu.js:63-72` |
| BDT/Orta Doğu manuel fiyat güncelleme | [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md) KIRMIZI ÇİZGİ #1-2 + `fetch-fuel-bdt.js:9-83` (`BASELINE_DATA`) |
| BDT stale eşiği (7 gün) | `fetch-fuel-bdt.js:87-93` (`isStale`, `STALE_DAYS`) |
| Yeni ülke birim/note tutarlılığı | [01-architecture.md](01-architecture.md) "BDT şeması" |
| git commit / push, cron, test kapısı (fuel'de YOK) | [../pipeline/AGENT_INSTRUCTIONS.md](../pipeline/AGENT_INSTRUCTIONS.md) |

## Dosya Listesi

| Dosya | İçerik |
|---|---|
| `AGENT_INSTRUCTIONS.md` | Domain disiplini, KIRMIZI ÇİZGİLER (file:line), is_stale iki-anlam, sub-agent akış tablosu |
| `INDEX.md` | Bu dosya — görev router |
| `01-architecture.md` | EU + BDT akış şeması, `buildOutput` haritaları, çıktı şeması, kaynak matrisi |
| `10-gotchas.md` | Living bug + risk kataloğu — push asimetrisi, manuel drift, EU tek kaynak |

## Kaynak Dosyaları (kod)

| Dosya | Rol |
|---|---|
| `scripts/fetch-fuel-eu.js` | EuroOilWatch API → `v1/fuel/eu-diesel.json`; fetch fail → önceki JSON + `is_stale:true` (fallback yoksa exit 1); git commit + PUSH |
| `scripts/fetch-fuel-bdt.js` | Kod içi `BASELINE_DATA` (manuel) → `v1/fuel/bdt-diesel.json`; yalnız `updated_at` tazele + `is_stale` (>7 gün); git commit (PUSH YOK) |
| `.github/workflows/update-fuel.yml` | EU cron: Per 12:00 + Paz 08:00 UTC |
| `.github/workflows/update-fuel-bdt.yml` | BDT cron: ayın 1'i 10:00 UTC + `::warning::` stale kontrol |
| `v1/fuel/eu-diesel.json` | EU çıktı (`countries: {CC:{...}}`) |
| `v1/fuel/bdt-diesel.json` | BDT çıktı (`regions: {turkey|bdt|middle_east:{...}}`) |

## Yeni Ülke / Fiyat Güncellerken

1. [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md) oku — **EU otomatik / BDT manuel** ayrımı kritik.
2. **EU:** kod genelde değişmez (API veriyi verir); yeni alan gerekiyorsa `buildOutput` (`fetch-fuel-eu.js:17`) güncelle.
3. **BDT:** `BASELINE_DATA` elle güncelle **+ `manually_updated` bugüne çek** (aksi halde stale bayrağı yanıltır).
4. `note` / `currency` / `diesel_<ccy>_per_liter` alan tutarlılığını koru; ASCII ülke adlarına dokunma.
5. Şema kırıcı mı? → downstream tüketici etkisini düşün, CRITICAL akışa yönlendir.
