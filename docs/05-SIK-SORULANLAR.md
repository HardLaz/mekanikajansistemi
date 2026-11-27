# 5. Sık sorulanlar

**Ajanlar aynı anda mı çalışır?**
1. dalgadaki sistem ajanları aynı anda (paralel) çalışır. 2. dalga, 1. dalganın sonuçlarına ihtiyaç duyduğu için sonra çalışır.

**Ajan bir şeyi yanlış saydı. Excel'i düzeltsem olur mu?**
Hayır. Koordinatöre söyleyin; ajana düzelttirir, Excel'i yeniden üretir. Elle düzeltme bir sonraki üretimde kaybolur ve
denetim izini bozar.

**Neden bu kadar soru soruyor?**
Kaynağı olmayan bir değeri kendisi uydurmaması için. Cevapladığınız genel sorular `bilgi/tercihler.md`'ye yazılır ve bir
daha sorulmaz; birkaç projeden sonra sorular azalır.

**"PROVISIONAL" kalemleri kullanabilir miyim?**
Kullanabilirsiniz ama onaylanmamış bir varsayıma dayanırlar (`05 VARSAYIMLAR` sayfası). Varsayımı onaylarsanız kalem
`VERIFIED` olur.

**Fire oranlarını kim belirler?**
Siz. `bilgi/varsayilanlar.yaml` boş başlar. Bir oran söylediğinizde koordinatör `onayli: true` ile kaydeder.

**Ek parçaları (fittings) neden yüzdeyle eklemiyor?**
Yüzde bir tahmindir; kaynak değildir. Şemadan sayılamıyorsa RFI açılır. İsterseniz kendi kuralınızı verin (ör. "kat içi
dağıtımda ek parça boru metrajının %15'i") — `bilgi/tercihler.md`'ye yazılır, kalemler `PROVISIONAL` olur.

**Elektrik ekibiyle aynı projede çalışırsak?**
`ekip/ELEKTRIK-SINIRI.md`'deki tablo kimin neyi sayacağını belirler. Sınırda kalan kalemler (ör. söndürme paneli) tek
sahibe verilir.

**Projede revizyon geldi. Baştan mı başlıyoruz?**
Hayır. Koordinatöre yeni klasörü verin: "Bu, ornek-bina projesinin revizyonu." Eski çıktıyı saklar, yalnız değişen
paftaların sistemlerini yeniden çalıştırır.

**Ajan "EKSİK YÜKSEKLİK" diyor.**
Düşey boruları hesaplamak için kat/asma tavan yüksekliği gerekiyor ve projede bulunamadı. Değeri söyleyin; geçici bir değer
verirseniz ("şimdilik 3,00 al") ilgili kalemler `PROVISIONAL` olur.

**Taranmış PDF paftam var.**
Sistem resmi okuyabilir ama metin olarak okuyamaz; sayım güveni düşüktür. Mümkünse DXF ya da vektör PDF isteyin.

**Ne kadar sürer?**
Proje büyüklüğüne bağlı. Küçük bir binada hazırlık ve metraj genelde bir oturumda biter; büyük projeler kat/zon bazında
bölünür ve birkaç oturum sürebilir. Oturum kesilirse koordinatör `GOREVLER.md`'den kaldığı yeri bulur.

**Sonuçların doğru olduğundan nasıl emin olurum?**
"Denetimden geçti" ile "doğru" aynı şey değildir. Elle yaptığınız bir metrajla karşılaştırın; sapan kalemleri koordinatöre
söyleyin, ders olarak `bilgi/`'ye yazılsın. Birkaç projeden sonra hangi ajanın nerede sapma yaptığını görürsünüz.
