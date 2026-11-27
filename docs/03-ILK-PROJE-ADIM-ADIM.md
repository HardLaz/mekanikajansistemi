# 3. İlk proje — adım adım

Örnek: 3 katlı, kombili bir idari bina. Proje klasörünüz `C:\Projeler\Ornek-Bina\` olsun: mekanik paftalar (DWG),
mimari paftalar, mekanik teknik şartname (PDF), hesap raporu (PDF), varsa sözleşme ve sorumluluk matrisi.

## Adım 0 — Hazırlık (bir kez)
- DWG'leri DXF'e çevirin (AutoCAD: `Farklı Kaydet → AutoCAD 2018 DXF`; ya da ODA File Converter). XREF'leri bağlayın
  (`BIND`). DXF'leri aynı klasörde ya da `projeler/ornek-bina/dxf/` altında tutun.
- Terminalde depo klasörüne gidip `claude` yazın.

## Adım 1 — İşi verin
```
Siz:  Şu projenin mekanik metrajını çıkar: C:\Projeler\Ornek-Bina\
```
Koordinatör çalışma klasörünü açar (`projeler/ornek-bina/`), ofis hafızasını okur ve `dokuman-kayit`'ı başlatır.
Bunu siz görmezsiniz; birkaç dakika sonra ilk rapor gelir.

## Adım 2 — Kapsam özeti gelir
Koordinatör hazırlık ajanlarından sonra şuna benzer bir özet verir:

```
Koordinatör:
Belgeler: 14 dosya — 6 mekanik pafta (DXF), 4 mimari, şartname (48 s.), hesap raporu (30 s.), sözleşme, matris.
Sistemler: SIH evet · ISI evet · DGZ evet · IKL evet (split) · HVA evet (aspiratör) · YGZ evet (söndürücü)
           YSU belirsiz (şartnamede bölüm var, çizimde yok) · SUH hayır · MOT hayır
Kapsam: vitrifiye ve armatür bizde; klima iç üniteleri işveren temini, montaj bizde (matris s.2) …
Çizim birimi: M-01…M-06 başlıkta mm, lejant ölçüleri cm diyor — cm alayım mı?
Yükseklikler: zemin 3,50 / 1. kat 3,20 bulundu; 2. kat ve asma tavan yükseklikleri yok.
Belirsiz semboller: "VNT-2" bloğu (lejantta yok, 4 adet, WC'lerde).
Çalıştıracağım ajanlar: sihhi-tesisat, isitma (doğalgaz dahil), iklimlendirme, havalandirma-kanal, yangin-gazli.
Sorular:
1. Çizim birimi cm mi?
2. 2. kat yüksekliği ve asma tavan yüksekliği?
3. VNT-2 nedir?
4. Sulu yangın (YSU) bu projede var mı?
```

## Adım 3 — Cevaplayın
```
Siz:  1) cm. 2) 2. kat 3,20, asma tavan her katta 2,70. 3) VNT-2 duvar tipi aspiratör. 4) Yok, şartname genel.
```
Koordinatör cevapları `proje.md`'ye, genel olanları (`VNT-2` sembolü) `bilgi/`'ye yazar ve metrajı başlatır.

> Engelleyici soru yoksa koordinatör cevabı beklemeden işe devam eder; cevap gelince ilgili ajanı yeniden çalıştırır.

## Adım 4 — Metraj
1. dalga ajanları paralel çalışır; sonra `aski-izolasyon`, `mekanik-gecis`, `mekanik-test`. İlerlemeyi görmek için:
```
Siz:  Durum nedir?
```
ya da `projeler/ornek-bina/GOREVLER.md` dosyasını açın.

## Adım 5 — Denetim ve düzeltme
Denetçi bulgu açarsa koordinatör ilgili ajana geri gönderir:
```
Koordinatör:
Denetim: 186 kalemin 31'i yeniden sayıldı. 2 önemli, 3 küçük bulgu.
 - AUD-0002 (önemli): 1. kat radyatör sayımı 14, denetçi 16 buldu (M-04 doğu cephesi). → isitma'ya geri gönderildi.
 - AUD-0004 (önemli): Ø20 PP-R sıcak su hattı gidiş olarak iki kez ölçülmüş. → sihhi-tesisat'a geri gönderildi.
```
Düzeltmeden sonra denetçi yalnız düzeltilenleri yeniden kontrol eder.

## Adım 6 — Çıktı
```
Koordinatör:
BOQ: projeler/ornek-bina/cikti/BOQ_ornek-bina_20260115-1630.xlsx
Sipariş: projeler/ornek-bina/cikti/SIPARIS_ornek-bina_20260115-1635.xlsx
186 kalem: 158 VERIFIED, 21 PROVISIONAL, 7 RFI_REQUIRED. Açık RFI: 5 (1 yüksek: doğalgaz sayaç yeri).
Statü: FOR REVIEW. FINAL engelleri: 7 RFI_REQUIRED kalem, 1 yüksek RFI.
En riskli varsayım: kat içi ısıtma dağıtım hatları asma tavanda (2,70) kabul edildi.
```

## Adım 7 — Kontrol ve düzeltme
Excel'i inceleyin. Yanlış görürseniz doğrudan söyleyin:
```
Siz:  Klozetler gömme rezervuarlı değil, yerden rezervuarlı. Bunu her projede lejanta bakarak ayır.
Koordinatör:  sihhi-tesisat'a düzelttiriyorum. "Her projede lejanta bakarak ayır" kuralını sihhi-tesisat notlarına yazdım.
```
Excel'i **elle düzeltmeyin**; düzeltme veride yapılır, Excel yeniden üretilir.

## Adım 8 — Kapanış
Koordinatör projede öğrenilenleri `bilgi/`'ye yazar ve size tek paragrafta söyler. Sonraki proje daha az soruyla başlar.

## İpuçları
- Kaynağını merak ettiğiniz her şeyi sorun: "Bu 48 m nereden çıktı? Paftada göster." Koordinatör pafta ve
  sayfayı, mümkünse görüntüsünü gösterir.
- Büyük projelerde (15+ pafta) koordinatör işi kat/zon bazında böler; aynı ajan birden çok görev alır.
- Bir ajanın sık yaptığı hatayı kural yapmak için: "Bunu isitma ajanına kural olarak yaz."
