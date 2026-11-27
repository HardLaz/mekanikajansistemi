# 2. Ekip hiyerarşisi — hangi ajan ne yapar?

Bu belge 19 ajanın her birinin görevini, birbirine bağlılığını ve çalışma sırasını anlatır. Ajanların tam talimatı
`.claude/agents/<ad>.md` dosyalarındadır; burada özetlenmiştir.

## 2. Hiyerarşi

```mermaid
flowchart TD
    U[Kullanıcı - mekanik mühendisi] --> K[Koordinatör]
    K --> H[1 - Hazırlık]
    H --> DK[dokuman-kayit]
    H --> SM[sartname-marka]
    H --> KS[kapsam-sorumluluk]
    H --> MC[mekanik-cizim-analiz]
    K --> MT1[2 - Metraj 1. dalga]
    MT1 --> SH[sihhi-tesisat]
    MT1 --> SU[su-hazirlama-pompa]
    MT1 --> IS[isitma]
    MT1 --> DG[dogalgaz]
    MT1 --> IK[iklimlendirme]
    MT1 --> HV[havalandirma-kanal]
    MT1 --> YS[yangin-sulu]
    MT1 --> YG[yangin-gazli]
    K --> MT2[3 - Metraj 2. dalga]
    MT2 --> AI[askı-izolasyon]
    MT2 --> MO[mekanik-otomasyon]
    K --> KT[4 - Kontrol ve teslim]
    KT --> PG[mekanik-gecis]
    KT --> MH[mekanik-hesap - istenirse]
    KT --> TD[mekanik-test]
    KT --> DN[denetci]
    KT --> SL[siparis-listesi]
```

Metin hali:

```
Kullanıcı (mekanik mühendisi)
└─ Koordinatör
   ├─ 1. Hazırlık ........................ her projede
   │  ├─ dokuman-kayit                    belgeleri ve paftaları kayda alır (ilk çalışan)
   │  ├─ sartname-marka                   şartname, marka listesi, poz tarifleri
   │  ├─ kapsam-sorumluluk                hangi iş bizde, hangisi işveren/başka yüklenicide
   │  └─ mekanik-cizim-analiz             sistem envanteri, lejant, kotlar, şemalar, revizyonlar
   ├─ 2. Metraj — 1. dalga (paralel) ..... yalnız projede olan sistemler
   │  ├─ sihhi-tesisat                    temiz/sıcak/pis/yağmur suyu bina içi, vitrifiye, armatür
   │  ├─ su-hazirlama-pompa               depo, hidrofor, boyler, arıtma, yumuşatma, pompalar
   │  ├─ isitma                           kazan/kombi/ısı pompası, radyatör, yerden ısıtma, kollektör
   │  ├─ dogalgaz                         iç tesisat, sayaç, regülatör, baca, gaz alarm-kesme
   │  ├─ iklimlendirme                    split, VRF, chiller, fan coil, soğutma boruları, drenaj
   │  ├─ havalandirma-kanal               fan, aspiratör, KKS, kanal, menfez, damper, duman kontrol
   │  ├─ yangin-sulu                      sprinkler, yangın dolabı, hidrant, yangın pompası
   │  └─ yangin-gazli                     aerosol, FM-200/Novec, CO2, portatif söndürücü
   ├─ 3. Metraj — 2. dalga ............... 1. dalganın güzergâhları yüklendikten sonra
   │  ├─ aski-izolasyon                   boru/kanal askı ve konsolları, izolasyon (m / m²)
   │  └─ mekanik-otomasyon                BMS noktaları, kontrol vanaları, sensörler, termostatlar
   └─ 4. Kontrol ve teslim
      ├─ mekanik-gecis                    duvar/döşeme geçişleri, kovan, yangın durdurucu
      ├─ mekanik-hesap (istenirse)        pompa, basınç kaybı, ısı kaybı, kanal hızı kontrolleri
      ├─ mekanik-test                     basınç/sızdırmazlık testleri, denge ayarı, yol verme
      ├─ denetci                          bağımsız yeniden sayım/ölçüm, bulgular
      └─ siparis-listesi                  tedarikçiye verilecek sipariş listesi
```

**Toplam 19 ajan:** 4 hazırlık, 8 birinci dalga, 2 ikinci dalga, 5 kontrol/teslim. Hazırlık ajanlarından üçü
(`dokuman-kayit`, `sartname-marka`, `kapsam-sorumluluk`) ile `denetci` ve `siparis-listesi` elektrik ekibiyle
ortaktır; mekanik için ayrı not dosyası alırlar. Diğer 14 ajan mekaniğe özeldir.

