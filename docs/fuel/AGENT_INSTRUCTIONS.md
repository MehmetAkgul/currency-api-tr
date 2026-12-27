---
name: fuel-domain
description: AB (EuroOilWatch API) ve BDT/Orta Doğu (manuel baseline) dizel/benzin fiyatı statik API domain'ine dokunacak agent'ın giriş dosyası. İki farklı veri modeli (canlı API vs manuel), is_stale sözleşmesi ve git-commit disiplinini içerir.
---

# Fuel Domain — Agent Talimatı

> Last verified against code: 2026-07-13

Bu dosya `scripts/fetch-fuel-eu.js` + `scripts/fetch-fuel-bdt.js` domain'ine dokunacak agent'ın **ilk okuması gereken** giriş noktasıdır. Önce kök [../MODULE-INDEX.md](../MODULE-INDEX.md) okunmuş olmalıdır.

## Bu Domain'in Ne Olduğu (ve Ne OLMADIĞI)

Fuel domain'i iki **birbirinden bağımsız** dizel/benzin fiyatı üreticisidir. İkisi ayrı script, ayrı workflow, ayrı çıktı — ortak kod paylaşmazlar (kopyalanmış `gitCommit` dışında):

| Alt-domain | Veri modeli | Script | Workflow | Çıktı |
|---|---|---|---|---|
| **EU** | Canlı API (EuroOilWatch → EC Weekly Oil Bulletin) | `scripts/fetch-fuel-eu.js` | `update-fuel.yml` (Per 12:00 + Paz 08:00 UTC) | `v1/fuel/eu-diesel.json` |
| **BDT** | **Manuel baseline** — kod içi hardcoded, otomatik API YOK | `scripts/fetch-fuel-bdt.js` | `update-fuel-bdt.yml` (ayın 1'i 10:00 UTC) | `v1/fuel/bdt-diesel.json` |

**Bu bir web sunucusu DEĞİLDİR.** HTTP handler yok — statik JSON + git commit + jsDelivr CDN. "BDT" = Türkiye + Türki Cumhuriyetler + Orta Doğu bölge kümesi (`fetch-fuel-bdt.js:14-82`: `turkey`/`bdt`/`middle_east` region'ları), döviz kodu değil. Hedef kullanım: TR çıkışlı uluslararası kara nakliye / güzergâh maliyeti.

## Komşu Sınırlar (KARIŞTIRMA)

| Domain | Sorumluluk | Konum | Sınır |
|---|---|---|---|
| **fuel (bu)** | Dizel/benzin fiyatı | `scripts/fetch-fuel-*.js` → `v1/fuel/` | İki alt-script birbirine import ETMEZ |
| **currencies** | Döviz + altın | `scripts/fetch-rates.js` → `v1/currencies/` | fuel'e import YOK; BDT'deki `diesel_eur_per_liter` manuel, currencies'ten türetilmez. TRY dönüşümü **tüketici tarafında** currency feed ile yapılır |
| **religious** | Hac fiyatı | `scripts/fetch-hac-fiyatlari.js` → `v1/religious/` | Ayrı; hac ile fuel-bdt aynı "manuel baseline + stale" felsefesini paylaşır ama kod paylaşmaz |
| **pipeline** | git-commit + is_stale disiplini | scriptler arası tekrar | fuel bu disiplinin **basit** uygulaması (test kapısı, push retry, race koruması YOK) |

## Sub-Agent Akışı Zorlama (CRITICAL)

| Görev tipi | Zorunlu akış |
|---|---|
| EU ülke ekleme / EuroOilWatch alan eşleme (`dieselPrice` vb.) değişimi | builder + reviewer (`buildOutput` map + null guard) |
| BDT manuel fiyat güncelleme (baseline değeri) | builder + reviewer (BASELINE_DATA edit + `manually_updated` bugüne al) |
| BDT'ye yeni ülke/bölge ekleme | builder + reviewer (region şeması + `currency`/`diesel_<ccy>_per_liter` tutarlılığı) |
| Çıktı JSON şeması değişimi (`countries`/`regions` anahtar ekle/sil) | **investigator → planner → builder → reviewer** — downstream breaking risk |
| `is_stale` / stale eşiği (STALE_DAYS / STALE_THRESHOLD) değişimi | **investigator → planner → builder → reviewer** |

## KIRMIZI ÇİZGİLER (file:line kanıtıyla)

1. **BDT dizel fiyatları MANUEL — kod içinde hardcoded, otomatik güncellenmez.** `BASELINE_DATA` (`fetch-fuel-bdt.js:9-83`) elle bakılan referans değerler. Yorum açık: "Otomatik API yok. Haftalik manuel guncelleme gereklidir." (`:13`). Workflow (`update-fuel-bdt.yml`) yalnız `updated_at` tazeler + `is_stale` hesaplar — **fiyatı değiştirmez**. Fiyat güncellemek için `BASELINE_DATA`'yı elle düzenle VE `manually_updated`'ı bugüne çek (`:10`). "API varmış gibi güncelledim" yazma.

2. **BDT `is_stale` = `manually_updated` 7 günden eski mi.** `isStale(manuallyUpdated)` (`fetch-fuel-bdt.js:87-93`), `STALE_DAYS = 7` (`:85`). `manually_updated`'ı güncellemeden fiyat düzeltirsen bayrak yanlış "taze" kalır; hiç güncellemezsen 7 gün sonra `is_stale:true` olur ve workflow `::warning::` basar (`update-fuel-bdt.yml:41-46`).

3. **EU `is_stale` tamamen FARKLI anlam: fetch başarısız → önceki JSON korunur.** `fetch-fuel-eu.js:63-72` — `fetchEuroOilWatch()` throw ederse mevcut dosya okunur, `is_stale:true` işaretlenir; ilk çalışmada fallback dosyası yoksa `process.exit(1)` (`:71`). Yani EU'da stale = "API şu an ulaşılamadı", BDT'de stale = "insan 7 gündür güncellemedi". **İkisini aynı sözleşme sanma.** Fetch fail'de dosya silme YASAK.

4. **EU `dieselPrice != null` filtresi zorunlu.** `buildOutput` yalnız `c.dieselPrice != null` ülkeyi ekler (`fetch-fuel-eu.js:20`); `petrolPrice` null olabilir (`?? null`, `:24`). API'de dizel eksik ülke sessizce düşer — bu bilinçli.

5. **BDT scripti `git push` YAPMAZ; EU scripti YAPAR.** `fetch-fuel-bdt.js:gitCommit()` yalnız `git commit` (`:117`), push YOK. `fetch-fuel-eu.js:gitCommit()` `git commit` + `git push` (`:47`). Asimetri var — [10-gotchas.md](10-gotchas.md) #1. BDT commit'i Actions checkout state'ine bağlı; değiştirmeden önce nedeni araştır.

6. **`note` alanları veri değil UYARI — silme.** Subvansiyon/güvenlik notları: Suriye "guzergah guvenligini kontrol edin" (`fetch-fuel-bdt.js:79`), İran "Yogun subvansiyon" (`:73`), Irak "Devlet subvansiyonu" (`:67`). Tüketiciye giden meşru uyarı.

7. **Türkçe karaktersiz string bilinçli.** BDT baseline `Turkiye`/`Ozbekistan`/`Gurcistan` ASCII yazımlar (`fetch-fuel-bdt.js:16-80`) — encoding güvenliği. "Türkçe karakter ekleme" düzeltmesi encoding kırabilir; dokunma.

## is_stale Sözleşmesi (bu domain — İKİ FARKLI ANLAM)

| Alt-domain | `is_stale:true` ne demek | Tetikleyici | Kod |
|---|---|---|---|
| **EU** | EuroOilWatch API ulaşılamadı, veri önceki bültenden | fetch throw + fallback dosya | `fetch-fuel-eu.js:67` |
| **BDT** | İnsan 7+ gündür `manually_updated`'ı yenilemedi | `now - manually_updated > 7 gün` | `fetch-fuel-bdt.js:87-93` |

## Zorunlu Okumalar

- [10-gotchas.md](10-gotchas.md) — #1 (push asimetrisi), #2 (BDT manuel drift), #3 (EU tek kaynak, fallback zinciri yok), #4 (lokal çalıştırma git yan etkisi).
- [01-architecture.md](01-architecture.md) — iki alt-domain akışı, çıktı şeması, `buildOutput` haritaları.
- [../pipeline/AGENT_INSTRUCTIONS.md](../pipeline/AGENT_INSTRUCTIONS.md) — git-commit disiplini, test kapısının bu domain'de OLMADIĞI.

## Testler (bu domain)

**Yok.** `package.json:8` test scripti yalnız currencies test'lerini çalıştırır; fuel scriptleri için test dosyası YOK ve `update-fuel*.yml` workflow'ları `npm test` çalıştırmaz. KIRMIZI ÇİZGİ farkı: fuel değişikliği test kapısından geçmez — lokal `node scripts/fetch-fuel-eu.js` ile doğrula (git yan etkisine dikkat, [10-gotchas.md](10-gotchas.md) #4). `isStale`/`buildOutput` gibi saf mantık genişlerse `node:test` yazmak güçlü tavsiye (currencies deseni).
