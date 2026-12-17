# Kale Muhafızları – Android projesi

Bu klasör, oyunu (app/src/main/assets/index.html) tam ekran bir WebView içinde açan hazır bir Android projesidir.
Oyunu güncellediğinde yeni HTML dosyasını `app/src/main/assets/index.html` üzerine kopyalaman yeterli.
Uygulama sürümünü `app/build.gradle` içindeki `versionCode` (her seferinde artır) ve `versionName` ile değiştirirsin.

## APK almanın 2 yolu

### 1) Android Studio ile (bilgisayarda)
1. Android Studio'yu kur ve bu klasörü **Open** ile aç.
2. Gradle eşitlemesi bitince menüden **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.
3. APK şurada oluşur: `app/build/outputs/apk/debug/app-debug.apk`

### 2) GitHub ile (bilgisayara bir şey kurmadan)
1. GitHub'da yeni bir depo aç ve bu klasördeki her şeyi (gizli `.github` klasörü dahil) yükle.
2. **Actions** sekmesinde "APK oluştur" işi kendiliğinden çalışır (birkaç dakika sürer).
3. Biten işin altındaki **Artifacts** kısmından `KaleMuhafizlari-apk` dosyasını indir; içindeki .apk'yı telefona at.

Telefonda kurarken "bilinmeyen kaynaklardan yükleme" izni istenebilir; bu, Play Store dışından gelen her APK için normaldir.
Bu yapı hata ayıklama (debug) anahtarıyla imzalanır; Play Store'a yüklemek istersen Android Studio'da
**Build > Generate Signed App Bundle / APK** ile kendi anahtarını oluştur.

Not: Arkadaşla oynama (Co-op ve VS) yalnızca oyunun Claude’daki sayfasında çalışır; uygulamada çevrimiçi bağlantı yoktur.

Yapımcı: Hamza Çöl · Testerlar: Utku Efe Sağır, Halil Efe Özçiftçi, Deniz Erocağı
