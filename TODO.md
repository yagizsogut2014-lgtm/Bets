# TODO — Bets (gerçek çok kullanıcılı sohbet)

## 1. Sunucu ve veritabanı temeli
- [x] Express + Socket.IO sunucusu, MySQL (TiDB) bağlantı havuzu
- [x] Şema: `users`, `sessions`, `friendships`, `messages` tablolarının açılışta güvenli (IF NOT EXISTS) oluşturulması
- [x] Şifrelerin bcrypt ile hashlenmesi, rastgele oturum jetonu ve `Authorization: Bearer` doğrulaması

## 2. Kimlik: kayıt, giriş, oturum
- [x] Kullanıcı adı + şifre ile kayıt; kullanıcı adı tekilliği ve format doğrulaması
- [x] Giriş ve hatalı girişte anlaşılır hata mesajı
- [x] Oturumun tarayıcıda kalıcı tutulması (yenilemede giriş korunur), çıkış yapma

## 3. Gerçek arkadaş ekleme
- [x] Kullanıcı adına göre gerçek kullanıcı arama (veritabanından)
- [x] Arkadaşlık isteği gönderme, gelen istekleri kabul/reddetme, giden isteklerin "bekliyor" durumu
- [x] Arkadaş listesi ve arkadaş kaldırma

## 4. Gerçek zamanlı birebir sohbet
- [x] Mesajların MySQL'e yazılması, sayfa yenilenince geçmişin korunması
- [x] Socket.IO ile cihazlar arası anlık iletim; gönderen ve alıcı odalarına yayın
- [x] Çevrimiçi/çevrimdışı durum, son görülme zamanı
- [x] "yazıyor…" göstergesi (karşı taraf yazarken)
- [x] Okundu bilgisi: tek/çift mavi tik, sohbet listesinde okunmamış sayacı

## 5. Arayüz
- [x] WhatsApp benzeri koyu tema, mobil uyumlu iki panelli düzen
- [x] Emoji seçici, saat bilgisi, gün ayırıcıları, mesaj balonları
- [x] Profil: emoji avatar, görünen ad, hakkımda; kaydetme
- [x] Giriş ekranında beta uyarısı ve üst çubukta BETA rozeti

## 6. Yayın hazırlığı
- [x] Geliştirme komutunun platforma tanıtılması (`runtime/dev-commands`)
- [x] Sağlık uç noktası, Dockerfile, deploy/build yapılandırması
- [x] Rota bildirimi `public/manus-routes.json`, favicon ve logo