Bir projede genelde hepsi çalışmaz: `mekanik-cizim-analiz` sistem envanterinde `var_mi: evet` dediği sistemlerin
ajanları çalışır, `belirsiz` olan sistem için önce RFI açılır.

---

## 3. Hazırlık ajanları

| Ajan | Neye bakar | Ne üretir |
|---|---|---|
| `dokuman-kayit` | Bütün mekanik DWG/DXF/PDF'ler, hesap raporu, şartname, tablolar | Doküman listesi (pafta no, revizyon, ölçek, statü), okunamayanlar, aynı paftanın eski/yeni revizyonları |
| `sartname-marka` | Mekanik özel teknik şartname, genel şartname, onaylı marka listesi, poz tarifleri | Malzeme gereklilikleri (malzeme, sınıf, basınç, standart), marka/model kayıtları, poz eşleme, şartnamede yazan test ve montaj şartları |
| `kapsam-sorumluluk` | Sözleşme, zeyilname/soru-cevaplar, sorumluluk matrisi, şartname kapsam notları | Her sistem için temin, imalat, montaj, bağlantı, test/devreye alma kimde — birebir alıntı ve sayfa atfıyla Excel; veri değiştirmez, denetçiye doğrulatılır |
| `mekanik-cizim-analiz` | Mekanik paftalar (plan, kolon şeması, izometri, detay, lejant), vaziyet, hesap raporu | Sistem envanteri (`var_mi`), lejant ve blok anlamları, katman eşlemesi, kat yükseklikleri ve tesisat kotları, şaftlar, tekrar eden birimler, revizyon kayıtları, belirsiz semboller listesi |

`mekanik-cizim-analiz` raporunun başında **yükseklik ve kot tablosu** olur (kat yüksekliği, asma tavan, boru/kanal
güzergâh kotları). Eksik kotlar kullanıcıya tek mesajda sorulur; düşey borular cevap gelene kadar bekler.

---

## 4. Metraj ajanları

Her sistem ajanı aynı biçimde çalışır: kendi sisteminin **cihazlarını sayar**, **borularını/kanallarını çap veya kesit
bazında güzergâh üzerinden ölçer**, **ek parça ve vanaları** şemadan sayar, her kalemi pafta/sayfa/poz ile bağlar.

### 4.1 `sihhi-tesisat` — sistem kodu `SIH`
- **Kaynak:** şartnamenin sıhhi tesisat bölümü, hesap raporunun sıhhi bölümü, plan ve kolon şemaları, vitrifiye
  pozları.
- **Çıkarır:** lavabo, klozet/alaturka, pisuvar, eviye, duş teknesi, batarya/armatür, aksesuar (kâğıtlık, sabunluk);
  temiz su ve sıcak su borusu (malzeme + çap bazında m); pis su ve bina içi yağmur suyu borusu (çap bazında m);
  fittings, vana, çek valf, pislik tutucu, rakor; yer süzgeci, temizleme kapağı, havalık, rogar klapesi; su sayacı.
- **Sınır:** bina dışı altyapı hatları (rögar, parsel bağlantısı) projede ayrı klasördeyse bu ajanın işi değildir;
  kapsam kararı `kapsam-sorumluluk` ve kullanıcı.

### 4.2 `su-hazirlama-pompa` — `SUH`
- **Çıkarır:** su deposu, hidrofor/basınçlandırma seti, boyler, güneş/ısı pompalı su ısıtıcı, arıtma, yumuşatma,
  sirkülasyon ve drenaj pompaları, genleşme tankı, makine dairesi kollektörleri ve vanaları.
- Projede yalnız şebeke bağlantısı ve kombi varsa bu ajan çalışmaz.

### 4.3 `isitma` — `ISI`
- **Kaynak:** şartnamenin ısıtma bölümü, hesap raporunun ısıtma bölümü (ısı kaybı → radyatör boyları), plan ve şemalar.
- **Çıkarır:** kazan/kombi/ısı pompası, baca seti; radyatör (tip ve boy bazında), radyatör vanası ve dönüş valfı,
  termostat; kollektör ve dolabı; yerden ısıtma borusu (m²/m); ısıtma borusu (malzeme + çap bazında m), ek parça,
  küresel vana, pislik tutucu, havalık, genleşme tankı.

