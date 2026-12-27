---
name: currencies-domain
description: TR döviz + altın/gümüş/platin + cross-rate para birimi statik API domain'ine dokunacak agent'ın ilk okuması gereken giriş dosyası. TCMB kaynağı, fallback zinciri, altın coin türetme, is_stale sözleşmesi ve git-commit pipeline'ını içerir.
---

# Currencies Domain — Agent Talimatı

> Last verified against code: 2026-07-13

Bu dosya `scripts/fetch-rates.js` + `scripts/parse-tcmb.js` domain'ine dokunacak agent'ın **ilk okuması gereken** giriş noktasıdır. Önce kök [../MODULE-INDEX.md](../MODULE-INDEX.md) okunmuş olmalıdır.

## Bu Domain'in Ne Olduğu (ve Ne OLMADIĞI)

Currencies domain'i, TR merkezli döviz + değerli metal fiyatlarını çoklu kaynaktan toplayıp iki JSON dosyasına yazan bir **statik veri üreticisidir**:
- `v1/currencies/try-full.json` — zengin format: her para birimi/altın için `{bid, ask, source, updated_at, stale}` (`fetch-rates.js:454`).
- `v1/currencies/try.json` — fawaz-uyumlu sade format: para birimi başına tek `1/ask` değeri, altın hariç (`fetch-rates.js:463`).

**Bu bir web sunucusu / REST endpoint DEĞİLDİR.** Hiçbir HTTP handler, route, controller yok. "Endpoint" = jsDelivr'in git'teki JSON'u servis etmesi. Çalışma zamanı = GitHub Actions cron (`update.yml`, `*/5 * * * *`). Kod çıktısını **git commit + push** ile yayınlar (`fetch-rates.js:490-521`).

**Bu bir para defteri / ledger DEĞİLDİR.** Bakiye, işlem, kullanıcı yok — yalnızca son okunan piyasa fiyatlarının anlık görüntüsü.

## Komşu Sınırlar (KARIŞTIRMA)

| Modül/Domain | Sorumluluk | Konum | Sınır |
|---|---|---|---|
| **currencies (bu)** | Döviz + altın + metal fiyatı çek, `v1/currencies/*.json` yaz | `scripts/fetch-rates.js`, `scripts/parse-tcmb.js` | TCMB/truncgil/fawaz/cross-bank kaynaklarını birleştirir |
| **fuel** | Dizel/benzin fiyatı | `scripts/fetch-fuel-*.js` → `v1/fuel/` | Ayrı script, ayrı workflow, ayrı çıktı; currencies'e import YOK |
| **religious** | Hac paket fiyatı (SAR) | `scripts/fetch-hac-fiyatlari.js` → `v1/religious/` | Ayrı; currencies'e import YOK |
| **pipeline** | git-commit + is_stale + fallback disiplini | scriptler arası tekrar eden pattern | Currencies bu disiplinin **en olgun** uygulamasıdır (test kapısı, retry, race koruması yalnızca burada) |

