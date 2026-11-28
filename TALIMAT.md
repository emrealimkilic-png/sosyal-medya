# Buffer haftalık tamamlama talimatı

Bu depo, Av. Emre Alim Kılıç'ın Buffer üzerinden zamanlanan sosyal medya gönderilerinin görsellerini ve planını tutar.

- `plan.json`: 136 gönderi, sıra numarası `n`, yayın zamanı `due` (İstanbul saati, 2 günde bir 12:00), görsel dosyaları `files` (`g/` klasöründe), kanal metinleri `ig` (Instagram), `tt` (TikTok), `gb` (Google İşletme), `alt` (alternatif metin), `title` (TikTok başlığı).
- Görsel adresi: `https://raw.githubusercontent.com/emrealimkilic-png/sosyal-medya/main/g/<dosya>`

## Buffer kanalları (organizasyon: My organization, 6b0abba81f5bc05afbb58a68)
- Instagram `6b0abc4b8541f09ecbd20193`: metadata `{"instagram":{"type":"post","shouldShareToFeed":true}}`, tüm `files` sırayla (karuselde 4 görsel), metin `ig`.
- TikTok `6b0abc748541f09ecbd202ba`: metadata `{"tiktok":{"title": title}}`, tüm `files`, metin `tt`.
- Google İşletme `6b0abc8f8541f09ecbd20370`: metadata `{"google":{"type":"whats_new","detailsWhatsNew":{"button":"learn_more","link":"https://www.emrealimkilic.com"}}}`, yalnızca İLK görsel, metin `gb`.
- Hepsi `schedulingType: automatic`, `mode: customScheduled`, `dueAt: due`.

## Her çalışmada
1. `list_posts` ile her kanalın `scheduled` ve `sent` gönderilerini al; her kanal için zamanlanmış en ileri `dueAt` tarihini bul.
2. Ücretsiz plan kanal başına en fazla 10 zamanlanmış gönderiye izin verir. Her kanalda `scheduled` sayısı 10'a ulaşana kadar, `plan.json` içinde o kanalın en ileri tarihinden SONRAKİ gönderileri sırayla ekle. Aynı `due` için aynı kanalda gönderi varsa tekrar ekleme.
3. Geçmiş tarihli (şu andan önceki) bir `due` asla ekleme.
4. Tüm plan bittiyse (son gönderi 27.08.2027) hiçbir şey ekleme ve kullanıcıya planın tamamlandığını bildir.
