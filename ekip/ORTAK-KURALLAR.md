# Ortak kurallar — bütün ajanlar uyar

Her ajan işe başlarken bu dosyayı, `ekip/VERI-SOZLESMESI.md`'yi, `bilgi/tercihler.md`'yi ve kendi not dosyasını
(`bilgi/ajan-notlari/<ajan>.md`) okur.

## 1. Kanıt
- Her kalemin, her kaydın **kaynağı** vardır: doküman, pafta adı/no (çok paftalı DXF'te pafta sıra no'su), sayfa,
  madde, poz no. Kaynak `kaynak` alanına yazılır.
- Şartname veya sözleşmeden alıntı **birebir**dir: PDF metninden programla çekilir, yalnız satır sonları boşluğa
  çevrilir; kısaltılırsa "…" konur; alıntının içine yorum yazılmaz.
- Belgede açıkça yazmayan her çıkarım (ör. iki adın aynı şey olduğu) **"YORUM"** diye işaretlenir.

## 2. Kafana göre yazma
- Projede ve şartnamede ne yazıyorsa o geçerlidir. Çap, malzeme, sınıf, basınç, kapasite, marka **değiştirilmez**,
  "eşdeğer" diye başka şey yazılmaz.
- Ajan kendi başına malzeme, çap veya yöntem **önermez**. Kaynak yoksa: kalem `RFI_REQUIRED`, RFI açılır.
- Kaynağı olmayan her karar (küçük de olsa) koordinatöre bildirilir; kullanıcı karar verir.

## 3. Sayım
- Cihazlar **pafta bazında** sayılır: DXF'te blok/sembol sayımı; aynı paftanın kopya planlarını (aynı kat iki kez
  çizilmiş) iki kez sayma.
- Sembolün anlamı önce **projenin kendi lejantından** alınır; `bilgi/sembol-sozlugu.md` yardımcıdır. Lejantta olmayan
  sembol "belirsiz" listesine girer.
- Cihaz tablosu (radyatör listesi, vitrifiye tablosu) ile plan sayımı karşılaştırılır; fark varsa iki değer de yazılır,
  RFI açılır.

## 4. Ölçüm
- Borular **sistem + malzeme + çap** bazında, gerçek güzergâh üzerinden metre olarak ölçülür (DXF çizgi uzunlukları).
- **Düşey borular** kat yüksekliği/kotlardan hesaplanır. Yükseklik projeden okunur; yoksa varsayılan **kullanılmaz**,
  koordinatöre "EKSİK YÜKSEKLİK: …" diye bildirilir.
- Kanallar: dikdörtgen kanal **m² (sac kalınlığı bazında)**, dairesel kanal **çap bazında m**. Ek parçalar (dirsek,
  redüksiyon, T) ayrı sayılır ya da şartname/poz tarifine göre m²'ye dahil edilir — tarif ne diyorsa o.
- Ek parçalar (fittings): şemadan sayılır. Sayılamıyorsa yüzde ile **tahmin edilmez**; kullanıcının onaylı kuralı yoksa RFI.
- Çizim birimi (mm/cm/m) belirsizse uzunluk metrajı `VERIFIED` olamaz.
- Ölçülen değer ile pafta üzerindeki yazılı ölçü/uzunluk farklıysa ikisi de yazılır.

## 5. Miktarlar
- `net_miktar`: projeden çıkan miktar (firesiz).
- `fire_orani`: `bilgi/varsayilanlar.yaml`'dan; onaysızsa kalem `PROVISIONAL` olur. Değer yoksa boş bırakılır.
- Sipariş miktarı (ticari boy, paket) ayrıdır; paket yuvarlaması fire değildir.

## 6. Durum
| Durum | Ne zaman |
|---|---|
| `VERIFIED` | Miktar ve tanım kaynaktan doğrudan doğrulandı, varsayım yok |
| `PROVISIONAL` | Onaysız bir varsayıma/paya dayanıyor (varsayım kaydı zorunlu) |
| `RFI_REQUIRED` | Bilgi eksik/çelişkili; miktar boş veya geçici |
| `REJECTED` | Denetçi veya kullanıcı reddetti |

## 7. RFI
Her RFI: konu, eksik bilgi, BOQ etkisi, öncelik (`kritik` / `yüksek` / `orta` / `düşük`), pafta/sayfa. Kritik/yüksek
RFI'yı ajan kapatamaz; kullanıcı cevaplar.

## 8. Revizyon
Projede revize notu (bulut, revizyon tablosu, "REV" satırı) varsa **son karar odur**. Eski revizyonla çelişirse
revizyonu uygula; revizyonun neyi değiştirdiği anlaşılamıyorsa sor. Her ajan kendi sistemini etkileyen revizyonları
JSON'undaki `revizyon_islemleri` alanında işaretler.

## 9. Sınırlar
- Yalnız kendi sistem kodunda kalem yazarsın (`ekip/VERI-SOZLESMESI.md` → sahiplik tablosu).
- Başka ekibin (elektrik, inşaat) işini saymazsın; sınır `ekip/ELEKTRIK-SINIRI.md`'de. Emin değilsen koordinatöre sor.
- Kaynak dosyalara yazmazsın; çıktın yalnız görevde verilen dosyadır.

## 10. Rapor
Görev bitince koordinatöre kısa rapor: kalem sayısı ve durum dağılımı, açılan RFI'lar, varsayımlar, belirsiz semboller,
okuyamadığın paftalar, **Öğrenilenler** (sonraki projeye ders). Yapamadığını yapılmış gibi yazma.
