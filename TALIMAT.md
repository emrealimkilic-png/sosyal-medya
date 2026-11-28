# Haftalık Buffer Doldurma Talimatı

Bu depo, Av. Emre Alim Kılıç'ın sosyal medya içeriklerini barındırır. Buffer ücretsiz planında **kanal başına en fazla 10 zamanlanmış gönderi** olabildiği için kuyruk her hafta yeniden doldurulur.

## Kanallar (Buffer, organizasyon "My organization", id 6b0abba81f5bc05afbb58a68)
| Kanal | channelId |
|---|---|
| Instagram | 6b0abc4b8541f09ecbd20193 |
| TikTok | 6b0abc748541f09ecbd202ba |
| YouTube | 6b0b112f8541f09ecbd64135 |

## Takvim (Europe/Istanbul, +03:00)
- **Reels videoları** (`kind: "reel"`): Pazartesi, Çarşamba, Cuma **19:00**
- **Yargıtay karar gönderileri** (`kind: "karar"`): Salı, Perşembe, Cumartesi **12:00**

Tüm sıra ve tarihler `plan.json` içindedir (alan `due`, sıra `sira`). Tarih değiştirmeyin, olduğu gibi kullanın.

## Dosya adresleri
Taban adres: `https://raw.githubusercontent.com/emrealimkilic-png/sosyal-medya/main/`
- Reels videosu: `r/<n>.mp4` (alan `video`)
- Karar görselleri: `g/<dosya>` (alan `files`; karusellerde 4 görsel, sırayla)
- Karar Shorts videosu (yalnızca YouTube için): `s/<nnn>.mp4` (alan `video`)

## Gönderi kuralları
| | Reel | Karar |
|---|---|---|
| Instagram | metin `ig`; video asset; `metadata.instagram = {type:"reel", shouldShareToFeed:true}` | metin `ig`; `files` görselleri (altText = `alt`); `{type:"post", shouldShareToFeed:true}` |
| TikTok | metin `tt`; video asset | metin `tt`; `files` görselleri |
| YouTube | metin `yt`; video asset; `metadata.youtube = {type:"short", title: yt_title, categoryId:"27"}` | metin `yt`; `video` (s/…mp4); aynı youtube metadata |

Hepsi `schedulingType: "automatic"`, `mode: "customScheduled"`, `dueAt: due`.

## Haftalık adımlar
1. `list_posts` (status scheduled) ile her kanalda kaç zamanlanmış gönderi olduğunu ve en son `dueAt` tarihini bulun.
2. `plan.json` içinde `due` şu andan sonra olan ve henüz Buffer'da bulunmayan gönderileri `sira` sırasıyla alın.
3. Her kanal için zamanlanmış sayısı 10'a ulaşana kadar ekleyin (bir gönderi = 3 kanala 3 ayrı create_post).
4. Hata olursa (ör. video işlenemedi) diğerlerine devam edin, sonunda özet bildirin.

## İçerik ilkeleri
Telefon numarası yok (reklam yasağı), "bizi arayın" türü çağrı yok; metinler bilgilendirme amaçlıdır ve "genel bilgilendirme amaçlıdır" uyarısını içerir. Metinleri değiştirmeyin.

Not: Reels 2 ve 65 klasörde video olmadığı için plana alınmadı.