### 4.4 `dogalgaz` — `DGZ`
- **Çıkarır:** iç tesisat borusu (çelik/bakır/PE, çap bazında m), ek parça, vana, sayaç bağlantı seti, regülatör,
  esnek bağlantı, baca, gaz alarm cihazı ve selenoid kesme vanası, kılıf boruları, boya.
- Projede doğalgaz bölümü kısa ve yalnız kombi beslemesiyse kullanıcı bunu `isitma` ile birleştirebilir.

### 4.5 `iklimlendirme` — `IKL`
- **Çıkarır:** split klima iç/dış ünite (kapasite bazında), VRF dış/iç üniteler, branşman kitleri, chiller, fan coil;
  bakır soğutucu akışkan borusu (çap bazında m), soğutma suyu boruları, yoğuşma drenaj borusu, kumanda, dış ünite
  konsolu, ilave soğutucu akışkan (kg, kaynakta yazıyorsa).

### 4.6 `havalandirma-kanal` — `HVA`
- **Çıkarır:** klima santrali (KKS/AHU), ısı geri kazanım, egzoz ve taze hava fanları, aspiratör, pencere tipi fan;
  dikdörtgen kanal (m², sac kalınlığı bazında) ve dairesel/spiral kanal (çap bazında m); flex kanal; menfez, difüzör,
  panjur, damper (VAV, yangın damperi, motorlu damper), susturucu; duman tahliye ve merdiven basınçlandırma fanları.

### 4.7 `yangin-sulu` — `YSU`
- **Çıkarır:** sprinkler başlıkları (tip bazında), yangın dolabı, hidrant, itfaiye bağlantı ağzı, alarm vanası istasyonu,
  akış anahtarı, yangın pompası seti, jokey pompası; yangın borusu (çelik, çap bazında m), ek parçalar, vanalar.
- Yangın algılama ve alarm **elektrik** ekibindedir.

### 4.8 `yangin-gazli` — `YGZ`
- **Çıkarır:** aerosol jeneratörleri (kg/tip bazında, mahal bazında), FM-200/Novec/CO2 tüpleri, boru ve nozullar,
  söndürme kontrol paneli ve aksesuarları (manuel boşaltma butonu, iptal butonu, flaşör, uyarı levhası); taşınabilir
  söndürücüler (ABC/CO2, kg bazında).
- Paneli kimin sayacağı projede net değilse elektrik ekibiyle çift sayım olmaması için koordinatör tek sahibe verir.

### 4.9 `aski-izolasyon` — `AIZ` (2. dalga)
- 1. dalga ajanlarının yüklediği boru ve kanal güzergâhlarını okur; **kendisi boru ölçmez**.
- **Çıkarır:** boru askı/kelepçe/konsol/tij (şartnamedeki aralığa göre adet), kanal askıları ve profilleri, sabit nokta,
  kompansatör; boru izolasyonu (malzeme + kalınlık + çap bazında m), kanal izolasyonu (m²), izolasyon kaplaması.
- Destek aralığı ve izolasyon kalınlığı şartnameden alınır; yoksa RFI.

### 4.10 `mekanik-otomasyon` — `MOT` (2. dalga)
- **Çıkarır:** BMS nokta listesi, kontrol paneli, sıcaklık/nem/basınç/CO2 sensörleri, motorlu vana ve aktüatörler,
  oda termostatları, sayaç okuma modülleri.
- Otomasyon kablolaması ve paneli elektrik/zayıf akım tarafındaysa sınırı `kapsam-sorumluluk` belirler.

---

## 5. Kontrol ve teslim ajanları

| Ajan | Ne yapar |
|---|---|
| `mekanik-gecis` — `MGE` | Boru ve kanalların duvar, döşeme, şaft ve yangın kompartımanı geçişlerini bulur: kovan (sleeve), karot, yangın durdurucu, yangın manşonu, sızdırmazlık. |
| `mekanik-hesap` | Yalnız istenirse: pompa basma yüksekliği, boru çapı ve basınç kaybı kontrolü, ısı kaybı ↔ radyatör boyu, kanal hızı. Sonuç BOQ'dan ayrı kontrol kaydıdır; metrajı değiştirmez. |
| `mekanik-test` — `MTS` | Şartnamedeki testleri ayrı kalem olarak çıkarır: basınç ve sızdırmazlık testi (sistem/kat bazında), dezenfeksiyon, denge ayarı, sisteme yol verme, eğitim, işletme-bakım kılavuzu. Miktarları yüklenmiş metrajdan alır. |
| `denetci` | Her sistemde miktarca en büyük kalemleri ve rastgele bir örneklemi kaynaktan yeniden sayar/ölçer; eksik, çift sayım, birim, çap, şartname uyumsuzluğunu bulgu olarak açar. Detay/not/lejant paftalarının hepsini okur. Bulgular sahibi ajana geri gönderilir (en fazla 2 tur). |
| `siparis-listesi` | Denetimden geçmiş metrajdan tedarikçi listesi üretir: gruplar (borular, ek parçalar, vanalar, cihazlar, vitrifiye, izolasyon, askı), marka/model/poz, fireli miktarın yukarı yuvarlanmış hali. |