Tüketici: [kurpanel.com](https://kurpanel.com) `try-full.json`'u okur (README.md:140). Yani çıktı formatı **breaking change'e karşı hassas** — anahtar silme/yeniden adlandırma downstream'i kırar.

## Sub-Agent Akışı Zorlama (CRITICAL)

| Görev tipi | Zorunlu akış |
|---|---|
| Yeni TCMB para birimi ekleme (map'e satır) | builder + reviewer (TCMB_KEY_MAP + CORE_FOREX_KEYS + truncgil fallback map senkronu) |
| Yeni cross-rate kaynağı (yeni merkez bankası) ekleme | **investigator → planner → builder → reviewer** — CRITICAL (fallback zinciri + is_stale etkisi) |
| Altın coin premium katsayısı / türetme formülü değişimi | **investigator → planner → builder → reviewer** — CRITICAL (fiyat doğruluğu, downstream para hesabı) |
| Çıktı JSON şeması değişimi (`try-full`/`try` anahtar ekle/sil) | **investigator → planner → builder → reviewer** — CRITICAL (kurpanel breaking change) |
| `is_stale` / fallback mantığı değişimi | **investigator → planner → builder → reviewer** — CRITICAL (yanlış "taze" bayrağı → yanıltıcı fiyat) |
| Parse regex / number format düzeltmesi (`parseTR`) | builder + reviewer (test'i güncelle) |
| Timeout / retry ayarı | builder + reviewer |

## KIRMIZI ÇİZGİLER (file:line kanıtıyla)

1. **`fetch-rates.js` içinde `main()` git commit + push YAPAR — bu bir yan etki, salt-veri script değildir.** `execSync('git add v1/')` (`fetch-rates.js:494`), `git commit` (`:500`), `git push origin main` retry ile (`:503-521`). Test/lokal çalıştırmada bu satırlar gerçek commit üretebilir; yalnızca `process.argv[1] === import.meta.url` guard'ı ile `main()` koşar (`:524`). **Fonksiyonları test ederken `main()`'i çağırma** — `parseTR`, `computeIsStale`, `validateWithBigpara`, map'ler saf/export edilmiş; onları kullan.

2. **Resmi kaynak önce, fawaz yalnız fallback.** Kod içi kural (`fetch-rates.js:31`): "always fetch from official central bank API first; fawaz is fallback only — never the sole source for any currency." GEL/BYN/UZS/HUF her biri **önce** kendi merkez bankası (NBG/NBRB/CBU/Frankfurter) + TCMB ask ile cross-rate hesaplanır; yalnız o düşerse fawaz (`fetch-rates.js:300-350`). Bir para biriminin tek kaynağını fawaz yapma.

3. **`try.json` yalnızca para birimi içerir, altın hariç.** Filtre `!k.startsWith('x')` (`fetch-rates.js:467`) — `xau_*`/`xag_*`/`xpt_*` dışlanır. **Yeni bir para birimi anahtarını `x` ile başlatma** yoksa sade formattan sessizce düşer.

4. **Altın coin fiyatları truncgil'den DOĞRUDAN gelir; bigpara fallback'te TÜRETİLİR.** truncgil çalışırken çeyrek/yarım/tam/cumhuriyet gerçek piyasa `Alış/Satış` (`fetch-rates.js:253-261`). truncgil düşerse bigpara'nın yalnız gram fiyatından `weight × purity(0.916) × COIN_PREMIUM` ile hesaplanır (`fetch-rates.js:404-408`). Bu iki yol **farklı doğruluk** sunar — premium katsayıları tahmindir. Bkz. [10-gotchas.md](10-gotchas.md) #4.

5. **truncgil SSL sertifikası self-signed — `rejectUnauthorized:false` bilinçli.** `insecureAgent` (`fetch-rates.js:8`) yalnız truncgil için. **Bu agent'ı başka fetch'e taşıma** (fawaz/TCMB/cross-bank normal TLS kullanır). MITM riski farkındalıkla kabul edilmiş (public fiyat verisi, secret yok).

6. **`is_stale` bileşimi tek fonksiyonda merkezi.** `computeIsStale({truncgilOk, bigparaGoldOk, usedStaleGold, usedStaleForex, forexMissing})` (`fetch-rates.js:189`). Yeni bir "taze değil" koşulu bu fonksiyona eklenmeli, dağıtık `is_stale = true` ataması yapma. `isStale.test.js` bu fonksiyonu test eder — birlikte güncelle.

7. **TCMB başarısız olursa currency truncgil'den fallback'lenir, ama ayrı bir map ile.** `TRUNCGIL_CURRENCY_MAP` (`fetch-rates.js:266-278`) `TCMB_KEY_MAP`'ten AYRI ve farklı (örn. `ZAR`/`BHD` sadece truncgil fallback'inde var; `KWD` her ikisinde). Yeni TCMB para birimi eklerken bu ikinci map'i unutma → TCMB düştüğünde o para birimi kaybolur.

## is_stale Sözleşmesi (bu domain)

`is_stale: true` **yalnızca altın verisi eski demek DEĞİL** (README.md:52 basitleştirir). Gerçek koşullar (`computeIsStale`, `fetch-rates.js:189-191`):
- truncgil VE bigpara-gold ikisi de düştü, VEYA
- altın önceki JSON'dan restore edildi (`usedStaleGold`), VEYA
- temel forex önceki JSON'dan restore edildi (`usedStaleForex`), VEYA
- zorunlu forex (`usd/eur/gbp/chf`, `ESSENTIAL_FOREX`) eksik (`forexMissing`).

## Zorunlu Okumalar (bu domain'e dokunmadan önce)

- [10-gotchas.md](10-gotchas.md) — özellikle #1 (git yan etkisi test'te), #2 (concurrent Actions race), #4 (coin premium tahmin), #6 (iki ayrı truncgil currency map).
- [01-architecture.md](01-architecture.md) — kaynak → parse → withMeta → çıktı akışı, kaynak/fallback matrisi.
- [../pipeline/AGENT_INSTRUCTIONS.md](../pipeline/AGENT_INSTRUCTIONS.md) — git-commit + push race, workflow cron, test kapısı.

## Testler (bu domain)

`package.json:8` → `tests/parseTR.test.js`, `tests/maps.test.js`, `tests/isStale.test.js`, `tests/validateWithBigpara.test.js` — hepsi currencies'e ait, `node --test`. Saf fonksiyonları test eder; ağ/git YOK. Yeni saf mantık eklerken test ekle; `update.yml:33` `npm test`'i yeşil olmadan fetch adımına geçmez (test kapısı yalnız bu workflow'da).
