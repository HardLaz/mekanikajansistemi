# 4. Ajanları düzenlemek ve yeni ajan eklemek

## 4.1 Bir ajanın davranışını değiştirmek
Üç yol var; küçükten büyüğe:

| Ne istiyorsunuz | Nereye yazılır | Örnek |
|---|---|---|
| Tek projeye özel karar | `projeler/<ad>/proje.md` → Kararlar | "Bu projede asma tavan 2,70" |
| Bütün projelerde geçerli tercih | `bilgi/tercihler.md` | "Radyatör vanası her zaman termostatik sayılır" |
| Tek ajanın tekrar eden hatası | `bilgi/ajan-notlari/<ajan>.md` | "Gidiş ve dönüş borularını ayrı kalem yaz" |
| Ajanın temel görevi değişiyor | `.claude/agents/<ajan>.md` | Yeni bir ekipman türü kapsama ekleniyor |
| Bütün ajanların kuralı | `ekip/ORTAK-KURALLAR.md` | Yeni bir ölçüm kuralı |

Çoğu zaman bunu elle yapmanız gerekmez: koordinatöre söyleyin ("bunu bütün projelerde uygula"), o yazar.

## 4.2 Ajan dosyasını elle düzenlemek
- Dosyayı herhangi bir metin editörüyle açın (VS Code, Not Defteri). Biçim Markdown'dır.
- Üstteki `---` bloğunu bozmayın: `name` dosya adıyla aynı olmalı; `description` tek satır olmalı.
- Değişiklik bir sonraki görevde geçerli olur. Claude Code açıkken yeni ajan eklediyseniz `/agents` ile listeyi kontrol edin.

## 4.3 Yeni ajan eklemek
Örnek: medikal gaz tesisatı için `medikal-gaz` ajanı.

1. `.claude/agents/medikal-gaz.md` dosyasını, benzer bir ajanı (ör. `dogalgaz.md`) kopyalayarak oluşturun.
2. Üst bloğu değiştirin: `name: medikal-gaz`, yeni `description`.
3. Rol satırına sistem kodunu yazın (ör. `MGZ`) ve **Kapsamın** / **Dikkat** bölümlerini yazın.
4. `ekip/VERI-SOZLESMESI.md` → sistem kodları tablosuna `MGZ | Medikal gaz | medikal-gaz` satırını ekleyin.
5. `CLAUDE.md` → "Ekip ve ne zaman çalışır" tablosuna ekleyin.
6. `mekanik-cizim-analiz.md` → sistem envanteri listesine `MGZ`'yi ekleyin.
7. `bilgi/ajan-notlari/medikal-gaz.md` boş not dosyasını açın.

Ya da koordinatöre söyleyin: "Medikal gaz için yeni ajan kur; dogalgaz ajanını örnek al." O bu adımları yapar, siz kontrol edin.

## 4.4 İyi ajan talimatı yazmanın kuralları
- **Tek iş:** bir ajan bir sistemden sorumlu olsun. İki sistem aynı ajandaysa sınır karışır.
- **Kapsamı somut yazın:** "ısıtma ekipmanları" değil; "kazan, kombi, radyatör (tip × yükseklik × boy)…".
- **Sınırları yazın:** "bina dışı hatlar senin değil", "pompa panosu elektrikte".
- **Ölçüm birimini yazın:** m, m², adet; neyin neye göre ayrılacağı (çap, malzeme, sınıf).
- **"Yapma"ları yazın:** "kendin hesaplama", "yüzdeyle tahmin etme", "marka seçme".
- **Çıktıyı tarif edin:** hangi dosya, hangi alanlar, raporda ne olacak.

## 4.5 Model seçimi
Her ajan dosyasında `model:` satırı vardır. `sonnet` hızlı ve dengelidir; çok karmaşık işlerde (`denetci`,
`mekanik-cizim-analiz`) `opus` daha dikkatli çalışır ama daha yavaş ve maliyetlidir. Değiştirmek için yalnız o satırı
düzenleyin.
