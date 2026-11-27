# Veri sözleşmesi — ajan çıktı dosyası

Her ajan görevde verilen dosyaya yazar: `projeler/<proje>/ajan/<dosya>.json`. Excel ve denetim bu dosyalardan yapılır.
Örnek dosya: `ornekler/ornek-ajan-ciktisi.json`.

## 1. Dosya yapısı
```json
{
  "ajan": "isitma",
  "proje": "ornek-bina",
  "gorev": "GRV-0007",
  "tarih": "2026-01-15",
  "kalemler": [ ... ],
  "kayitlar": [ ... ],
  "rfi": [ ... ],
  "varsayimlar": [ ... ],
  "revizyon_islemleri": [ ... ],
  "ogrenilenler": [ "..." ]
}
```

## 2. Kalem alanları
| Alan | Zorunlu | Açıklama |
|---|---|---|
| `kod` | ✔ | `<SİSTEM>-<4 hane>`, dosyalar arasında tekil (ör. `ISI-0012`) |
| `sistem` | ✔ | Sahiplik tablosundaki kod; yalnız kendi kodun |
| `kategori` | ✔ | Aşağıdaki kategori harfi |
| `tanim` | ✔ | Proje/şartnamedeki tanım, birebir |
| `teknik_ozellik` | | Malzeme, çap, basınç sınıfı, kapasite, standart |
| `birim` | ✔ | `adet` `m` `m2` `kg` `set` `takım` `nokta` `sistem` |
| `net_miktar` | ✔ | Sayı; `RFI_REQUIRED`'da boş olabilir |
| `fire_orani` | | 0.05 gibi; yoksa boş |
| `poz_no` | | Şartname/birim fiyat pozu |
| `marka_model` | | Yalnız şartname/marka listesinden |
| `yontem` | ✔ | `DXF` `PDF_VEKTOR` `PDF_OLCEKLI` `YAZILI_OLCU` `CIZELGE` `HESAP` `SAYIM_METIN` `SAYIM_GORSEL` `VARSAYIM` |
| `kaynak` | ✔ | Liste: `{"dokuman": "...", "pafta": "...", "sayfa": "...", "not": "..."}` |
| `konum` | | Kat/zon/mahal |
| `durum` | ✔ | `VERIFIED` `PROVISIONAL` `RFI_REQUIRED` `REJECTED` |
| `varsayim_ref` / `rfi_ref` | | İlgili varsayım/RFI no |
| `guzergah` | | Borular için segment listesi: `{"pafta": "...", "baslangic": "...", "bitis": "...", "uzunluk_m": 4.2, "kot_m": 2.8, "dusey": false}` — `aski-izolasyon` ve `mekanik-gecis` bunu okur |

## 3. Kategoriler
| Harf | Kategori |
|---|---|
| A | Ana malzeme (boru, kanal, sac) |
| B | Ekipman ve cihaz (kombi, pompa, fan, radyatör, vitrifiye, klima ünitesi) |
| C | Ek parça (fittings, dirsek, T, redüksiyon, manşon) |
| D | Vana ve armatür (vana, çek valf, pislik tutucu, batarya, menfez, damper) |
| E | Taşıyıcı sistem (askı, kelepçe, konsol, profil, tij) |
| F | İzolasyon ve kaplama |
| G | Montaj işçiliği |
| H | Test ve devreye alma |
| I | Diğer (boya, etiket, belgeler, eğitim) |

## 4. Sistem kodları ve sahipleri
| Kod | Sistem | Sahibi |
|---|---|---|
| `SIH` | Sıhhi tesisat (bina içi temiz/sıcak/pis/yağmur suyu, vitrifiye, armatür) | `sihhi-tesisat` |
| `SUH` | Su hazırlama, depo, hidrofor, boyler, pompalar | `su-hazirlama-pompa` |
| `ISI` | Isıtma | `isitma` |
| `DGZ` | Doğalgaz iç tesisatı | `dogalgaz` |
| `IKL` | İklimlendirme (split, VRF, chiller, fan coil) | `iklimlendirme` |
| `HVA` | Havalandırma, kanal, duman kontrol | `havalandirma-kanal` |
| `YSU` | Sulu yangın söndürme | `yangin-sulu` |
| `YGZ` | Gazlı/aerosol söndürme, taşınabilir söndürücü | `yangin-gazli` |
| `AIZ` | Askı, konsol, izolasyon | `aski-izolasyon` |
| `MOT` | Mekanik otomasyon (BMS) | `mekanik-otomasyon` |
| `MGE` | Mekanik geçişler, yangın durdurucu | `mekanik-gecis` |
| `MTS` | Mekanik test ve devreye alma | `mekanik-test` |

`denetci`, `siparis-listesi`, `mekanik-hesap`, `kapsam-sorumluluk` **kalem yazmaz**.

## 5. Kayıtlar (`kayitlar`)
Kalem olmayan bilgiler. Her kaydın `tur` ve `id` alanı vardır.
| Tür | ID | Yazan | İçerik |
|---|---|---|---|
| `dokuman` | DOC | dokuman-kayit | dosya yolu, pafta no/adı, revizyon, ölçek, statü, okunabilir mi |
| `sartname` | SPC | sartname-marka | madde, gereklilik, birebir alıntı |
| `marka_model` | BMR | sartname-marka | ürün grubu, markalar, model, kaynak, `DOĞRULANDI`/`ÖNERİ` |
| `poz` | POZ | sartname-marka | poz no, tarif, birim, neleri kapsadığı |
| `kapsam` | KPS | kapsam-sorumluluk | iş kalemi, temin/montaj/test kimde, alıntı |
| `sistem` | SYS | mekanik-cizim-analiz | sistem kodu, `var_mi` (evet/hayır/belirsiz), kanıt, paftalar |
| `yukseklik` | YUK | mekanik-cizim-analiz | kat, kat yüksekliği, asma tavan, güzergâh kotu, kaynak |
| `sembol` | SMB | mekanik-cizim-analiz | blok adı, anlam, sistem, kaynak (lejant/kullanıcı) |
| `revizyon` | REV | mekanik-cizim-analiz | revizyon kodu, tarih, açıklama, etkilenen sistem |
| `hesap` | CLC | mekanik-hesap | konu, yöntem, girdiler, sonuç, kabul kriteri |
| `bulgu` | AUD | denetci | ciddiyet (kritik/önemli/küçük), kalem/kayıt, açıklama, kanıt, sahip ajan, durum (AÇIK/KAPALI) |

## 6. RFI ve varsayım
```json
{"id": "RFI-0003", "konu": "...", "eksik_bilgi": "...", "boq_etkisi": "...", "oncelik": "yüksek",
 "sistem": "ISI", "pafta": "M-03", "durum": "AÇIK"}
{"id": "VRS-ISI-01", "konu": "...", "varsayim": "...", "neden": "...", "etkilenen_kalemler": ["ISI-0004"],
 "onayli": false}
```
RFI ve varsayım numaraları proje içinde tekildir; çakışmayı önlemek için ajan önekini kullan (`RFI-ISI-01` gibi) ya da
koordinatörün verdiği aralığı kullan.
