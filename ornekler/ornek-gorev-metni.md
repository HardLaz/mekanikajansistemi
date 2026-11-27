# Örnek görev metni (koordinatörün ajana yazdığı)

> Bu metin uydurma bir örnek projeye aittir; gerçek bir projeye ait değildir.

```
Proje: ornek-bina · Görev: GRV-0007 · Ajan: isitma
Çıktı dosyası: projeler/ornek-bina/ajan/isitma.json

Kapsam: Zemin, 1. ve 2. kat ısıtma tesisatı + kombi.
  DXF: projeler/ornek-bina/dxf/M-03_ISITMA_ZEMIN.dxf (tek pafta)
       projeler/ornek-bina/dxf/M-04_ISITMA_NORMAL.dxf (pafta 1: 1. kat, pafta 2: 2. kat)
       projeler/ornek-bina/dxf/M-06_KOLON_SEMASI.dxf (ısıtma kolon şeması)
  Radyatör listesi: Hesap raporu PDF s.12–14.
  Doğalgaz: yalnız kombi beslemesi (3,5 m). Kullanıcı kararıyla (2026-01-15) dogalgaz ajanı çalışmıyor;
  bu birkaç kalemi de sen yaz, sistem kodu ISI, tanımda "doğalgaz" geçsin.

Çizim birimi: M-03, M-04, M-06 → cm (kullanıcı, 2026-01-15).
Yükseklikler: zemin 3,50 · 1. kat 3,20 · 2. kat 3,20 · asma tavan her katta 2,70 (kullanıcı, 2026-01-15).
Kullanıcı kararları: dağıtım hatları asma tavan içinde; radyatör vanaları termostatik.
Bağımlı çıktılar: semboller ve katmanlar → projeler/ornek-bina/ajan/mekanik-cizim-analiz.json (SMB kayıtları);
  tanım/marka/poz → projeler/ornek-bina/ajan/sartname-marka.json (SPC/BMR/POZ).
Revizyonlar: REV-0002 (M-04 R1: 2. kat toplantı odasına 2 radyatör eklendi) — işlediğini revizyon_islemleri'nde işaretle.
Önceki denetim bulgusu: yok.
```
