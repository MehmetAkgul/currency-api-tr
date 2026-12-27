# currency-api-tr — Docs Kök Router (MODULE-INDEX)

> Bu klasör yalnızca **kodla birebir yaşayan** teknik dokümantasyondur. Her görev başı **önce burayı** oku, göreve karşılık gelen domain'i bul, sadece o domain'in `AGENT_INSTRUCTIONS.md` + `INDEX.md`'sini aç.

## Proje Ne? (keşiften çıkarıldı — 2026-07-13)

`currency-api-tr` bir **statik veri API monorepo'sudur**. Backend/DB/sunucu YOK. Node.js (ESM, Node 20) scriptleri harici kaynaklardan veri çeker, `v1/**` altına JSON yazar, sonucu **git commit + push** eder; JSON'lar jsDelivr CDN üzerinden `Access-Control-Allow-Origin: *` ile servis edilir (GitHub Pages / raw-CDN pattern). "API sunucusu" = GitHub reposu + jsDelivr; çalışma zamanı = GitHub Actions cron.

İsim yanıltıcı: repo adı `currency-api-tr` olsa da **dört ayrı veri domain'i** barındırır (`.github/workflows/*.yml` + `scripts/fetch-*.js` kanıtı):

| Domain | Ne üretir | Script | Workflow | Çıktı |
|---|---|---|---|---|
| **currencies** | TR döviz (TCMB bid/ask) + altın/gümüş/platin + cross-rate para birimleri | `scripts/fetch-rates.js` | `.github/workflows/update.yml` (`*/5 * * * *`) | `v1/currencies/try-full.json`, `v1/currencies/try.json` |
| **fuel** | AB dizel/benzin (EuroOilWatch) + BDT/Orta Doğu dizel (manuel baseline) | `scripts/fetch-fuel-eu.js`, `scripts/fetch-fuel-bdt.js` | `update-fuel.yml` (Per 12:00), `update-fuel-bdt.yml` (ayın 1'i) | `v1/fuel/eu-diesel.json`, `v1/fuel/bdt-diesel.json` |
| **religious** | Diyanet Hac paket fiyatları (SAR) | `scripts/fetch-hac-fiyatlari.js` | `update-hac.yml` (ayın 1'i + Kasım) | `v1/religious/hac-fiyatlari.json` |
| **pipeline** (cross-cutting) | Fetch→JSON→git commit→push disiplini, `is_stale` sözleşmesi, fallback zinciri, test kapısı | tüm scriptlerde tekrar eden pattern | tüm workflow'lar | — |

> Not: Erken bir taramada bu repo "religious domain" olarak sınıflandırılmış olabilir — bu yalnızca `religious/hac-fiyatlari.json`'dan kaynaklanan **kısmi** görünümdür. Repo'nun ağırlık merkezi `currencies`'tir (5 dakikada bir çalışan tek yüksek-frekanslı domain); `religious` ayda-bir çalışan küçük bir domain'dir.

## Versiyon Tablosu

| Versiyon | Tarih | Değişiklik |
|---|---|---|
| 1.0.0 | 2026-07-13 | İlk tam doc-sistemi — 3 veri domain (currencies/fuel/religious) + pipeline cross-cutting. ShippingLot gelişmiş şablonu (MODULE-INDEX + domain başına AGENT_INSTRUCTIONS/INDEX/architecture/gotchas). |

## Görev → Domain Haritası

| Görev / Soru | Domain | Başlangıç dosyası |
|---|---|---|
| USD/EUR/altın kuru ekleme, TCMB parse, cross-rate para birimi, `try.json` formatı | **currencies** | [currencies/AGENT_INSTRUCTIONS.md](currencies/AGENT_INSTRUCTIONS.md) |
| Altın coin (çeyrek/yarım/tam) premium katsayısı, bigpara fallback, XAG/XPT | **currencies** | [currencies/INDEX.md](currencies/INDEX.md) |
| Yeni kaynak (yeni merkez bankası) ekleme, fallback zinciri | **currencies** | [currencies/01-architecture.md](currencies/01-architecture.md) |
| AB dizel/benzin ülke ekleme, EuroOilWatch alanı | **fuel** | [fuel/AGENT_INSTRUCTIONS.md](fuel/AGENT_INSTRUCTIONS.md) |
| BDT/Orta Doğu dizel manuel baseline güncelleme, stale uyarısı | **fuel** | [fuel/INDEX.md](fuel/INDEX.md) |
| Hac paket fiyatı güncelleme, Diyanet scrape, yıllık baseline | **religious** | [religious/AGENT_INSTRUCTIONS.md](religious/AGENT_INSTRUCTIONS.md) |
| `is_stale` sözleşmesi, git commit/push race, workflow cron, test kapısı | **pipeline** | [pipeline/AGENT_INSTRUCTIONS.md](pipeline/AGENT_INSTRUCTIONS.md) |
| Yeni domain (yeni statik veri seti) ekleme | **pipeline** | [pipeline/01-architecture.md](pipeline/01-architecture.md) |

## Cross-Cutting Kurallar (tüm domain'leri bağlar)

1. **JSON çıktı git'e commit edilir — statik CDN API.** Her script sonunda `git add v1/... && git commit && git push`. Çıktı bir HTTP endpoint değil, repo dosyasıdır. Detay: [pipeline/01-architecture.md](pipeline/01-architecture.md).
2. **`is_stale` sözleşmesi zorunlu.** Her domain çıktısında bir tazelik bayrağı vardır (`is_stale`); kaynak düşerse önceki JSON korunur ve bayrak `true` olur. Sözleşme domain'e göre değişir — [pipeline/AGENT_INSTRUCTIONS.md](pipeline/AGENT_INSTRUCTIONS.md) "is_stale Anlamı" tablosu.
3. **Resmi kaynak önce, üçüncü-parti fallback sonra.** `fetch-rates.js:31` kural yorumu: "always fetch from official central bank API first; fawaz is fallback only". Fallback zinciri domain-spesifik.
4. **Test kapısı sadece currencies workflow'unda var.** `update.yml:33` `npm test` çalıştırır; **fuel/hac workflow'ları test çalıştırmaz** (KIRMIZI ÇİZGİ farkı — [pipeline/10-gotchas.md](pipeline/10-gotchas.md) #1). `package.json:8` test scripti yalnızca `tests/*.test.js` (hepsi currencies'e ait).
5. **Türkçe içerik, İngilizce identifier.** Doc metni Türkçe; kod/JSON anahtarı/commit mesajı İngilizce (kod tabanında karışık — bazı log/commit mesajları Türkçe, bkz. domain gotcha'ları).

## Domain Doc Setleri Durumu

| Domain | AGENT_INSTRUCTIONS | INDEX | 01-architecture | 10-gotchas |
|---|---|---|---|---|
| currencies | ✅ | ✅ | ✅ | ✅ |
| fuel | ✅ | ✅ | ✅ | ✅ |
| religious | ✅ | ✅ | ✅ | ✅ |
| pipeline | ✅ | ✅ | ✅ | ✅ |

## ADR Durumu

Bu repo'da **ADR dizini YOK** (keşiften çıkarıldı — `docs/adr/` mevcut değil). Mimari kararlar şu an script içi yorumlarda ve bu doc'larda yaşıyor. Yeni mimari karar (örn. çıktı formatı v2, yeni CDN, DB'ye geçiş) gelirse `docs/adr/ADR-NNN-*.md` açılmalı ve buradan cross-ref bağlanmalı.