---

## 6. İş akışı (fazlar)

1. **Açılış:** proje klasörü açılır, DWG'ler DXF'e çevrilir, çizim sağlığı (birim, XREF, katmanlar) kontrol edilir.
2. **Envanter:** `dokuman-kayit`.
3. **Şartname + çizim + kapsam:** `sartname-marka`, `mekanik-cizim-analiz`, `kapsam-sorumluluk` paralel.
4. **Kapsam onayı:** koordinatör kullanıcıya kısa özet verir — bulunan sistemler, pafta sayısı, okunamayanlar,
   belirsiz semboller, eksik kotlar, revizyonlar, çalışacak ajanlar. En fazla 5 kritik soru; engelleyici yoksa iş sürer.
5. **Metraj 1. dalga:** projede olan sistem ajanları paralel.
6. **Metraj 2. dalga:** `aski-izolasyon`, `mekanik-otomasyon` (güzergâhlar ve kotlar yüklendikten sonra).
7. **Kontroller:** `mekanik-gecis`; istenirse `mekanik-hesap`.
8. **Test:** `mekanik-test`.
9. **Denetim → düzeltme:** `denetci`; bulgular sahibine gider, düzeltilir, yeniden denetlenir.
10. **Excel ve sipariş listesi.**
11. **Teslim:** önce "FOR REVIEW"; açık kritik RFI, açık önemli bulgu, işlenmemiş revizyon, doğrulanmamış çizim birimi
    varken "FINAL" verilmez.
12. **Öğrenme:** kullanıcının düzeltmeleri ve denetim dersleri ofis hafızasına (`bilgi/`) yazılır; sonraki projede aynı
    soru tekrar sorulmaz.

---

## 7. Elektrikle sınır
Aynı projede elektrik ekibi de çalışıyorsa kimin neyi sayacağı: [`ekip/ELEKTRIK-SINIRI.md`](../ekip/ELEKTRIK-SINIRI.md).

## 8. Bağımlılık tablosu — kim kimin çıktısını okur?

| Ajan | Okuduğu çıktılar |
|---|---|
| `sartname-marka`, `kapsam-sorumluluk`, `mekanik-cizim-analiz` | `dokuman-kayit` doküman listesi |
| 1. dalga sistem ajanları | `mekanik-cizim-analiz` (semboller, kotlar, envanter), `sartname-marka` (tanım, marka, poz), `kapsam-sorumluluk` |
| `aski-izolasyon` | 1. dalga ajanlarının `guzergah` segmentleri + şartnamedeki askı aralığı ve izolasyon şartları |
| `mekanik-otomasyon` | 1. dalga ajanlarının motorlu vana/damper kalemleri |
| `mekanik-gecis` | 1. dalga `guzergah` segmentleri + mimari duvar/döşeme/yangın kompartımanı paftaları |
| `mekanik-test` | Bütün metraj JSON'ları + şartnamenin test maddeleri |
| `denetci` | Bütün JSON'lar + kaynak belgeler (bağımsız) |
| `siparis-listesi` | Denetimden geçmiş bütün JSON'lar |

## 9. Projeye göre hangi ajanlar çalışır?

| Proje türü | Tipik olarak çalışan sistem ajanları |
|---|---|
| Küçük ofis/idari bina (kombili) | sihhi-tesisat, isitma, dogalgaz (veya isitma içinde), iklimlendirme (split), havalandirma-kanal (aspiratör), yangin-gazli (söndürücü) |
| Konut (çok katlı) | sihhi-tesisat, isitma, dogalgaz, havalandirma-kanal, yangin-sulu (yangın dolabı), su-hazirlama-pompa (hidrofor) |
| Hastane / AVM / otel | hepsi; `mekanik-otomasyon` ve `mekanik-hesap` dahil |
| Sanayi tesisi | su-hazirlama-pompa, havalandirma-kanal, yangin-sulu, yangin-gazli, isitma (kazan dairesi) |

Kesin listeyi her projede `mekanik-cizim-analiz`'in sistem envanteri verir.
