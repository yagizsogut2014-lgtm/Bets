# Bets proje notları (iç kullanım)

- Webdev projesi: `wdp_80d877558aedd2acbf67a6e1`, klasör `/home/ubuntu/betschat`
- Kaynak: tek repo, `origin/main` = kanonik. Checkpoint = commit + push origin/main.
- Çalışma komutu (platform): `node server/index.js`, port 3000, entry adı `web`
  - Log: `/home/ubuntu/.manus-webdev/dev-commands/c60afbd5307c25501709fcc0/web.log`
- Veritabanı: yönetilen MySQL/TiDB, DSN `DATABASE_URL` (env dosyasından gelir). TiDB kısıtı:
  `JOIN ... ON` içinde alt sorgu desteklenmiyor; türetilmiş tablo kullan.
- Şema açılışta `server/db.js` içinde `CREATE TABLE IF NOT EXISTS` ile kurulur:
  `users`, `sessions`, `friendships`, `messages`.
- Kimlik: bcryptjs + `sessions` tablosunda rastgele 64 karakter token, `Authorization: Bearer`.
- Realtime: Socket.IO; oda adı `u:<userId>`; olaylar: `message`, `typing`, `read`,
  `presence`, `presence:init`, `requests:update`, `friends:update`, `me:update`.
- REST: `/api/health`, `/api/stats`, `/api/auth/register|login|logout`, `/api/me` (GET/PATCH),
  `/api/users/search`, `/api/friends` (GET/DELETE :id), `/api/requests` (GET/POST),
  `/api/requests/:id/accept|decline`, `/api/messages/:userId` (GET), `/api/messages` (POST), `/api/read`.
- Logo (platform): https://files.manuscdn.com/user_upload_by_module/session_file/310519664105915502/eOHeipsUrBRHNUMl.png
  `app.config.ts` içinde `logoUrl` olarak tanımlı.
- Test betikleri: `scripts/e2e.py` (iki kullanıcı, gerçek akış), `scripts/shots.py` (ekran görüntüleri),
  `scripts/dbcheck.mjs` (DSN testi). Demo hesaplar: `ayse_demo` / `mehmet_demo`, şifre `parola123`.
- Kalan işler: deploy yapılandırması (`deploy` + Dockerfile + healthPath `/api/health`),
  son görsel kontrol, TODO güncelleme, checkpoint (commit + push origin/main).
