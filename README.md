# Zihin Atölyesi (Firebase + GitHub Pages PWA)

18 bilişsel egzersiz ve oyun modülü, Günlük Antrenman, Firebase Authentication, Firebase Realtime Database Liderlik Tablosu ve Canlı Oda Düellosu içeren tek sayfa web uygulaması.

## Kurulum Adımları
1. **Firebase Console** üzerinden yeni bir proje oluşturun.
2. **Authentication → Sign-in method** bölümünden **Google** ve **Anonymous (Anonim)** giriş yöntemlerini etkinleştirin.
3. **Realtime Database** oluşturun ve `database.rules.json` dosyasındaki güvenlik kurallarını **Rules** sekmesine yapıştırıp yayınlayın.
4. `index.html`, `manifest.json`, `sw.js` dosyalarını GitHub deponuza yükleyip **Settings → Pages** üzerinden yayınlayın.
5. Uygulama açıldığında **Ayarlar → Firebase Proje Yapılandırması** alanına `apiKey`, `authDomain`, `databaseURL` ve `projectId` bilgilerinizi girin (veya doğrudan `index.html` içindeki `DEFAULT_FIREBASE_CONFIG` nesnesine yazın).
