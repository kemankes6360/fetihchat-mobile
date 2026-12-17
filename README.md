# FetihChat Mobil Uygulama (iOS & Android)

Bu klasör, `https://fetihchat.com` karargah platformunun **Capacitor 6** tabanlı gerçek **iOS ve Android** mobil uygulama projesidir.

## İçerdiği Mobil Özellikler
- **Arka Plan Sesli Sohbet (Oyuna Geçince Kopmama):**
  - **Android:** `FOREGROUND_SERVICE_MICROPHONE`, `RECORD_AUDIO`, `WAKE_LOCK` izinleri ve mikrofon ön plan servisi (`AndroidForegroundService`) ile oyun oynarken sesli sohbet aktif kalır.
  - **iOS:** `UIBackgroundModes` (`audio`, `voip`, `remote-notification`) ve mikrofon/kamera/galeri izinleri (`Info.plist`) yapılandırılmıştır.
- **Özel Uygulama İkonu ve Açılış Ekranı (Splash Screen):** `resources/icon.png` ve `resources/splash.png` üzerinden tüm ekran boyutlarına otomatik üretilir.
- **Deep Link Desteği:** `fetihchat://` ve `https://fetihchat.com/...` davet linkleri doğrudan uygulamayı açar.
- **Anlık Güncelleme:** Uygulama canlı `https://fetihchat.com` sunucusuna bağlı olduğu için web tarafında yapılan her güncelleme mağaza onayı beklemeden uygulamaya yansır.

## Bulutta APK ve IPA Derleme (Mac veya Android Studio Gerekmez)
1. Bu `fetih-altincag-mobile` klasörünü yeni bir GitHub reposuna yükleyin (`git push`).
2. GitHub'da **Actions** sekmesine girip **Build FetihChat Mobile (Android APK & iOS)** iş akışını çalıştırın (**Run workflow**).
3. ~3-5 dakika içinde:
   - `FetihChat-Android-APK` (`app-debug.apk` — doğrudan Android telefonlara kurulabilir)
   - `FetihChat-iOS-IPA` (TestFlight / Apple Developer imzalaması için hazır iOS paketi)
   indirmeye hazır olur.

## Yerel Bilgisayarda Derlemek İsterseniz
```bash
npm install
npx cap add android
cp native-overrides/android/AndroidManifest.xml android/app/src/main/AndroidManifest.xml
npx @capacitor/assets generate --iconBackgroundColor '#090d16' --splashBackgroundColor '#090d16'
npx cap sync
```
Android Studio ile açmak için `npx cap open android`, Mac'te Xcode ile açmak için `npx cap open ios` çalıştırın.
