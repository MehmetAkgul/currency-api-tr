# currency-api-tr Domain Index

**Agent: göreve başlamadan önce ilgili domain klasörüne git, sonra `AGENT_INSTRUCTIONS.md` oku, sonra `INDEX.md`'den soru → dosya bul.**

> Bu dosya **root router**. Detay her domain'in kendi klasöründe.
> Doc sistemi ekurs-saas ADR-083 (3-katmanlı doc mimarisi) pattern'inden uyarlandı.

> **Not:** Bu proje bir SaaS backend değil — **serverless, statik JSON data-feed**. Server yok, DB yok,
> API key yok. GitHub Actions cron script'leri kaynakları çeker → `v1/**/*.json` dosyalarına yazar →
> git commit + push → jsDelivr CDN'den `Access-Control-Allow-Origin: *` ile servis edilir.
> `saas-core/CLAUDE.md` Spring/Vue/multi-tenancy disiplinleri bu repo'ya **uygulanmaz** (Node.js ESM script).
> Bu bilgi README.md + keşiften çıkarıldı (repo'da mimari ADR yok).

## Proje ne yapar?

Türkiye odaklı ücretsiz, açık kaynak **veri feed'i** — döviz, altın/değerli metal, yakıt ve hac fiyatları.
Resmi/kamu kaynaklardan (TCMB, merkez bankaları, EC bulletin, Diyanet) çeker, TRY bazlı normalize eder,
statik JSON olarak yayınlar. Ana tüketici: **kurpanel.com** (TR döviz & altın portföy hesaplayıcı).

## Görev türü → Domain klasörü

| Görev | Domain | Klasör | Script | Çıktı |
|---|---|---|---|---|
| Döviz kuru (TCMB bid/ask), altın, gümüş, platin, cross-rate (GEL/BYN/UZS/HUF/IQD), stale fallback | currency | `docs/currency/` | `fetch-rates.js`, `parse-tcmb.js` | `v1/currencies/try-full.json`, `try.json` |
| Yakıt fiyatları — EU dizel/benzin (EC bulletin) + BDT bölgesi (TR/BDT/Ortadoğu) | fuel | `docs/fuel/` | `fetch-fuel-eu.js`, `fetch-fuel-bdt.js` | `v1/fuel/eu-diesel.json`, `bdt-diesel.json` |
| Hac/umre paket fiyatları (Diyanet, SAR bazlı) | religious | `docs/religious/` | `fetch-hac-fiyatlari.js` | `v1/religious/hac-fiyatlari.json` |

## Cross-cutting (domain ötesi)

| Konu | Konum / kural |
|---|---|
| Fetch pipeline pattern (kaynak → normalize → fallback → stale → git commit) | Her domain `AGENT_INSTRUCTIONS.md`'de tekrarlanır; ortak felsefe aşağıda |
| Fallback zinciri felsefesi | resmi/kamu kaynak → ikincil kaynak → önceki JSON (`is_stale: true`) |
| `is_stale` bayrağı | Her feed JSON'unda `is_stale` alanı — veri bayat mı (kaynak down / eski bülten) |
| Türkçe sayı formatı parse | `parseTR("45.823,50") → 45823.50` (`fetch-rates.js` export) |
| CDN dağıtım | jsDelivr `cdn.jsdelivr.net/gh/MehmetAkgul/currency-api-tr@main/v1/...` — CORS `*` |
| Otomasyon | GitHub Actions cron (`.github/workflows/*.yml`), `contents: write` |
| Test | `node --test` (built-in), `tests/*.test.js` — dış test framework yok |
| Bağımlılık minimalizmi | Sadece `undici` + `xml2js`; başka runtime dep eklemek gerekçe ister |
| Ana tüketici | `~/Development/personal/saas/kurpanel/` (KP Jira) — kırıcı JSON şema değişikliği kurpanel'i bozar |

## Kırmızı çizgiler (tüm domain'ler — taviz yok)

- **Resmi/kamu kaynak önce:** İkincil/ücretsiz agregatör (ör. fawaz) **asla tek kaynak değil**, yalnız fallback.
- **JSON şema geriye uyumluluğu:** `v1/**` yayınlanmış şema public API sözleşmesidir; kırıcı değişiklik = tüketici (kurpanel) bozulur. Alan eklemek OK, silmek/yeniden adlandırmak kırıcı.
- **Stale şeffaflığı:** Kaynak düşerse eski veri **silinmez**, `is_stale: true` ile korunur — sessiz veri kaybı YASAK.
- **Secret / API key repo'da YASAK:** Bu feed'ler public kaynak kullanır; token gerektiren kaynak eklenirse GitHub Secrets.
- **İçerik Türkçe, identifier İngilizce:** Doc/yorum Türkçe; JSON key / değişken / dosya adı İngilizce (kebab veya snake).
- **Commit format:** Conventional Commits (`chore:`, `feat:`, `fix:`) — script'ler kendi commit'ini `currency-api-bot` olarak atar.

## Konvensiyon

- Bu dosya **tek dosya routing** — her domain'in detayı kendi klasöründe
- Yeni feed domain'i eklendiğinde:
  1. "Görev türü → Domain" tablosuna satır eklenir
  2. `docs/<domain>/AGENT_INSTRUCTIONS.md` yazılır
  3. `docs/<domain>/INDEX.md` yazılır
  4. `.github/workflows/update-<domain>.yml` cron eklenir
- Düzenleyen: doc-author agent

## Belirsizlik notu (dürüstlük)

- Repo'da **ADR / ARCHITECTURE.md / CLAUDE.md yok** — bu doc sistemi README.md + script/test kaynak
  okumasından (keşif) çıkarıldı. "İlgili ADR" referansları bu proje için mevcut değil; onun yerine
  script dosyası + README bölümü referans gösterilir.
- Jira projesi doğrulanamadı (kurpanel `KP` altına düşebilir — teyit edilmedi).
