# Mekanik Metraj Ajan Sistemi

Mekanik tesisat projelerinden (sıhhi tesisat, ısıtma, doğalgaz, iklimlendirme, havalandırma, yangın) **metraj ve
keşif listesi (BOQ)** çıkaran bir yapay zekâ ajan ekibi.

Bu depo, sistemi ilk kez öğrenen bir mekanik mühendisi için hazırlandı. Yazılım bilmeniz gerekmez; hepsi Türkçe
konuşarak yönetilir.

---

## İçindekiler

1. [Bu sistem ne yapar?](#1-bu-sistem-ne-yapar)
2. [Ajan nedir? (5 dakikalık giriş)](#2-ajan-nedir-5-dakikalık-giriş)
3. [Ekip: 19 ajan](#3-ekip-19-ajan)
4. [Kurulum](#4-kurulum)
5. [İlk proje — adım adım](#5-ilk-proje--adım-adım)
6. [Klasör düzeni](#6-klasör-düzeni)
7. [Sözlük](#7-sözlük)
8. [Sonra ne okumalı?](#8-sonra-ne-okumalı)

---

## 1. Bu sistem ne yapar?

Siz bir proje klasörünü (DWG/DXF paftaları, PDF şartname, hesap raporu) gösterirsiniz. Sistem:

1. Belgeleri kayda alır, hangi mekanik sistemlerin projede olduğunu bulur.
2. Şartnameden malzeme şartlarını, markaları ve pozları çıkarır.
3. Sözleşme ve sorumluluk matrisinden **hangi işin sizde, hangisinin işveren ya da başka yüklenicide** olduğunu çıkarır.
4. Her sistemi ayrı bir uzman ajana saydırır/ölçtürür (borular çap bazında metre, cihazlar adet, kanallar m²…).
5. Bağımsız bir **denetçi** ajana yeniden saydırır, hataları buldurur, düzelttirir.
6. Sonucu Excel BOQ ve tedarikçi sipariş listesi olarak verir.

Sistem **karar vermez**, size sorar: belirsiz sembol, eksik kot, fire oranı, kapsam sorusu… Kaynağı olmayan hiçbir
miktar veya malzeme "kesin" diye yazılmaz.

---

## 2. Ajan nedir? (5 dakikalık giriş)

**Claude Code**, bilgisayarınızda çalışan bir yapay zekâ asistanıdır: dosyaları okur, komut çalıştırır, dosya yazar.
Onunla bir terminalde (komut penceresinde) Türkçe konuşursunuz.

**Ajan (alt ajan / subagent)**, Claude Code'un belirli bir işe odaklanmış bir kopyasıdır. Her ajanın bir **tanım
dosyası** vardır (`.claude/agents/<ad>.md`). Bu dosya ajana kim olduğunu, neye bakacağını, ne üreteceğini ve hangi
kurallara uyacağını söyler. Bir şantiyedeki ekibe benzetin:

| Şantiye | Bu sistem |
|---|---|
| Proje müdürü | **Siz** — kararları verirsiniz |
| Metraj şefi | **Koordinatör** — ana Claude oturumu; işi böler, ajanlara dağıtır, sonucu toplar |
| Sıhhi tesisat metrajcısı, ısıtma metrajcısı… | **Uzman ajanlar** — her biri tek sistemin metrajını yapar |
| Kontrol mühendisi | **Denetçi** ajan — başkalarının metrajını yeniden sayar |

Önemli noktalar:
- **Ajanlar birbirinin konuşmasını görmez.** Koordinatör her ajana görevini yazılı verir (proje, paftalar, kararlar).
- **Ajanlar sonuçlarını dosyaya yazar** (JSON). Excel bu dosyalardan üretilir; Excel elle düzeltilmez.
- **Kurallar dosyalardadır** (`ekip/` klasörü). Bir kuralı değiştirmek için o dosyayı değiştirirsiniz; ajan bir sonraki
  işte yeni kurala uyar.
- **Sistem öğrenir:** siz bir şeyi düzelttiğinizde koordinatör bunu `bilgi/` klasörüne yazar; sonraki projede aynı soru
  tekrar sorulmaz.

**Koordinatör nereden bilir?** Claude Code, klasördeki `CLAUDE.md` dosyasını her oturumda okur. Bu depodaki
`CLAUDE.md` koordinatörün görev tanımıdır.

---

## 3. Ekip: 19 ajan

```
Siz (mekanik mühendisi)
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
   │  ├─ havalandirma-kanal               fan, aspiratör, klima santrali, kanal, menfez, damper, duman kontrol
   │  ├─ yangin-sulu                      sprinkler, yangın dolabı, hidrant, yangın pompası
   │  └─ yangin-gazli                     aerosol, FM-200/Novec, CO2, taşınabilir söndürücü
   ├─ 3. Metraj — 2. dalga ............... 1. dalganın güzergâhları yüklendikten sonra
   │  ├─ aski-izolasyon                   boru/kanal askı ve konsolları, izolasyon
   │  └─ mekanik-otomasyon                BMS noktaları, kontrol vanaları, sensörler, termostatlar
   └─ 4. Kontrol ve teslim
      ├─ mekanik-gecis                    duvar/döşeme geçişleri, kovan, yangın durdurucu
      ├─ mekanik-hesap (istenirse)        pompa, basınç kaybı, ısı kaybı, kanal hızı kontrolleri
      ├─ mekanik-test                     basınç/sızdırmazlık testleri, denge ayarı, yol verme
      ├─ denetci                          bağımsız yeniden sayım/ölçüm, bulgular
      └─ siparis-listesi                  tedarikçiye verilecek sipariş listesi
```

Her projede hepsi çalışmaz: `mekanik-cizim-analiz` hangi sistemlerin projede olduğunu bulur, yalnız onların ajanları
çalışır. Ayrıntı: [`docs/02-EKIP-HIYERARSISI.md`](docs/02-EKIP-HIYERARSISI.md).

---

## 4. Kurulum

### 4.1 Gerekenler
- **Claude Code** — kurulum: <https://docs.claude.com/en/docs/claude-code/setup>. Bir Claude aboneliği gerekir.
- **Python 3.10+** ve iki kütüphane: `pip install ezdxf openpyxl pymupdf`
  (DXF okuma, Excel yazma, PDF okuma için; ajanlar bunları kullanır).
- **Git** (bu depoyu indirmek için).
- DWG paftaları için: DWG'yi DXF'e çevirecek bir araç (AutoCAD "Farklı Kaydet → DXF" ya da ücretsiz ODA File Converter).
  Ajanlar DWG'yi doğrudan okuyamaz, **DXF okur**.

### 4.2 Depoyu indirin
```bash
git clone https://github.com/HardLaz/mekanikajansistemi.git
cd mekanikajansistemi
```

### 4.3 Claude Code'u bu klasörde açın
```bash
claude
```
Claude Code açılınca `CLAUDE.md`'yi okur ve koordinatör olur. Ajanları görmek için `/agents` yazın; 19 ajan listelenir.

> İpucu: Koordinatör için güçlü bir model önerilir (`/model opus`). Ajanlar tanım dosyalarındaki `model: sonnet`
> satırıyla daha hızlı bir modelde çalışır; değiştirmek için yalnız o satırı düzenleyin.

---

## 5. İlk proje — adım adım

Ayrıntılı anlatım ve örnek konuşmalar: [`docs/03-ILK-PROJE-ADIM-ADIM.md`](docs/03-ILK-PROJE-ADIM-ADIM.md). Kısaca:

1. **Proje klasörünü verin.** Claude Code'a yazın:
   `Şu projenin mekanik metrajını çıkar: C:\Projeler\Ornek-Bina\`
   Koordinatör `projeler/ornek-bina/` çalışma klasörünü açar. Kaynak dosyalarınıza dokunmaz, yalnız okur.
2. **Hazırlık:** dört hazırlık ajanı çalışır. Koordinatör size bir **kapsam özeti** verir: bulunan sistemler, pafta
   sayısı, okunamayan dosyalar, belirsiz semboller, eksik kotlar, sorular (en fazla 5).
3. **Soruları cevaplayın.** Cevaplarınız kayda geçer; genel olanlar `bilgi/tercihler.md`'ye yazılır.
4. **Metraj:** sistem ajanları çalışır. İsterseniz ilerlemeyi `projeler/ornek-bina/GOREVLER.md`'de izleyin.
5. **Denetim:** denetçi yeniden sayar; bulgular sahibi ajana gider, düzeltilir.
6. **Çıktı:** `projeler/ornek-bina/cikti/` altında BOQ Excel'i ve sipariş listesi.
7. **Kontrol edin.** Bir yanlış görürseniz söyleyin ("radyatör sayısı 14 değil 16, kat planında iki tane eksik").
   Koordinatör ilgili ajana düzelttirir ve dersi `bilgi/` klasörüne yazar.

---

## 6. Klasör düzeni

| Yer | Ne var |
|---|---|
| `CLAUDE.md` | Koordinatörün görev tanımı ve iş akışı |
| `.claude/agents/` | 19 ajanın tanım dosyası |
| `ekip/ORTAK-KURALLAR.md` | Bütün ajanların uyduğu kurallar (kanıt, sayım, ölçüm, belirsizlik) |
| `ekip/VERI-SOZLESMESI.md` | Ajanların yazdığı JSON dosyasının biçimi, sistem kodları, kategoriler, birimler |
| `ekip/EXCEL-KALIBI.md` | BOQ Excel'inin ve sipariş listesinin düzeni |
| `ekip/ELEKTRIK-SINIRI.md` | Elektrik ekibiyle iş bölümü (çift sayım olmasın) |
| `bilgi/` | Ofis hafızası: tercihler, dersler, varsayılanlar, ajan notları, sembol sözlüğü |
| `ornekler/` | Örnek ajan çıktısı (JSON) ve örnek görev metni |
| `projeler/` | Sizin proje çalışma klasörleriniz (git'e gönderilmez) |
| `docs/` | Öğretim belgeleri |

---

## 7. Sözlük

| Terim | Anlamı |
|---|---|
| **BOQ** | Bill of Quantities — keşif/metraj listesi |
| **Kalem** | BOQ'daki bir satır (ör. "PP-R boru Ø25, 48,6 m") |
| **Net miktar** | Projeden ölçülen/sayılan miktar, firesiz |
| **Fire** | Kesim, zayiat payı; oranı kullanıcı verir, net miktardan ayrı tutulur |
| **RFI** | Request for Information — bilgi talebi; projede eksik/çelişkili bilgi için açılan soru |
| **Durum** | `VERIFIED` (kaynaktan doğrulandı) · `PROVISIONAL` (varsayıma dayanıyor) · `RFI_REQUIRED` (bilgi eksik) · `REJECTED` |
| **Sistem envanteri** | Projede hangi mekanik sistemlerin olduğu listesi (`var_mi: evet / hayır / belirsiz`) |
| **Dalga** | Birlikte (paralel) çalışan ajan grubu; 2. dalga 1. dalganın sonucuna ihtiyaç duyar |
| **Denetim bulgusu** | Denetçinin bulduğu hata (kritik / önemli / küçük) |
| **FOR REVIEW / FINAL** | Teslim statüsü: ilk teslim incelemeye; açık kritik konu kalmayınca FINAL |
| **Koordinatör** | Ana Claude oturumu; ekibin şefi |

---

## 8. Sonra ne okumalı?

1. [`docs/01-AJAN-SISTEMI-NASIL-CALISIR.md`](docs/01-AJAN-SISTEMI-NASIL-CALISIR.md) — sistemin mantığı, bir görevin yolculuğu
2. [`docs/02-EKIP-HIYERARSISI.md`](docs/02-EKIP-HIYERARSISI.md) — her ajanın ayrıntılı görevi
3. [`docs/03-ILK-PROJE-ADIM-ADIM.md`](docs/03-ILK-PROJE-ADIM-ADIM.md) — örnek konuşmalarla ilk proje
4. [`docs/04-AJANI-DUZENLEMEK.md`](docs/04-AJANI-DUZENLEMEK.md) — ajan dosyası nasıl okunur, nasıl değiştirilir, yeni ajan nasıl eklenir
5. [`docs/05-SIK-SORULANLAR.md`](docs/05-SIK-SORULANLAR.md)
6. [`ekip/ORTAK-KURALLAR.md`](ekip/ORTAK-KURALLAR.md) — en önemli dosya
