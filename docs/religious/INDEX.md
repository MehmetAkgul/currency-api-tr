# Religious Domain — Index

| Soru / Görev | Dosya / Kaynak |
|---|---|
| Bu domain nedir, kırmızı çizgiler? | `AGENT_INSTRUCTIONS.md` |
| Hac fiyatı fetch/scrape akışı | `scripts/fetch-hac-fiyatlari.js` (`main`, `tryScrapeDiyanet`) |
| Diyanet scrape regex | `scripts/fetch-hac-fiyatlari.js` (`(\d{2}[.,]\d{3})\s*SAR`) |
| Baseline fiyatlar (2026) | `scripts/fetch-hac-fiyatlari.js` (`BASELINE_2026`) |
| Stale eşiği (13 ay) | `scripts/fetch-hac-fiyatlari.js` (`isStaleCheck`, `STALE_THRESHOLD_MONTHS`) |
| Paket türleri | `AGENT_INSTRUCTIONS.md` "Paket türleri" + `BASELINE_2026.paketler` |
| SAR → TRY dönüşümü nerede | Tüketici tarafında, currency feed `sar` ile (feed SAR bırakır) |
| JSON şeması | `v1/religious/hac-fiyatlari.json` (çıktı) |
| Cron | `.github/workflows/update-hac.yml` |
| Kaynak atfı | `source` / `source_url` (Diyanet) |

## Yeni yıl fiyatı güncellerken

1. `AGENT_INSTRUCTIONS.md` oku — Diyanet resmi açıklaması olmadan rakam uydurma YASAK
2. `BASELINE_<yil>` bloğunu güncelle: `yil`, `bulletin_date`, `paketler[].sar`
3. `source` / `source_url` doğru ve dolu kalsın
4. Scrape hâlâ fallback; baseline'ı silme
5. Şema (`paketler` alanları) kırıcı mı? → tüketici etkisini düşün
