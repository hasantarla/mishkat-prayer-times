# Mişkat — namaz vakitleri aynası (Diyanet AwqatSalah)

**Mişkat** uygulaması (`com.ht.mishkat`) için, **T.C. Diyanet İşleri Başkanlığı
AwqatSalah** namaz vakitleri servisinden üretilen aylık veri aynası.

Uygulamanın backend'i yoktur ve API erişimi kişisel kimlik bilgisi + kota ile
sınırlıdır; bu yüzden veri **bir kez** çekilip burada yayımlanır, uygulama yalnızca
kendi ilinin dosyasını indirir. Uygulama bu veriye erişemezse vakitleri cihazda
kendisi hesaplar.

## Yayın

Etiket: **`v1`** (sabit). Dosyalar her ayın 1'inde yerinde güncellenir.

| Dosya | İçerik |
|---|---|
| `MANIFEST.json` | Sürüm, kapsanan tarih aralığı (`from`/`to`), dosya başına sha256 + boyut |
| `MANIFEST.sig` | `MANIFEST.json`ın **ECDSA P-256 / SHA-256** imzası (base64, DER) |
| `0500.json` … `0580.json` | İl başına vakitler (`<stateId>.json`) |

İl dosyası biçimi (`schema: 3`):

```json
{
  "schema": 3,
  "from": "2026-11-30", "to": "2027-11-30",
  "source": "Diyanet İşleri Başkanlığı — AwqatSalah",
  "state": { "id": 506, "code": "ANKARA", "name": "ANKARA" },
  "dates": ["2026-11-30", "..."],
  "cities": [
    { "id": 9206, "name": "ANKARA", "center": true,
      "rows": [["06:15","07:44","12:42","15:10","17:31","18:55"], "..."] }
  ]
}
```

`rows` sütunları: **imsak, güneş, öğle, ikindi, akşam, yatsı** (yerel saat,
`HH:mm`). `dates[i]` ↔ `rows[i]`. `center: true` o ilin merkez ilçesidir.

## İmza

`MANIFEST.json` imzalanır; uygulama **gömülü** açık anahtarla doğrular ve imza
tutmazsa paketi hiç kullanmaz (cihazda hesaplanan vakitlere düşer). Böylece bu
depoya yazma yetkisi ele geçse bile zehirli vakit servis edilemez.

- Açık anahtar (X.509 SPKI, base64, P-256):

  ```
  MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEhAOPu8KcSTLzEU8dpXrh6eFhyFZ4QSPMExuSuVGTM9+QVdYYqusKDt7HcKoUPJniArSxyxWRKlA3WNWKkKpzgQ==
  ```

- Parmak izi (SPKI DER sha256): `b74ed2003f0d96abc349fa9b659c08042de745f9450b8ff709e9ed36dff0ff0f`

Kendin doğrulamak için:

```bash
base64 -d <<< "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEhAOPu8KcSTLzEU8dpXrh6eFhyFZ4QSPMExuSuVGTM9+QVdYYqusKDt7HcKoUPJniArSxyxWRKlA3WNWKkKpzgQ==" > public.der
openssl pkey -pubin -inform DER -in public.der -out public.pem

curl -sLO https://github.com/hasantarla/mishkat-prayer-times/releases/download/v1/MANIFEST.json
curl -sLO https://github.com/hasantarla/mishkat-prayer-times/releases/download/v1/MANIFEST.sig

base64 -d < MANIFEST.sig > MANIFEST.sig.der
openssl dgst -sha256 -verify public.pem -signature MANIFEST.sig.der MANIFEST.json
```

## Tazelik

Veri **bir yılı** kapsar (dün..+363 gün) ve **ayda bir** tazelenir; üretici betik
uygulama deposundadır (`data/scripts/fetch-diyanet-prayer-times.mjs`). Kimlik
bilgisi ve imza anahtarı yalnızca o deponun **secret**'larında tutulur, buraya
yazılmaz.

## Kaynak ve atıf

Namaz vakitleri **T.C. Diyanet İşleri Başkanlığı**nın AwqatSalah servisinden
alınmıştır (`https://awqatsalah.diyanet.gov.tr`). Bu depo Başkanlığın resmî deposu
değildir; yalnızca Mişkat uygulaması için üretilmiş bir aynadır.

- Uygulama içinde kaynak olarak **Diyanet İşleri Başkanlığı** belirtilir.
- Veri değiştirilmeden, yalnızca Mişkat'ın okuduğu biçime dönüştürülerek sunulur.
- Başkanlığın talebi hâlinde yayın durdurulur ve dosyalar kaldırılır.

Ayrıntı: [NOTICE.md](NOTICE.md)
