# Excel kalıbı

Koordinatör ajan JSON'larını birleştirip Excel üretir (Python + openpyxl). Excel elle düzeltilmez; hata JSON'da düzeltilir.

## BOQ dosyası — `projeler/<ad>/cikti/BOQ_<ad>_<YYYYMMDD-HHMM>.xlsx`
| Sayfa | İçerik |
|---|---|
| `01 ÖZET` | Proje adı, tarih, teslim statüsü (FOR REVIEW/FINAL), sistem bazında kalem sayısı ve durum dağılımı, açık RFI sayısı, FINAL engelleri |
| `02 BOQ` | Ana liste: Sıra · Kod · Sistem · Kategori · Tanım · Teknik özellik · Poz no · Marka/model · Birim · Net miktar · Fire % · Fireli miktar · Durum · Kaynak · Konum · Not. Sistem başlık satırlarıyla gruplu (SIH, ISI, …), her grubun altında ara toplam yok (birimler farklı) |
| `03 DETAY` | Boru güzergâh segmentleri (pafta, başlangıç–bitiş, uzunluk, kot, düşey), sayım dökümü (pafta bazında adet) |
| `04 RFI` | Bütün RFI'lar: no, öncelik, konu, eksik bilgi, BOQ etkisi, durum, cevap |
| `05 VARSAYIMLAR` | Varsayımlar, onay durumu, etkilenen kalemler |
| `06 KAPSAM` | `kapsam-sorumluluk` tablosu (bizde / bizde değil, kaynak) |
| `07 DENETİM` | Denetim bulguları ve durumları |
| `08 DOKÜMANLAR` | Doküman listesi |

Renk anahtarı (Durum sütunu): `VERIFIED` yeşil · `PROVISIONAL` sarı · `RFI_REQUIRED` turuncu · `REJECTED` gri üstü çizili.
Başlık satırı koyu, filtreli, dondurulmuş. Sayılar Türkçe ondalık biçiminde (1.234,56).

## Sipariş listesi — `projeler/<ad>/cikti/SIPARIS_<ad>_<tarih>.xlsx`
Tedarikçiye verilir; BOQ detayı (kaynak, durum, kot) **yoktur**.
Sütunlar: Grup · Malzeme · Teknik özellik · Marka (şartnamedeki bütün markalar) · Poz no · Birim · Sipariş miktarı · Not.
- Sipariş miktarı = fireli miktar, **yukarı tam sayıya** yuvarlanır.
- Gruplar: Borular · Ek parçalar · Vanalar ve armatürler · Cihaz ve ekipman · Vitrifiye · Kanal ve menfez · İzolasyon ·
  Askı ve konsol · Yangın · Diğer.
- Kapsam dışı (işveren temini) kalemler girmez; `RFI_REQUIRED` kalemler "miktar bekleniyor" notuyla girer.
