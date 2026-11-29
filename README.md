# Yurtdışında Gayrimenkul: açık veri

Türkiye’de yaşayan yatırımcılar için yurt dışı gayrimenkul verileri. Her satırda kaynak ve son doğrulama tarihi bulunur. Kaynak site: https://yurtdisindagayrimenkul.com

Lisans: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Kullanırken "Kaynak: Yurtdışında Gayrimenkul" yazıp ilgili sayfaya bağlantı verin.

## Dosyalar

| Dosya | İçerik | Kaynak sayfa | Güncelleme |
|---|---|---|---|
| `veri/rakamlar.csv`, `veri/rakamlar.json` | Sitede kullanılan hızlı değişen rakamlar (eşikler, ücretler, istatistikler), her biri kaynak adı, kaynak bağlantısı ve son doğrulama tarihiyle. 120 günden eski rakam sitede yayımlanmaz. | https://yurtdisindagayrimenkul.com/rakamlar/ | Her gün siteden otomatik |
| `veri/golden-visa-endeksi.json` | Mülkle oturum veren programların eşik, koşul ve durumları (aylık endeks). | https://yurtdisindagayrimenkul.com/endeks/golden-visa/ | Her gün siteden otomatik |
| `veri/tcmb-yurt-disi-gayrimenkul-aylik.csv` | Türkiye’de yerleşiklerin yurt dışında gayrimenkul edinimi, aylık, milyon ABD doları (2026). | https://yurtdisindagayrimenkul.com/veri/yurt-disi-gayrimenkul-alimi/ | Ayda bir, TCMB açıklamasından sonra |
| `veri/tcmb-yurt-disi-gayrimenkul-yillik.csv` | Aynı kalem yıllık (2017–2025) ve yabancıların Türkiye’de net gayrimenkul alımı. 2025 öncü veridir. | Aynı | Ayda bir |

TCMB verisi: TCMB, Ödemeler Dengesi İstatistikleri (Tablo 2 ve 4). Yerleşiklerin alımı "Bilgi için: Gayrimenkul Edinimi", yabancıların alımı "Gayrimenkul (Net)" satırıdır; iki kalem aynı tanımla ölçülmez. TCMB ülke kırılımı vermez.

## Sınırlar

Genel bilgidir; kişiye özel yatırım, vergi ya da hukuk tavsiyesi değildir. Hata bildirimi: hello@yurtdisindagayrimenkul.com ya da bu depoda bir issue.
