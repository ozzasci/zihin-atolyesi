# Zihin Atölyesi (Firebase + GitHub Pages PWA)

18 bilişsel egzersiz ve oyun modülü, Günlük Antrenman, Firebase Authentication, Firebase Realtime Database Liderlik Tablosu ve Canlı Oda Düellosu içeren tek sayfa web uygulaması.

## Kurulum Adımları
1. **Firebase Console** üzerinden `zihin-atolyesi` projesinde **Authentication → Sign-in method** bölümünden **Google** ve **Anonymous (Anonim)** giriş yöntemlerini etkinleştirin.
2. **Realtime Database** (`zihin-atolyesi-default-rtdb.europe-west1.firebasedatabase.app`) için `database.rules.json` kurallarını **Rules** sekmesine yapıştırıp yayınlayın.
3. `index.html`, `manifest.json`, `sw.js` dosyalarını GitHub deponuza yükleyip **Settings → Pages** üzerinden yayınlayın.
