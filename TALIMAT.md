# Buffer Doldurma Talimatı

Bu depo, Av. Emre Alim Kılıç'ın sosyal medya içeriklerini barındırır. Buffer ücretsiz planında **kanal başına en fazla 10 zamanlanmış gönderi** olabildiği için kuyruk her gün 10:10'da yeniden doldurulur.

## Kanallar (Buffer, organizasyon "My organization", id 6b0abba81f5bc05afbb58a68)
| Kanal | channelId |
|---|---|
| Instagram | 6b0abc4b8541f09ecbd20193 |
| TikTok | 6b0abc748541f09ecbd202ba |
| YouTube | 6b0b112f8541f09ecbd64135 |

## Takvim (Europe/Istanbul, +03:00)
- **Yoğun dönem (8–18 Aralık 2026):** 8 Aralık 19:00 reel; 9–11 Aralık ve 14–18 Aralık hafta içi her gün **reel 12:00**, **Yargıtay kararı 15:00**. Hafta sonu (12–13 Aralık) reel/karar yok.
- **19 Aralık 2026'dan itibaren:** Reels (`kind: "reel"`) Pazartesi, Çarşamba, Cuma **12:00**; Yargıtay karar gönderileri (`kind: "karar"`) Salı, Perşembe, Cumartesi **12:00**.
- **30 ADRES dizisi (24 Aralık 2026'dan itibaren her gün 19:00):** 30 bölümlük dizi bu depoda DEĞİLDİR (depo herkese açık). Videolar Buffer'a yüklü; video kimlikleri, metinler ve tarihler zamanlanmış görevin talimatındaki gizli sayfada durur. Instagram ve TikTok'ta `plan.json` gönderilerine EK olarak paylaşılır.
- **YouTube ayrı takvimle yürür:** 22 Ocak 2027'ye kadar yalnızca 30 ADRES. `plan.json` gönderileri YouTube'da 23 Ocak 2027'den itibaren günde bir tane paylaşılır. YouTube için `due` DEĞİL, **`yt_due`** alanı kullanılır; `yt_due` boşsa (null) ya da yoksa o gönderi YouTube'a eklenmez.
- **Özel gün postları** (`kind: "ozel"`): ilgili gün **09:30**, Instagram + TikTok + YouTube (YouTube'da `yt_due`)
- **Özel gün hikâyeleri** (`kind: "hikaye"`): ilgili gün 10:00 (kandiller 20:30), YALNIZCA Instagram
- Reels sırası numaraya göre değil, karışık. `plan.json`'daki sırayı kullanın.

Tüm sıra ve tarihler `plan.json` içindedir (alan Instagram ve TikTok için `due`, YouTube için `yt_due`, sıra `sira`). Tarih değiştirmeyin, olduğu gibi kullanın.

## Dosya adresleri
Taban adres: `https://raw.githubusercontent.com/emrealimkilic-png/sosyal-medya/main/`
- Reels videosu: `r/<n>.mp4` (alan `video`)
- Karar görselleri: `g/<dosya>` (alan `files`; karusellerde 4 görsel, sırayla)
- Özel gün görselleri: `o/<dosya>` (alan `files`)
- Karar Shorts videosu (yalnızca YouTube için): `s/<nnn>.mp4` (alan `video`)

## Gönderi kuralları
| | Reel | Karar |
|---|---|---|
| Instagram | metin `ig`; video asset; `metadata.instagram = {type:"reel", shouldShareToFeed:true}` | metin `ig`; `files` görselleri (altText = `alt`); `{type:"post", shouldShareToFeed:true}` |
| TikTok | metin `tt`; video asset | metin `tt`; `files` görselleri |
| YouTube | metin `yt`; video asset; `metadata.youtube = {type:"short", title: yt_title, categoryId:"27"}` | metin `yt`; `video` (s/…mp4); aynı youtube metadata |
| Özel gün postu (`ozel`) | Instagram: metin `ig`; `files` görseli (altText = `alt`); `{type:"post", shouldShareToFeed:true}`. TikTok: metin `tt`; `files` görseli. YouTube: metin `yt`; `video` (o/s_…mp4); `{type:"short", title: yt_title, categoryId:"27"}`. |
| Hikâye (`hikaye`) | Instagram: metin boş; `files` görseli (1080×1920); `{type:"story", shouldShareToFeed:false}`. TikTok ve YouTube'a GÖNDERİLMEZ. |

Hepsi `schedulingType: "automatic"`, `mode: "customScheduled"`, `dueAt: due` (YouTube'da `dueAt: yt_due`).

## Adımlar (görev her gün 10:10'da çalışır)
1. `list_posts` (status scheduled) ile her kanalda kaç zamanlanmış gönderi olduğunu ve en son `dueAt` tarihini bulun.
2. Her kanal için aday listesi çıkarın: `plan.json` (Instagram ve TikTok'ta `due`, YouTube'da `yt_due`) ile 30 ADRES bölümlerini (kanalın kendi tarihi) birleştirin, tarihi geçmiş ve Buffer'da zaten bulunan gönderileri çıkarın, **tarihe göre** sıralayın.
3. Her kanalı ayrı değerlendirin: en yakın tarihliden başlayarak kanalın zamanlanmış sayısı 10'a ulaşana kadar ekleyin (`reel`/`karar`/`ozel` → 3 kanal; `hikaye` → sadece Instagram). YouTube'da aynı gönderi taslak olarak duruyorsa yenisini oluşturmayın, taslağı `yt_due` tarihine zamanlayın.
4. Hata olursa (ör. video işlenemedi) diğerlerine devam edin, sonunda özet bildirin.

## İçerik ilkeleri
Telefon numarası yok (reklam yasağı), "bizi arayın" türü çağrı yok; metinler bilgilendirme amaçlıdır ve "genel bilgilendirme amaçlıdır" uyarısını içerir. Metinleri değiştirmeyin.

Not: Reels 2 ve 65 klasörde video olmadığı için plana alınmadı. Reels 6, 12, 24, 26, 34, 42, 46, 47, 61 ve 70 8 Aralık 2026'da plandan çıkarıldı. Reels 5, 10, 13, 23, 39, 54, 57, 68, 72, 73, 76'nın son 4 saniyesi kırpıldı.
