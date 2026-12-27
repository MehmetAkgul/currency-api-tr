# Currency Domain — Index

| Soru / Görev | Dosya / Kaynak |
|---|---|
| Bu domain nedir, kırmızı çizgiler? | `AGENT_INSTRUCTIONS.md` |
| Kaynak önceliği / fawaz neden tek kaynak olamaz? | `AGENT_INSTRUCTIONS.md` "Kırmızı çizgiler" + `scripts/fetch-rates.js` (RULE yorumu, satır ~31) |
| TCMB XML parse | `scripts/parse-tcmb.js` (`parseTCMB`) |
| Ana orchestrator akışı (kaynak→normalize→fallback→yaz→commit) | `scripts/fetch-rates.js` (`main`) |
| Cross-rate formülü (GEL/BYN/UZS/HUF/IQD) | `scripts/fetch-rates.js` (bölüm 3) + README "Additional" |
| Gold fallback zinciri (truncgil→bigpara→stale) | `scripts/fetch-rates.js` (bölüm 2, 4, 5) + README "Gold fallback chain" |
| bigpara coin türetme katsayıları (`COIN_PREMIUM`) | `scripts/fetch-rates.js` (bölüm 4) |
| `is_stale` ne zaman true olur | `computeIsStale` + `tests/isStale.test.js` |
| Türkçe sayı parse (`45.823,50`) | `parseTR` + `tests/parseTR.test.js` |
| bigpara sapma sanity check | `validateWithBigpara` + `tests/validateWithBigpara.test.js` |
| Key map'ler (TCMB/gold/core forex) | `tests/maps.test.js` + `fetch-rates.js` export |
| JSON çıktı şeması / örnek response | `README.md` "Response Format" + `v1/currencies/try-full.json` |
| Desteklenen para/metal listesi | `README.md` "Supported Currencies" + AGENT_INSTRUCTIONS "Desteklenen çıktı key'leri" |
| CDN endpoint URL | `README.md` "Endpoints" (`cdn.jsdelivr.net/gh/...@main/v1/currencies/`) |
| Cron / otomasyon | `.github/workflows/update.yml` (`*/5 * * * *`) |
| SSL self-signed istisnası (truncgil) | `fetch-rates.js` (`insecureAgent`) |
| Ana tüketici | `~/Development/personal/saas/kurpanel/` |

## Yeni feature / kaynak eklerken

1. `AGENT_INSTRUCTIONS.md` oku — kaynak önceliği + fallback + is_stale + şema uyumluluğu unutma
2. Resmi/kamu kaynak mı? Değilse yalnız fallback rolü tanımla
3. Test yaz/güncelle (`node:test`, `tests/*.test.js`)
4. Script'e ekle (`fetch-rates.js`), fallback + stale davranışı tanımla
5. `npm test` yeşil → cron zaten çeker
6. JSON şema kırıcı mı? → kurpanel etkisini kontrol et
