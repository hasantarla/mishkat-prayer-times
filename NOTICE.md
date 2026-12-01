# Kaynak ve lisans bildirimi

## Namaz vakitleri

- **Kaynak:** T.C. Diyanet İşleri Başkanlığı — AwqatSalah namaz vakitleri servisi
  (`https://awqatsalah.diyanet.gov.tr`).
- **Kullanım:** Başkanlığın izniyle, Mişkat uygulaması (`com.ht.mishkat`) için.
  Erişim kimlik bilgisi bu depoda **tutulmaz**; CI secret'ı olarak saklanır.
- **Değişiklik:** Vakitler değiştirilmez; yalnızca `<il>.json` biçimine dönüştürülür
  (aynı saatler, `HH:mm`).
- **Atıf:** Uygulama içinde kaynak olarak "Diyanet İşleri Başkanlığı" gösterilir.
- **Kaldırma:** Başkanlığın talebi hâlinde yayın durdurulur, dosyalar ve sürüm
  kaldırılır.

Bu depo Başkanlığın resmî deposu değildir; bağımsız bir bireysel geliştirici
tarafından, yalnızca uygulamanın çevrimdışı çalışabilmesi için işletilir.

## Üretici

- Betik: `hasantarla/mishkat` → `data/scripts/fetch-diyanet-prayer-times.mjs`
- Biçim: `README.md` (schema 3)
