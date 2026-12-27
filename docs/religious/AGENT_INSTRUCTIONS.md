# Religious Domain — Agent Instructions

**Bu domain'e dokunacak agent ilk burayı okur. Sonra `INDEX.md`'den ilgili dosyaya git.**

## Bu domain nedir?

Hac/umre paket fiyatı feed'i (`fetch-hac-fiyatlari.js`). Kaynak: **Diyanet İşleri Başkanlığı — Hac Hizmetleri Genel Müdürlüğü**. Fiyatlar **SAR** (Suudi Riyali) bazlı; TRY dönüşümü tüketici tarafında currency feed'i (`sar`) ile yapılır.

Akış: önce Diyanet sayfasını scrape dener (`(\d{2}[.,]\d{3})\s*SAR` regex, ≥3 eşleşme gerekir); yetersizse kod içi `BASELINE_2026` sabitini kullanır → `v1/religious/hac-fiyatlari.json`. Yılda ~1 kez değişen bir veri (yavaş feed).

## Kırmızı çizgiler (taviz yok)

- **Scrape kırılgan, baseline güvenli:** Diyanet HTML yapısı değişebilir. Scrape ≥3 SAR değeri bulamazsa `null` döner ve `BASELINE_2026` korunur. Scrape'e tam güvenip baseline'ı silme.
- **Stale eşiği 13 ay:** `bulletin_date` > 13 ay eski ise `is_stale: true`. Hac fiyatı yıllık açıklandığı için eşik uzun; bunu currency'nin 5 dk mantığıyla karıştırma.
- **Baseline yıl güncelleme disiplini:** Yeni yıl fiyatları (ör. 2027) çıkınca `BASELINE_2026` → yeni yıl bloğu güncellenir, `yil` + `bulletin_date` + `paketler[].sar` düzeltilir. Kaynak Diyanet resmi açıklaması olmadan rakam uydurma **YASAK** (hassas/dini konu — yanlış fiyat itibar riski).
- **SAR bazlı kalır:** Fiyatlar SAR cinsinden; TRY'ye çevirme feed içinde yapılmaz (kur oynak, tüketici `sar` kuruyla çevirir).
- **JSON şema geriye uyumluluğu:** `paketler[]` (tur/label/sar), `yil`, `bulletin_date`, `is_stale`, `source`, `source_url` alanları public sözleşme. Silmek/yeniden adlandırmak kırıcı.
- **Kaynak atfı korunur:** `source` (Diyanet) + `source_url` her zaman doğru ve dolu — resmi kaynak şeffaflığı bu feed'in meşruiyeti.
- **İçerik Türkçe, identifier İngilizce** (paket `label` Türkçe kullanıcı metni: "4 Kişilik Oda (Ekonomik)" — bu doğru, kullanıcıya görünür).

## Kaynak yapısı

```
scripts/
  └─ fetch-hac-fiyatlari.js   Diyanet scrape dene → yetersizse BASELINE_2026
                              is_stale = bulletin_date > 13 ay
                              git: commit + PUSH
                              sabitler: BASELINE_2026, STALE_THRESHOLD_MONTHS(13)

v1/religious/
  └─ hac-fiyatlari.json       { yil, bulletin_date, is_stale, source, source_url, paketler: [...] }
```

## Veri kaynağı

| Kaynak | Veri | Yöntem | Stale eşiği |
|---|---|---|---|
| Diyanet (`hacumre.diyanet.gov.tr`) | Hac paket fiyatları (SAR) | HTML scrape (regex) → baseline fallback | `bulletin_date` > 13 ay |

## Paket türleri (BASELINE_2026)

`4_kisilik_oda` (Ekonomik), `3_kisilik_oda`, `2_kisilik_oda`, `yakin_mesafe_min`, `yakin_mesafe_max` — her biri `{ tur, label, sar }`.

## Test gereksinimleri

- Bu domain için ayrı test dosyası **yok** (keşiften). Scrape regex veya `isStaleCheck` mantığı karmaşıklaşırsa saf fonksiyon + `node:test` doğru refleks (currency deseni).

## Gotcha'lar / öğrenmeler (keşiften)

- **Üç durum:** (a) güncel veri var + scrape yeni şey getirmedi → sadece `updated_at` tazele; (b) mevcut veri var ama eski → koru + `is_stale` güncelle; (c) hiç veri yok → `BASELINE_2026` yükle.
- **Regex formatı:** SAR rakamı `26.000 SAR` veya `26000 SAR`; nokta binlik ayıracı, kaldırılıp parse edilir.
- **Yavaş feed:** 5 dk cron değil; workflow (`update-hac.yml`) seyrek çalışır (yıllık veri).

## Cross-cutting bağımlılıklar

- **currency** — `sar` kuru ile TRY dönüşümü tüketici tarafında (feed SAR bırakır).
- Ortak felsefe: kaynak → fallback (baseline) → `is_stale` → git commit (bkz. `docs/DOMAIN-INDEX.md`).
