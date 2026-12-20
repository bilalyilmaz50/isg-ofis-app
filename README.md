# İSG Ofis – Android uygulaması

isgofis.com.tr portalını (giriş sayfası) uygulama kabuğunda açar. Capacitor 9, hedef API 37.

- PDF/Word çıktıları Android paylaşım menüsüne gider (Drive, WhatsApp, Dosyalar).
- Reklam: portal, kullanıcının paketine göre (ücretsiz: üst/yan/alt, diğerleri: yalnızca alt) alanları belirler. Alt alan uygulamada AdMob banner'ıdır.
- Bağlantı yoksa `www/offline.html` gösterilir.

## Derleme (GitHub Actions)
1. Bu klasörü özel bir GitHub deposuna yükleyin (ör. `isg-ofis-app`).
2. Actions → "Yükleme anahtarı oluştur (tek seferlik)" → Run. Biten işte `yukleme-anahtari` çıktısını indirin; `sifreler.txt` ve `upload.jks.base64.txt` içindekileri Settings → Secrets → Actions'a şu adlarla ekleyin: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. `upload.jks` dosyasını güvenli bir yerde yedekleyin.
3. (AdMob hesabınız hazır olunca) Settings → Variables → `ADMOB_APP_ID` = `ca-app-pub-…~…`. Boşsa Google test kimliği kullanılır.
4. Actions → "Android derleme" → Run workflow. Çıktıda `.aab` (Google Play'e yüklenir) ve `.apk` (telefonda deneme) bulunur.

## iOS (App Store)
Gerekenler: Apple Developer hesabı (ücretli), App Store Connect'te `com.isgofis.app` kimlikli uygulama kaydı.
1. App Store Connect → Kullanıcılar ve Erişim → Entegrasyonlar → App Store Connect API → anahtar oluşturun (rol: App Manager). `.p8` dosyasını indirin.
2. GitHub deposuna Secret ekleyin: `APPSTORE_KEY_P8` (.p8 dosyasının tüm metni), `APPSTORE_KEY_ID`, `APPSTORE_ISSUER_ID`, `APPLE_TEAM_ID`.
3. (AdMob iOS uygulaması hazır olunca) Variables → `ADMOB_APP_ID_IOS`. Boşsa Google test kimliği kullanılır.
4. Actions → "iOS derleme" → Run workflow. Derleme imzalanır ve TestFlight'a yüklenir; sonra App Store Connect'ten incelemeye gönderirsiniz.

## Google ile giriş (uygulamada)
Sitedeki Google Client ID (Web türü) uygulamada da kullanılır. Google Cloud Console → Credentials'ta aynı projede ayrıca oluşturun:
- **Android** OAuth istemcisi: paket adı `com.isgofis.app` + Google Play'in "Uygulama imzalama" SHA-1 parmak izi (Play Console → Uygulama bütünlüğü). Test APK'sı için yükleme anahtarının SHA-1'i de ayrı bir Android istemcisine eklenebilir.
- **iOS** OAuth istemcisi: paket kimliği `com.isgofis.app`.
WordPress → İSG Portalı → Ayarlar'da "Google iOS istemci kimliği" ve "Ek Google istemci kimlikleri" alanlarına bunları girin. GitHub'da `GOOGLE_IOS_CLIENT_ID` değişkenini de iOS istemci kimliğiyle doldurun.
OAuth onay ekranı "Test" modundaysa deneme yapacak Google hesaplarını "Test kullanıcıları"na ekleyin; yayına almadan genel kullanıcılar giremez.

## Apple ile giriş
iPhone uygulamasında "Apple ile devam et" hazırdır (App Store kuralı gereği Google girişiyle birlikte sunulur). Derlemede "Sign in with Apple" yetkisi otomatik eklenir. Apple Developer → Identifiers → `com.isgofis.app` → Sign in with Apple kutusunun işaretli olduğunu kontrol edin.
Sitede de Apple düğmesi isterseniz: Identifiers'ta bir **Services ID** oluşturun (Sign in with Apple → Configure: alan adı `isgofis.com.tr`, Return URL `https://isgofis.com.tr/giris/`) ve WordPress → İSG Portalı → Ayarlar → "Apple Services ID" alanına yazın.
