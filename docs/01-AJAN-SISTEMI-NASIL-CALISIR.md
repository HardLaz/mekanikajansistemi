# 1. Ajan sistemi nasıl çalışır?

Bu belge sistemin mantığını anlatır. Yazılım bilgisi gerekmez.

## 1.1 Üç katman

```
┌──────────────────────────────────────────────┐
│  SİZ — kararlar, onaylar, düzeltmeler          │
└───────────────┬──────────────────────────────┘
                │ Türkçe konuşma
┌───────────────▼──────────────────────────────┐
│  KOORDİNATÖR (ana Claude oturumu)              │
│  CLAUDE.md'yi okur, işi böler, görev yazar,    │
│  sonuçları kontrol eder, size rapor verir      │
└───────────────┬──────────────────────────────┘
                │ yazılı görev metni (GRV no)
┌───────────────▼──────────────────────────────┐
│  UZMAN AJANLAR (.claude/agents/*.md)           │
│  her biri tek işi yapar, sonucu JSON'a yazar   │
└──────────────────────────────────────────────┘
```

## 1.2 Bir ajan dosyası neyden oluşur?

Örnek: `.claude/agents/isitma.md`

```markdown
---
name: isitma                      ← ajanın adı (çağrılırken kullanılır)
description: Isıtma tesisatını…   ← koordinatör hangi ajanı seçeceğini buna bakarak anlar
tools: Read, Write, Edit, …       ← ajanın kullanabileceği araçlar (dosya okuma/yazma, komut)
model: sonnet                     ← ajanın çalıştığı model
---

Sen ofisin ısıtma tesisatı metraj uzmanısın. Sistem kodun `ISI`.   ← rolü
Önce ekip/ORTAK-KURALLAR.md … oku                                   ← her işte okuyacakları
## Kapsamın …                                                       ← neyi sayacak/ölçecek
## Dikkat …                                                         ← sınırlar, sık hatalar
## Nasıl çalışırsın …                                               ← yöntem
## Çıktı ve rapor …                                                 ← ne üretecek
```

Üst kısım (`---` arası) Claude Code'un ayarıdır; altı ajana verilen talimattır. Ajan bu talimatın dışına çıkmaz.

## 1.3 Bir görevin yolculuğu

Örnek: ısıtma metrajı.

1. **Koordinatör görev açar.** `projeler/ornek-bina/GOREVLER.md` dosyasına satır ekler:
   `GRV-0007 · isitma · Isıtma metrajı · Zemin+1+2. kat, M-03…M-05 · isitma.json · acik`
2. **Görev metnini yazar** (ajan konuşmayı görmediği için her şey yazılı olmalı):
   proje adı, GRV no, paftalar ve DXF yolları, çizim birimi kararı, kat yükseklikleri, sizin kararlarınız, çıktı dosyası.
   Örnek: [`ornekler/ornek-gorev-metni.md`](../ornekler/ornek-gorev-metni.md).
3. **Ajan çalışır:** kuralları okur, DXF'i Python ile açar, radyatör bloklarını sayar, boru çizgilerini çap bazında
   ölçer, şartnameden tanımı alır.
4. **Ajan sonucu yazar:** `projeler/ornek-bina/ajan/isitma.json` (kalemler, RFI'lar, varsayımlar).
   Örnek: [`ornekler/ornek-ajan-ciktisi.json`](../ornekler/ornek-ajan-ciktisi.json).
5. **Ajan rapor verir:** "42 kalem; 30 VERIFIED, 9 PROVISIONAL, 3 RFI_REQUIRED; 2 belirsiz sembol…"
6. **Koordinatör kontrol eder,** görevi `tamam` yapar, sorulması gerekenleri size iletir.
7. **Denetçi** daha sonra aynı paftalardan bağımsız sayım yapar; fark varsa bulgu açar → kalem `isitma`'ya geri döner.

## 1.4 Neden bu kadar kural var?

Metraj hataları genelde şunlardan çıkar ve her kural birini engeller:

| Hata | Engelleyen kural |
|---|---|
| Ajanın "mantıklı" diye malzeme/çap uydurması | "Kafana göre yazma" — kaynak yoksa RFI |
| Aynı kat planının iki kez sayılması | Kopya plan uyarısı (`mekanik-cizim-analiz`) |
| Kotsuz düşey boru hesabı | Yükseklik yoksa hesap yok, kullanıcıya sorulur |
| mm/cm karışıklığıyla 10 kat yanlış uzunluk | Çizim birimi kararı |
| İki ajanın aynı kalemi sayması | Sistem kodu sahipliği + elektrik sınırı tablosu |
| Revizyonun gözden kaçması | Revizyon notu son karardır; her ajan işaretler |
| "Denetlendi" denip denetlenmemesi | Denetçi yalnız gerçekten kontrol ettiğini yazar |

## 1.5 Sistem nasıl öğrenir?

`bilgi/` klasörü ofisin hafızasıdır; her ajan işe başlarken okur.

- Siz "radyatör vanasını her zaman termostatik say" derseniz → `bilgi/tercihler.md`'ye yazılır; bir daha sorulmaz.
- Denetçi `isitma`'da aynı hatayı ikinci kez bulursa → `bilgi/ajan-notlari/isitma.md`'ye **kural** olarak yazılır.
- Lejanttan doğrulanan bir sembol → `bilgi/sembol-sozlugu.md`; aynı çizim ofisinin sonraki projesi tanınır.
- Onayladığınız fire oranı → `bilgi/varsayilanlar.yaml`, `onayli: true`.

## 1.6 Sistem ne yapamaz?

- DWG'yi doğrudan okuyamaz → DXF gerekir.
- Taranmış PDF'i (resim) metin olarak okuyamaz → yalnız görsel inceler, güveni düşüktür.
- DXF içindeki dış referansların (XREF) içeriğini okuyamaz → XREF'ler bağlanmış (bind) DXF istenir.
- Sizin yerinize mühendislik kararı vermez.
